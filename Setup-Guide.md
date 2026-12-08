# Setup Guide

For running Wayforge on your own computer. To just use it, open the live sites from [Home](Home). The full step-by-step version is `wayforge/README.txt` in the repo.

## Tools
| Tool | Needed for |
|---|---|
| Git (+ Git LFS) | getting the code |
| CMake 3.21 or newer + a C++ compiler (Visual Studio 2022 / 2026 "Desktop development with C++", Xcode tools, or build-essential) | the engine |
| Node.js 20.19 or newer | the websites, their servers and the MCP server |
| Python 3 | the SIT campus script, OpenStreetMap tools, tests, serving the 3D viewer |
| Unity 6000.6.0f1 with WebGL Build Support | only to rebuild the 3D viewer or use the Unity Studio tool |
| Docker | optional, same Linux build anywhere |

## Get the code
```
git lfs install
git clone https://github.com/Ananth-cmd/Wayforge.git
cd Wayforge/wayforge
```

## Build the engine
```
cmake -S core -B build/desktop
cmake --build build/desktop --config Release
```
The converter is then `build/desktop/Sandbox/wf_cli/Release/wf_cli.exe` (Windows) or `build/desktop/Sandbox/wf_cli/wf_cli`.

## Run the websites (one terminal each)
| What | Command (from `wayforge/`) | Address |
|---|---|---|
| Studio server | `cd studio-web` · `npm install` · `npm run server` | port 8080 |
| Studio website | `cd studio-web` · `npm run dev -- --port 5175` | http://localhost:5175 |
| Navigator API | set `WF_CLI` to the converter path · `cd backend` · `npm install` · `npx tsx src/server.ts` | port 3000 |
| Navigator website | `cd navigator` · `npm install` · `npm run dev` | http://localhost:5173 |
| 3D viewer | `python -m http.server 8000 --directory viewer/Build/WebGL` | http://localhost:8000 |

In the Studio, upload `studio-web/public/samples/sit-punggol.wfb` and **Publish**; the Navigator then shows it.

## Build the SIT Punggol campus from its floor plans
```
python tools/build_sit_punggol.py build/desktop/Sandbox/wf_cli/Release/wf_cli.exe
```
About 10 minutes; writes `studio-web/public/samples/sit-punggol.wfb`.
