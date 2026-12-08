# Roadmap

Where Wayforge started, where it is now, and what's left.

## From the first plan to now
In October the plan was a Unity Studio and an Android phone app. Both became **websites** so nobody has to install anything.

| Stage | Plan in October | Now |
|---|---|---|
| 1 | Picture → walls, doors, rooms | ✅ Done, plus windows, stairs, lifts and exits |
| 2 | Show, edit and 3D in the Studio | ✅ Done in the **Studio website** (the Unity tool still works too) |
| 3 | Open a saved building (`.wfb`) | ✅ Done |
| 4 | Save the building from the Studio | ✅ Done: drafts, publish, history of changes |
| 5 | Navigation graph and routes | ✅ Done: shortest, step-free, nearest exit, directions text |
| 6 | Phone app uses our building and routes | ✅ Done as the **Navigator website** (works on any phone) |
| 7 | More than one floor | ✅ Done: floors linked by stairs and lifts, link bridges between blocks |
| 8 | QR "you are here" points | ✅ Done: starting points in the Studio, QR scanning in the Navigator |
| 9 | Web upload instead of Unity | ✅ Done: upload, crop and measure in the Studio website |

## Added along the way
- **SIT Punggol campus replica**: 10 blocks, 82 floor plans, link bridges, built by one script
- **3D**: the Unity WebGL viewer in the Studio, and the 3D campus in the Navigator with each block in its own finish
- **Surroundings** from OpenStreetMap: roads, water, parks, neighbouring buildings, MRT and bus stops
- **Live on the team server** with HTTPS, a team login and nightly backups; one script deploys both sites
- **AI assistant connector** (MCP): managers connect Claude by a link and ask for changes in plain words

## What's left
| | Status |
|---|---|
| AI assistant: small plan edits (doors, room kinds, stair / lift links) | 🔜 Next |
| AI assistant: publish, after the manager says yes | 🔜 Next |
| Match buildings that OpenStreetMap draws with holes (courtyards) | 🔜 Next |
| Accounts per company, so each one only sees its own buildings | 💡 Later |
| Studio: warn when a building changed while it was open | 💡 Later |
| Navigator: use the building's heading for the compass, show the OpenStreetMap credit | 💡 Later |
| Read room names and the scale from the text on the drawing | 💡 Later |
| Save button in the Unity Studio tool | 💡 Later (the website does it) |


# PART 1: WHAT WORKS TODAY

## Stage 1: Picture → walls, doors, rooms (C++ engine)

### 1.1 The user clicks "Import image"
| File | Function | What it does |
|---|---|---|
| `unity/Assets/Wayforge/Editor/StudioWindow.cs` | `ImportImage()` | Opens a file picker for .png/.jpg and calls the document loader |
| `unity/Assets/Wayforge/Runtime/WayforgeDocument.cs` | `ImportImage(path)` | Calls the C++ engine through the bridge, with 0 = "1 pixel is 2 cm" |
| `unity/Assets/Wayforge/Runtime/NativeBridge.cs` | `wf_convert_image` | The only C# file allowed to call the DLL. Sends the file path into `wayforge.dll` |

### 1.2 Inside the DLL: the front door
| File | Function | What it does |
|---|---|---|
| `core/Engine/wf_api/Implementation/Api.cpp` | `wf_convert_image(path, widthMetres)` | Runs every step below in order. Wrapped in try/catch, so a C++ error comes back to Unity as a message instead of a crash |

### 1.3 Load the picture (wf_image)
| File | Function | What it does |
|---|---|---|
| `wf_core/Implementation/FileIO.cpp` | `io::readBytes` | Reads the whole file. A missing file gives "cannot open file for reading: …" |
| `wf_image/Implementation/Load.cpp` | `img::load` → `loadFromMemory` | Decodes PNG/JPG with stb_image |
| `wf_image/Implementation/Load.cpp` | `fromRgb` | Colour → grey (0 = black ink, 255 = white paper). See-through pixels count as paper |
| `wf_image/Implementation/Stb.cpp` | — | The one file that compiles the stb library code |

