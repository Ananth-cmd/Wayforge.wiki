# Libraries and Tools

## Engine (C++)
| Library | Version | Used for |
|---|---|---|
| nlohmann::json | 3.12.0 | reading and writing `.wfb` |
| pugixml | 1.15 | SVG floor plans |
| stb (stb_image, stb_image_write) | pinned | loading PNG / JPG, debug pictures |

All three are on the approved list and are downloaded by CMake at fixed versions. No OpenCV, no GoogleTest: `wf_core` has its own maths, logging and errors, and each library has a small test program run by CTest.

## Websites and servers
| Part | Built with |
|---|---|
| Studio website | React 18, Vite |
| Studio server | Node.js only, no packages (runs `wf_cli`) |
| Navigator website | React 19, TypeScript, Vite, three.js (3D campus and route view) |
| Navigator API | Node.js, TypeScript, Express |
| MCP server | Node.js, MCP TypeScript SDK, Express, zod |
| 3D viewer | Unity 6000.6.0f1, WebGL build |
| Scripts | Python 3, standard library only |

## Data
| Source | Used for |
|---|---|
| SIT Punggol floor plans | the campus replica (`data/plans/sit-punggol`) |
| OpenStreetMap (Overpass API) | roads, water, parks, neighbouring buildings and landmarks around a building |
| OpenStreetMap Nominatim | finding a place by name for the AI assistant |

Map data © OpenStreetMap contributors, Open Database License (ODbL).

## Server
Ubuntu 24.04, nginx, Let's Encrypt certificates, DuckDNS names, systemd services, nightly backups.

## AI use
How AI tools were used in the project is written down in `wayforge/docs/ai-disclosure.md` and in each file's header.
