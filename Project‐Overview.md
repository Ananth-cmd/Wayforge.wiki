# Project Overview

## The problem
GPS does not work indoors. People get lost in big buildings like campuses, hospitals and malls. Indoor navigation systems usually need expensive hardware (beacons) and weeks of manual map-making.

## Our solution
Every building already has a **floor plan**, like the fire-escape map on the wall. Wayforge:
1. Reads the floor plan picture.
2. Automatically finds the **walls, doors and rooms**.
3. Lets the building owner check it and name the rooms in the **Wayforge Studio**.
4. Saves it as one building file (`building.wfb`).
5. A **phone app** loads that file. Visitors scan a **QR code** on the wall to see "You are here", then get directions to any room.

## Who uses it
| User | What they do |
|---|---|
| **Building owner / admin** | Uploads floor plans, names rooms, places QR codes (once) |
| **Visitor** | Scans a QR code, searches for a room, follows the route (every day) |

## Three rules (from our architecture)
1. The C++ core knows nothing about Unity. It runs anywhere, even headless on Linux.
2. `building.wfb` is the **single source of truth**.
3. The phone app only **reads** the file, never writes it.

## Key features
- Image → walls, doors, rooms, with a confidence score for each
- 2D blueprint and 3D preview in Unity
- Room naming and types (classroom, toilet, stair, exit…)
- 🔜 Multiple floors, navigation, step-free routes, nearest-exit route, QR check-in

More detail: `wayforge/docs/proposal.md` and `wayforge/docs/design/product-design.md` in the repo.