### 1.4 Ink or paper? (wf_image)
| File | Function | What it does |
|---|---|---|
| `wf_image/Implementation/Process.cpp` | `integralImage` | Builds a running-sum table so any rectangle's total takes 4 lookups |
| `wf_image/Implementation/Process.cpp` | `adaptiveThreshold` | For each pixel, compares it with the average of the 15×15 pixels around it. Clearly darker (by more than 10) = ink. Shadows in photos don't become walls |

### 1.5 Pixels → straight lines (wf_vector)
| File | Function | What it does |
|---|---|---|
| `wf_vector/Implementation/Raster.cpp` | `thin` | Zhang-Suen thinning: peels thick wall strokes down to 1-pixel lines |
| `wf_vector/Implementation/Raster.cpp` | `traceSkeleton` | Follows the 1-pixel lines into chains; cuts a chain where 3+ lines meet |
| `wf_vector/Implementation/Raster.cpp` | `fitPolylines` → `douglasPeucker` | Replaces each wobbly chain with a few straight segments (keeps only real bends) |

### 1.6 Pixels → metres and tidy up (wf_vector)
| File | Function | What it does |
|---|---|---|
| `wf_vector/Implementation/Clean.cpp` | `bounds` | Measures the drawing's size |
| `wf_vector/Implementation/Clean.cpp` | `scale` | Pixels → metres (× 0.02) and flips y so it points up like a map |
| `wf_vector/Implementation/Clean.cpp` | `clean` | Runs, in order: `mergeCollinear` (join pieces of one wall) → `closeCorners` → `closeTJunctions` (close small gaps) → `snapEndpoints` (glue ends together) → `straighten` (snap near-horizontal/vertical walls to exact) → repeat → drop pieces under 5 cm |

### 1.7 Lines → walls, doors, rooms (wf_read)
| File | Function | What it does |
|---|---|---|
| `wf_read/Implementation/read.cpp` | `interpret` | Runs the three steps below and fills one Level |
| `wf_read/Implementation/read.cpp` | `pairWalls` | Two parallel lines 8–50 cm apart = one thick wall; a single line = 15 cm wall. Each wall gets a confidence score |
| `wf_read/Implementation/read.cpp` | `bridgeDoorGaps` | Two walls in a straight line with a 0.5–1.6 m gap = one wall with a door in it |
| `wf_read/Implementation/read.cpp` | `findRooms` | Finds closed loops of walls (next row). Under 1.5 m² = ignored; long and thin = corridor |
| `wf_vector/Implementation/Planar.cpp` | `buildPlanarGraph` | Cuts walls where they cross and joins shared corner points |
| `wf_vector/Implementation/Planar.cpp` | `pruneDanglingEdges` | Removes dead-end lines that can never close a room |
| `wf_vector/Implementation/Planar.cpp` | `findFaces` | Walks around the joined lines, always turning the same way; each closed loop = one room |

### 1.8 Store it as a building (wf_doc)
| File | Function | What it does |
|---|---|---|
| `wf_doc/Types.hpp` | `Building`, `Level`, `Wall`, `Opening`, `Room` | The data model. A door is stored as "this wall, this far along" |
| `wf_doc/Implementation/Document.cpp` | `Document` | Wraps the building with undo/redo and save/load |
| `wf_core/Ids.hpp` | `IdGenerator::next` | Gives short ids: "w12", "o3", "r5" |
| `Api.cpp` | `new wf_doc_t` | Returns a handle (pointer) to Unity |

**Result on `simple_scan.png`:** 7 doors, 8 rooms (1 corridor).

---

## Stage 2: Show, edit and 3D in the Studio (Unity)

### 2.1 Copy the result into C#
| File | Function | What it does |
|---|---|---|
| `WayforgeDocument.cs` | `FromCore(handle)` | Calls the three readers, then `wf_close` to free the C++ memory |
| `WayforgeDocument.cs` | `ReadWalls` | `wf_wall_count` + `wf_get_walls` → 5 numbers per wall (ax, ay, bx, by, thickness) |
| `WayforgeDocument.cs` | `ReadRooms` | `wf_get_room_id`, `wf_get_room`, `wf_get_room_polygon`, `wf_get_room_kind` → id, code, outline, type |
| `WayforgeDocument.cs` | `ReadDoors` → `AddDoor` | `wf_get_openings` → door centre and width; splits the wall in two around each door |

