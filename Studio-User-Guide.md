# Studio Guide

The **Studio** (https://wayforgestudio.duckdns.org) is where a building manager turns floor plans into a building visitors can navigate. It asks for the team login. The top right says **Connected to the Studio server** when everything is working.

The site has its own **How to use** page, and the editor opens with a short walkthrough.

## Make a building
1. **New building**: drop one picture per floor (PNG, JPG, SVG or BMP), or open a `.wfb` you already have. Give the name, floor height and location.
2. **Crop**: a box around the plan is placed for you. Drag its edges to leave out the border, title block, notes and dimension lines, which would otherwise turn into walls.
3. **Measure**: click both ends of a dimension line (for example one marked 18000 mm) and type its length in metres (18). This makes the rooms the right size.
4. **Create building**. The engine reads the pictures (a few seconds) and the editor opens with a summary of what it found.

![New building: the floor plan picture with the crop box, and the name, floor height and location](images/studio-new-building.png)

## Fix and name it
![The editor: block W1, Level 1, with the café selected and its code, name and kind in the edit bar](images/studio-editor.png)

| Tab / panel | What you do there |
|---|---|
| **2D plan** | See walls, doors, windows and rooms coloured by kind. Anything the engine wasn't sure about is **orange**: check those first. Scroll to zoom, drag to move |
| **Editing** | Click a room to set its code, name and kind. Drag walls or their end dots. **W** adds a wall, **D** a door, **R** draws a room, **Delete** removes what's selected. Ctrl+Z / Ctrl+Y undo and redo |
| **Rooms** | Every room in one table: search, show only rooms still to name, type names straight in (Enter jumps to the next row), set the block |
| **Building details** | Name, location, heading, levels (add, remove, reorder, heights) and the **block** (like E2) |
| **Stairs and lifts** | Link a stair or lift on one level to the one above or below |
| **Starting points** | Tick a room as a starting point so visitors can pick it as "where am I" in the Navigator |
| **3D** | The building in 3D as you edit: whole building or one floor, roof on/off, **See inside**, spread the floors apart. Click a room to select it |
| **Checks** | What to fix before publishing: duplicate codes, unnamed rooms, no block, no location… |

![The Rooms tab: every room in one table, with block, code, name and type](images/studio-rooms.png)

![The 3D tab with See inside: every floor of the campus, rooms coloured by kind](images/studio-3d.jpg)

**Blocks** matter for the Navigator's 3D campus: it groups rooms into buildings by the start of the room code (`E2-01-05` is in block E2). Without a block, the Navigator shows a flat plan instead.

## Save and publish
- **Save** keeps your changes as a draft and redoes the walking paths. Visitors don't see it yet.
- **Publish** sends it to the Navigator straight away.
- The top bar always says where you are: *Unsaved changes*, *Draft, not published* or *Published vN*.
- **Download** gives you the `.wfb` file.

## Let an AI assistant help
The **Connect AI** tab gives you a link to add the Studio to Claude (or another AI assistant). You can then ask it in plain words to name rooms, check the building or put it on the map. See [AI Assistant](AI-Assistant).
