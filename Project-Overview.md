# Project Overview

## The problem
GPS doesn't work indoors. People get lost in big buildings like campuses, hospitals and malls. Indoor navigation usually needs special hardware (beacons) and weeks of making maps by hand.

## Our idea
Every building already has **floor plans**, like the fire-escape map on the wall. Wayforge:
1. Reads the floor plan pictures, one per floor.
2. Finds the **walls, doors, windows, rooms, stairs and lifts** by itself, and links the floors through the stairs and lifts.
3. Works out the **walking paths**, so it can route between any two rooms, step-free if needed.
4. Lets the building manager check it, fix it and name the rooms in the **Studio** website, then publish it.
5. Visitors use the **Navigator** website on their phone: "You are here" (picked from a list or by scanning a QR code), then directions to any room.

Nothing to install for either of them: both are websites.

![Three floors of block E2 as pictures, the same building named in the Studio, and a route on a phone](images/how-it-works.png)

## Who uses it
| User | What they do | Where |
|---|---|---|
| **Building manager** | Uploads floor plans, fixes walls and doors, names rooms, marks starting points, publishes (once, then when things change) | Studio |
| **Visitor** | Finds a room, the nearest toilet or lift, and follows the route (every day) | Navigator |
| **The manager's AI assistant** | Names rooms, checks the building before publishing, puts it on the map, when the manager asks in plain words | AI connector |

## How it works, in one line
```
pictures ─► wf_cli build ─► building.wfb (draft) ─► Studio edits ─► Publish ─► Navigator reads it
```

## Rules we kept to
1. The C++ engine knows nothing about the websites or Unity. It runs anywhere: Windows, Linux, Docker, our server.
2. `building.wfb` (JSON) is the **one file** that describes a building. Every part reads it the same way.
3. Drafts and published versions are separate: the Navigator only ever sees what was published.
4. The Navigator and the 3D viewer only **read** buildings. Only the Studio (and the AI connector, through the Studio) changes them.

## Key features
- Floor plan → building automatically, with a confidence score so unclear parts show up in orange
- Many floors, stairs and lifts, link bridges between blocks
- Routes: shortest, step-free (lifts only), nearest exit, with turn-by-turn text
- 2D plan and 3D view in the Studio; 2D map and 3D campus in the Navigator
- QR "you are here" starting points
- Surroundings (roads, water, parks, MRT, bus stops) from OpenStreetMap
- AI assistant connector so managers can ask for changes in plain words

More detail in the repo: `wayforge/docs/proposal.md` and `wayforge/docs/design/product-design.md`.