### 2.2 Draw the 2D blueprint
| File | Function | What it does |
|---|---|---|
| `StudioWindow.cs` | `DrawPlan` | Draws the picture, then coloured room fills, walls (blue) and doors (green) on top |
| `PlanGeometry.cs` | `Triangulate` | Splits odd-shaped rooms (like the corridor) into triangles so they fill correctly |
| `PlanGeometry.cs` | `Centroid`, `SignedArea` | Room centre (for the label) and area |
| `StudioWindow.cs` | `HandleMouse` | Scroll = zoom, right-drag = pan, click = select a room, drag = draw a new room |
| `StudioWindow.cs` | `DrawSidebar` | Selected room: edit Code, Name, Type; list of all rooms |

### 2.3 Make 3D
| File | Function | What it does |
|---|---|---|
| `unity/Assets/Wayforge/Editor/RoomBuilder.cs` | `Build` | Creates `Wayforge 3D` with Rooms / Walls / Doors groups |
| `RoomBuilder.cs` | `FloorMesh` | A floor mesh in each room's real shape and colour |
| `RoomBuilder.cs` | `MakeLabel` | Room code written on the floor |
| `RoomBuilder.cs` | `MakeBoxAlong` | A box for every wall piece (floor to ceiling) and a beam above every door |

---

## Stage 3: Open a saved building (.wfb)
| File | Function | What it does |
|---|---|---|
| `StudioWindow.cs` | `OpenFile` | File picker for .wfb |
| `WayforgeDocument.cs` | `Load` | Calls `wf_open_plan` |
| `Api.cpp` | `wf_open_plan` | .svg → SVG path below; anything else → `Document::load` |
| `wf_doc/Implementation/Document.cpp` | `Document::load` | Calls `loadBuilding` |
| `wf_doc/Implementation/Serialize.cpp` | `loadBuilding` → `buildingFromJson` | Reads the JSON with nlohmann::json into Building → Level → walls/doors/rooms |
| then | `FromCore` | Same as Stage 2 |

**SVG files instead of pictures:** `Api.cpp wf_convert_svg` → `wf_vector/Implementation/Svg.cpp importSvg` (pugixml reads lines, rects, paths and transforms) → then the same `scale` → `clean` → `interpret` as Stage 1.

## Behind everything: build and checks
| File | What it does |
|---|---|
| `core/CMakeLists.txt` | Root build: C++20, options, then Engine and Sandbox |
| `core/cmake/ImportDependencies.cmake` | Downloads nlohmann::json, pugixml, stb at fixed versions |
| `core/cmake/WayforgeLibrary.cmake` | `wf_add_library`: builds each library the same way, plus its test |
| `core/cmake/CopyToUnity.cmake` | After every build, copies `wayforge.dll` into the Studio project |
| `core/script_build_and_run.bat` | One command: build, test, smoke run |
| `core/Engine/*/test/main.cpp` | 7 test programs run by CTest |
| `.github/workflows/build.yml` | GitHub Actions: builds and tests on every push (Windows, Ubuntu, Docker) |
| `Dockerfile`, `docker-compose.yml` | The same Linux build on any computer |

---

# PART 2: WHAT'S LEFT TO REACH THE END PRODUCT

## Stage 4: Save the building from the Studio 🔧
**Goal:** room names and types typed in the Studio are kept in a `.wfb` file.

| File | Change | What it does |
|---|---|---|
| `StudioWindow.cs` | add a **Save .wfb** button | Calls the save below |
| `WayforgeDocument.cs` | add `Save(path)` | Converts the source picture again (same result every time), applies the edited codes/names/types, saves |
| `NativeBridge.cs` | add `wf_set_room_code`, `wf_set_room_kind`, `wf_save` | Those C functions already exist in the DLL |
| `Api.cpp` | `wf_save` (already exists) | Calls `Document::save` → `Serialize.cpp saveBuilding` → writes JSON |

**Done when:** save → reopen with Open .wfb → the room names are still there.

## Stage 5: Navigation graph and routes 🔧
**Goal:** the engine can answer "how do I get from room A to room B".

