# Wayforge Wiki

**Floor plan in, navigable building out.**

Wayforge turns a picture of a floor plan (scan, photo or SVG) into a digital building: walls, doors, rooms and floors. Building owners set it up in the **Wayforge Studio** (Unity), and visitors will use a **phone app** with QR codes to find their way indoors.

```
floor plan image → C++ engine → building.wfb → Unity Studio (check, name rooms) → phone app
```

## Start here
| I want to… | Go to |
|---|---|
| Understand the project | [Project Overview](Project-Overview) |
| Set up my computer | [Setup Guide](Setup-Guide) |
| Build and run the tests | [Build and Test](Build-and-Test) |
| Use the Unity Studio | [Studio User Guide](Studio-User-Guide) |
| See how the code fits together | [Architecture](Architecture) |
| See how an image becomes a building | [Pipeline](Pipeline) |
| Learn the Git / branch rules | [Git Workflow](Git-Workflow) |
| Check what's due | [Milestones and Deliverables](Milestones-and-Deliverables) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## Project status
| Area | Status |
|---|---|
| Image → walls, doors, rooms (C++) | ✅ Working |
| Unity Studio: import, 2D view, room editing, 3D | ✅ Working |
| Save building to `.wfb` from Studio | 🔜 Next |
| Multiple floors | 🔜 Planned |
| Navigation / routing (`wf_graph`) | 🔜 Planned |
| QR codes + phone app | 🔜 Planned |

_Last updated: <28/09/26> by <Ananthan Elangovan>_