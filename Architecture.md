# Architecture

## The big picture
```
                         ┌──────────────── team server (https) ────────────────┐
Building manager ─► Studio website ─/api─► Studio server ──runs──► wf_cli (C++ engine)
                    (React)               (Node)                    build · graph · route
                      │ 3D tab              │ drafts, history, published .wfb
                      ▼                     ▼ GET /api/published
                 3D viewer            Navigator API ──runs──► wf_cli route
                 (Unity WebGL)        (Node + TypeScript)
                                            ▼
Visitor ─────────────────────────► Navigator website (React + three.js)

AI assistant ─https /mcp─► MCP server (Node, own sign-in) ──► Studio server
```

## The parts
| Part | Folder | Built with | Job |
|---|---|---|---|
| Engine | `core/` | C++20 | Floor plan → building, walking paths, routes |
| `wf_cli` | `core/Sandbox/wf_cli` | C++20 | The engine as a command: `build`, `convert`, `merge`, `tag`, `graph`, `route`, `info`, `debug` |
| Studio website | `studio-web/src` | React + Vite | Upload, crop, measure, edit, 3D view, save, publish |
| Studio server | `studio-web/server` | Node (no packages) | Runs `wf_cli`, keeps drafts, history and published buildings |
| Navigator API | `backend/` | Node + TypeScript, Express | Reads published buildings, asks `wf_cli` for routes |
| Navigator website | `navigator/` | React + TypeScript, three.js | Search, directions, 2D map and 3D campus |
| 3D viewer | `viewer/` | Unity WebGL | Walk around a building in 3D (the Studio's 3D tab) |
| MCP server | `mcp/` | Node, MCP SDK | Lets AI assistants read and edit buildings, with sign-in |
| Unity Studio | `unity/` | Unity editor tool | The older Studio inside Unity (optional) |
| Scripts | `tools/` | Python | SIT campus build, OpenStreetMap surroundings, golden tests |

## Inside the engine
Each layer only uses the ones below it.

| Module | Does |
|---|---|
| `wf_core` | Errors (Result), logging, maths, files, ids |
| `wf_doc` | Building data (levels, walls, openings, rooms, links), undo, save / load `.wfb` |
| `wf_image` | Load the picture, ink vs paper, straighten photos |
| `wf_vector` | Thin lines to 1 pixel, trace them, fit straight segments, SVG import, room loops |
| `wf_read` | Lines → walls, doors, windows, rooms, stairs, lifts |
| `wf_graph` | Walking paths and A* routes (shortest, step-free, nearest exit), directions text |
| `wf_api` | C functions for Unity (`wayforge.dll` / `libwayforge.so`) |

How a picture becomes a building: grey → ink → tidy (remove text, door arcs and leaves) → thin to centre lines → straight lines → walls, doors (gaps 0.5–1.9 m), rooms (closed spaces; narrow ones are corridors), stairs (evenly spaced treads), lifts (a box with an X) → exits → walking paths → `.wfb`.

## The building file (`.wfb`)
One JSON file per building: levels with walls, doors and windows (stored as "this wall, this far along"), rooms, walking points and paths, starting points; stair and lift links between levels; optional `site` with the surroundings. Units are metres. Full description in the repo: `wayforge/docs/fileformat.md`.

The Studio server keeps for each building a **draft**, a **published** copy (what the Navigator sees) and the **last 20 drafts** before each change, so any change can be undone.

## On the team server
| Service | Port (local only) | What |
|---|---|---|
| nginx | 443 (https) | Websites, Let's Encrypt certificate, team login for the Studio |
| `wayforge-studio` | 8080 | Studio server |
| `wayforge-api` | 3000 | Navigator API |
| `wayforge-mcp` | 3100 | MCP server for AI assistants (its own sign-in) |

Nightly backups of the buildings and server settings. One `deploy.bat` builds and updates everything.

## Errors
The engine returns an error message instead of crashing; `wf_cli` prints it and exits with 1. The servers pass the message on, and the websites show it. Every DLL function has try/catch so Unity never crashes on bad input.
