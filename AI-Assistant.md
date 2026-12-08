# AI Assistant

Building managers can connect their own AI assistant (such as Claude) to the Studio and ask it to work on their buildings in plain words, instead of clicking through every room. It works through **MCP** (Model Context Protocol), the standard way AI assistants connect to other apps.

> "Number the unnamed rooms on Level 1 from E2-01-01, west to east. Show me first."
> "Is this building ready to publish? What's missing?"
> "This building is Northpoint City in Yishun. Put it on the map and add what's around it."
> "Undo that."

## Connecting
The Studio's **Connect AI** tab shows the link: `https://wayforgestudio.duckdns.org/mcp`.

- **Claude**: Settings → Connectors → Add custom connector → paste the link → Connect. A Wayforge sign-in page opens; sign in with the Studio login.
- **Claude Code**: `claude mcp add --transport http wayforge https://wayforgestudio.duckdns.org/mcp`, then `/mcp` to sign in.

Nothing to install, and the assistant runs on the manager's own AI account.

| The Studio's Connect AI tab | The Wayforge sign-in page |
|---|---|
| ![The Connect AI page with the connector link and steps](images/ai-connect-page.png) | ![Sign in to Wayforge Studio: Claude wants to read and edit the buildings](images/ai-signin.png) |

## What it can do
| | Tools |
|---|---|
| **Look** | list buildings, building details, list rooms (filter by level, kind, unnamed), run the publish checks, test a route (step-free too), recent changes |
| **Name rooms** | code, name, kind and starting point for up to 500 rooms at once; put a block on the room codes |
| **Place on the map** | find a place by name, set the location and heading, line the plan up with the building's outline on OpenStreetMap, set the floor height |
| **Surroundings** | fetch roads, paths, water, parks, neighbouring buildings, bus stops and MRT from OpenStreetMap |
| **Undo** | take back the last change the assistant made |

## Built to be safe
- It only changes the **draft**. Publishing and deleting stay with the manager in the Studio.
- Bigger changes can be **previewed** first (a dry run) before anything is saved.
- Every change is **kept** (last 20). Undo only takes back the assistant's own changes, never one made in the Studio.
- Room codes must stay unique. If any part of a request is wrong, **nothing** is saved.
- Sign-in uses OAuth: short-lived keys, renewed automatically, stored only as hashes, limited sign-in attempts.
- Building text such as room names is treated as data, never as instructions to the assistant.

## Limits today
- Everyone who signs in sees every building (one team login, the same as the Studio).
- Lining up with OpenStreetMap needs the building's outline to be on OpenStreetMap as a simple outline.
- The public OpenStreetMap servers are busy at times; the assistant then says to try again in a minute.

Map data © OpenStreetMap contributors (ODbL).

For developers: the code is in `wayforge/mcp/` (`remote.mjs` online with sign-in, `server.mjs` on your own machine) with its own README.
