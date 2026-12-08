# Wayforge

**Floor plan in, navigable building out.**

![The SIT Punggol campus in the Navigator's 3D view: the W and E blocks, link bridges, roads and the park](<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b7261722-781b-4d1b-b91c-3f49e2b716e1" />)

Wayforge turns floor plan pictures into a building you can find your way around. A building manager uploads one picture per floor in the **Studio** website, fixes and names the rooms, and publishes. Visitors open the **Navigator** website on their phone, say where they are (or scan a QR code), pick a room and follow walking directions on a 2D or 3D map.

| | |
|---|---|
| **Studio** (for building managers) | https://wayforgestudio.duckdns.org (team login) |
| **Navigator** (for visitors) | https://navigation.duckdns.org |

![From floor plan pictures, to the Studio where the rooms are named, to directions on a phone](images/how-it-works.png)

The demo building is a replica of the **SIT Punggol campus**: 10 blocks, 82 floor plans, link bridges, and the roads, park and MRT around it.

## Start here
| I want to… | Go to |
|---|---|
| Understand what Wayforge is and why | [Project Overview](Project-Overview) |
| Set up a building in the Studio | [Studio Guide](Studio-User-Guide) |
| Find my way with the Navigator | [Navigator Guide](Navigator-Guide) |
| Let an AI assistant work on my buildings | [AI Assistant](AI-Assistant) |
| See how the parts fit together | [Architecture](Architecture) |
| Run it on my own computer | [Setup Guide](Setup-Guide) |
| Build the engine and run the tests | [Build and Test](Build-and-Test) |
| See what's done and what's left | [Roadmap](Roadmap) |
| Know who built what | [Team and Roles](Team-and-Roles) |

## Project status
| Area | Status |
|---|---|
| Floor plan picture → walls, doors, windows, rooms, stairs, lifts (C++ engine) | ✅ Working |
| Many floors, linked by stairs and lifts | ✅ Working |
| Walking routes, step-free routes, nearest exit | ✅ Working |
| Studio website: upload, crop, measure, edit, 3D view, save, publish | ✅ Working |
| Navigator website: search, directions, 2D / 3D map, QR start points, saved places | ✅ Working |
| SIT Punggol campus replica with its surroundings | ✅ Working |
| Both websites live on the team server with HTTPS | ✅ Working |
| AI assistant connector (MCP): read, name rooms, undo, place on the map | ✅ New |
| AI assistant: small plan edits and publishing | 🔜 Next |
| Reading room names from the text on the drawing | 💡 Later |

_Last updated: 8 December 2026_
