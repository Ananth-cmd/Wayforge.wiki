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