| File | Function | What it does |
|---|---|---|
| `wf_api/Implementation/Api.cpp` | `WF_API_WITH_GRAPH` 0 → **1** | Switches the routing functions on |
| `wf_graph/Implementation/Build.cpp` | `buildGraph` → `buildLevelGraph` | Makes a point (node) at every room centre, every door, and every 2 m along corridors. Joins two points if a straight line between them doesn't cross a wall (`lineOfSight`; doors let lines through) |
| `wf_graph/Implementation/Route.cpp` | `findRoute` | **A\*** search: shortest path from one node to another; can skip stairs (step-free) |
| `wf_graph/Implementation/Route.cpp` | `findEgress` | Shortest path to the nearest exit |
| `wf_graph/Implementation/Instructions.cpp` | `instructions` | Turns a route into text: "Leave R1 through the door", "Turn left and walk 9 m", "Arrive at R8" |
| `Api.cpp` | `wf_build_graph`, `wf_route`, `wf_node_for_room`, `wf_instructions` | The C functions Unity will call |
| Stage 4 save | — | The graph is saved into the .wfb (nodes and edges) |

**Done when:** `wf_graph_test` passes in CI and room 1 → room 8 on `simple_scan.png` gives one route through the doors and corridor.

## Stage 6: The phone app uses our building and our routes 🔧
**Today:** `android-prototype` uses its own demo models (`Models/WayForge`) and hand-placed demo routes (`Navigation.asset`), with its own Dijkstra in `Scripts/BuildingDefinition.cs`.

| File | Change | What it does |
|---|---|---|
| `core/script_build_android.sh` | build `libwayforge.so` | The same C++ engine compiled for Android phones (arm64) |
| `android-prototype/Assets/Plugins/Android/libs/arm64-v8a/` | put `libwayforge.so` here | The phone loads the engine from here |
| Studio (Stage 4) | save the building into the app's `Resources` folder | The building is packed inside the APK |
| new app script (e.g. `WayforgeBuilding.cs`) | load building | Opens the .wfb with `wf_open_plan`; walls → 3D floor; rooms → searchable places |
| `Scripts/CanvasNavigator.cs` | at start | Use the loaded building instead of the demo data |
| `Scripts/BuildingMap.cs` | floors | Show our 3D floors instead of the demo models |
| `Scripts/BuildingDefinition.cs` | `RoutePlanner.Find` | Ask `wf_route` (our A*) instead of the app's Dijkstra |

**Done when:** the APK shows the rooms from the imported picture and draws the A* route between two of them.

## Stage 7: More than one floor 💡
| File | Change | What it does |
|---|---|---|
| `WayforgeDocument.cs` | list of floors + `AddFloorFromImage` | Each picture becomes the next floor up (+3 m) |
| `NativeBridge.cs` | `wf_level_count`, `wf_level_info` | Read every floor from a .wfb |
| `StudioWindow.cs` | **Add floor** button + floor dropdown | Switch which floor you see and edit |
| `RoomBuilder.cs` | build every floor at its height | 3D building with stacked floors |
| `Api.cpp` | `wf_add_link` | Stairs/lift between floors, so `findRoute` can change floors |

## Stage 8: QR "you are here" points 💡
| File | Change | What it does |
|---|---|---|
| `wf_doc/Types.hpp` | `Anchor` (already exists: position + facing direction) | One QR point |
| `StudioWindow.cs` | click on the map to place a QR point; export printable QR codes | Building owner sticks them on the walls |
| app | scan the QR with the phone camera | Sets the start point |
| `wf_graph/Route.cpp` | `nearestNode` | Turns the QR position into a start node for the route |

## Stage 9: Web upload instead of Unity 💡
| File | Change | What it does |
|---|---|---|
| `core/Sandbox/wf_cli/main.cpp` | add `convert` command | `wf_cli convert floor.png -o building.wfb` with no Unity |
| a small web page + server | upload pictures → run `wf_cli` → publish the .wfb | Building owners don't need Unity |
| `tools/run_golden.py` | uses `wf_cli convert` | Automatic checks that conversion results don't change |

---

# THE WHOLE CHAIN WHEN FINISHED
```
Owner:   picture ─► Studio (Import) ─► wf_api ─► wf_image ─► wf_vector ─► wf_read ─► wf_doc
                         │ rename rooms, add floors, place QR points
                         └─► Save ─► wf_graph builds paths ─► building.wfb
Visitor: phone app ─► loads building.wfb with libwayforge.so ─► scan QR ─► pick a room
                         └─► wf_route (A*) ─► route on the 3D map + turn-by-turn text
```