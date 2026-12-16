# Client Look and Agent Bridge: Parked Intent

Status: parked. Nothing described here is scheduled or in progress, and no code has been changed for it. This document records an analysis made on 2026-12-16 so that it can be picked up later without repeating the research. Line numbers drift; re-verify them before relying on them.

## Questions That Were Asked

1. Is it worth building a better-looking client for OpenTibia, or do existing clients and assets already cover it?
2. Concretely, what would "looking better" mean for this fork?
3. What can the client give to bots, MCP servers and LLM agents?

Scope: OpenTibia servers only. Official Tibia is out of scope.

## Conclusions

- Do not build a new client. Every non-OTC rewrite that was found is abandoned or pre-alpha, and the only actively maintained MIT lineage is OTClient Redemption (`opentibiabr/otclient`), which this fork tracks.
- "Looking better" splits into five independent layers. The renderer is not the bottleneck for three of them.
- For bots and agents, a better-looking client changes nothing. The game API that an agent needs is already bound to Lua; the only missing piece is a transport out of the client.
- Tibia combined with MCP is a nearly empty field. A GitHub search for "tibia mcp" returned 10 repositories, all created in 2026, the largest with 11 stars. Only one of them plays the game.

## Part 1: What "Looking Better" Means Here

| Layer | Today | "Better" would mean | Effort |
| --- | --- | --- | --- |
| Sharpness | The map is rendered at 32 px per tile (64 px in the "smooth retro" anti-aliasing mode) and then stretched to the widget, so most window sizes produce a non-integer scale (`src/client/mapview.cpp:511-533`). Zoom changes the number of visible tiles in steps of two (`src/client/uimap.cpp:224-251`). On Windows the UI renders at 1x unless the player raises the HUD scale slider by hand: `src/framework/platform/x11window.cpp:399` sets the display density, `win32window.cpp` never does, and the repository contains no DPI-awareness declaration. | A DPI-aware window on Windows, a map scaled at clean multiples or filtered sharply, TTF fonts by default | Small; C++ platform and configuration work |
| Interface design | One built-in dark-grey stone theme. There is no theme system: no skin or theme switch exists, and colours and image paths are hard-coded in 35 base style files (`data/styles/`) and 139 module `.otui` files. | A design pass (hierarchy, spacing, contrast, icons) on top of a theme layer that provides variables for colours, fonts and images | Medium; mostly art and design |
| World atmosphere | Lighting is one CPU-computed value per tile with linear falloff, stretched over the scene and multiplied (`src/client/lightview.cpp:30-38`, `:140-177`). 21 fragment shaders, APNG attached effects and particles exist, but no shader is active by default (`modules/game_shaders/shaders.lua:125-130`), and the server-driven features (`GameCreatureShader`, `GameCreatureAttachedEffect`, `GameWingsAurasEffectsShader`) are not enabled by any module (`modules/game_features/features.lua:6-7`). | A good default-on look: softer lights, shadows under creatures, subtle bloom, a finer light grid | Medium; `lightview.cpp` and shaders |
| Game feel | Walking is interpolated per pixel, but a turn is applied only when the walk ends (`src/client/creature.cpp:808-844`). The only UI motion helpers are `fadeIn`, `fadeOut` and `startBlink` (`modules/corelib/ui/effects.lua`); windows otherwise appear and disappear instantly. | Smooth motion, impact feedback, UI transitions | Diffuse; many small changes |
| Art | Sprites are whatever the loaded Tibia version ships, at 32x32 (`data/setup.otml:2`). Larger sprites are supported, but no cleanly licensed HD pack was found; community upscales are derived from CipSoft art and show artifacts. | Newer official assets on servers that support them, or commissioned art | High; art and licensing |

The renderer (OpenGL 2.0-class, client-side vertex arrays, one draw call per batch) is adequate for sharpness, interface design and art. It becomes the limit only if per-pixel lighting or a real post-processing chain is wanted.

By visibility per unit of effort, the order is: sharpness, interface design, default-on atmosphere.

## Part 2: Bots, MCP Servers and Agents

### State of the field (2026-12-16)

- Existing OpenTibia bots hook in one of four ways: Lua modules inside OTCv8-derived clients, packet proxies, DLL injection, or pixel reading.
- MCP's current specification revision is 2026-07-28. Transports are stdio and Streamable HTTP. Official SDKs exist for ten languages, none for C++ or Lua.
- Of the 10 repositories matching "tibia mcp", nine are small TibiaWiki or TibiaData wrappers or near-empty repositories. One drives a character: `pumanitro/tibia-ots-mcp-bot`.

### What the fork already has

All of it is bound to Lua in `src/client/luafunctions.cpp`:

- State: `g_map.getTile`, `g_map.getSpectators`, `Container.getItems`, `Tile.getItems`, `Creature.getHealthPercent`, `LocalPlayer.getHealth`, `LocalPlayer.getMana`.
- Actions: `g_game.walk`, `g_game.autoWalk`, `g_game.use`, `g_game.attack`, `g_game.talk`, with pathfinding through `g_map.findPath`.
- Events dispatched into Lua, for example `onWalk` and `onDeath` (`src/client/creature.cpp:639`, `:682`).

### What is missing

- A server endpoint. `g_http` binds only client-side operations (`get`, `post`, `download`, `ws`, `wsSend`, `wsClose`; `src/framework/luafunctions.cpp:216-226`), and no HTTP or WebSocket server class exists under `src/`.
- A bot runtime already exists, although an earlier version of this document said otherwise: the mod `mods/game_bot` ("Advanced OTClientV8 Bot", 174 tracked files). It activates on game start, adds a Bot button to the main panel, copies the default bot configs `cavebot_1.3` and `vBot_4.8` into the user's `bot/` folder on first run, and runs bot scripts through an executor that forwards game events (walking, keys, login advice) and manages WebSockets for them. Its executor has not been reviewed as a base for the agent bridge.

### Review of the one gameplay MCP bot

`pumanitro/tibia-ots-mcp-bot` ("DBVictory Bot") is a personal bot for one OpenTibia server and that server's own client, a 32-bit OTCv8 fork speaking 8.54-era protocol. It was created on 2026-02-14 and last pushed on 2026-03-10 as a single squashed commit. It has 1 star and no license.

How it works, from outside the client:

1. It patches the server address in the client's memory to `127.0.0.1`.
2. A local proxy recovers the XTEA key from the first login packet, decrypts the traffic and injects its own packets. All game actions go this way.
3. A DLL is injected with `CreateRemoteThread`, which requires Administrator rights. It hooks client functions, walks the client's creature list in memory every 16 ms and reports over a named pipe.

Its MCP server uses the Python SDK over stdio and exposes 27 tools (movement, combat, interaction, script management, route recording and replay, status). It has no resources, prompts or notifications.

Weaknesses:

- There is no tool for reading state; `get_status` returns one text line.
- Game tools queue a packet and return without acknowledgement or timeout, even when logged out.
- Real-time behaviour is fixed Python loops. The AI only toggles scripts and records or replays routes.
- Inventory, containers, skills and tiles are not modelled, and position is dead-reckoned.
- About 20 memory offsets are hard-coded with no build check, so a client rebuild breaks it. Its own crash log shows the client dying with heap corruption.
- The local dashboard API has no authentication, and stopping the bot runs `taskkill /F /IM electron.exe`, which kills every Electron application on the machine.

Worth copying as ideas: the tool taxonomy, the split between an AI operator and deterministic loops for real-time reactions, record-and-replay routes with per-segment statistics, and a supervision dashboard.

Not worth copying: the proxy, the injection, the offsets and the fire-and-forget tools. Everything that layer recovers from outside is already a Lua call inside this fork, and works for every protocol the client supports instead of one server's build. Because the repository has no license, none of its code may be reused.

## Candidate Work Items (Not Scheduled)

Visual, independent of the agent work:

- V1 Windows DPI awareness. Declare DPI awareness, set the display density on Windows, and let the HUD scale default follow the system. Files: `src/framework/platform/win32window.cpp`, `modules/client_options/data_options.lua`. Risk: layouts that assume 1x; test at 100, 125, 150 and 200 percent.
- V2 Map scaling. Prefer clean integer multiples for the map render size, or improve the filter used for non-integer scales. Files: `src/client/mapview.cpp`, `src/client/uimap.cpp`. Risk: changes zoom behaviour that players are used to.
- V3 Theme layer, then one designed default theme. Build on `data/styles/0-vars.otui` so that colours, fonts and image paths become variables, then restyle. Files: `data/styles/`, style import in `src/framework/ui/uimanager.cpp`, module `.otui` files. Risk: the number of files touched.
- V4 Default-on atmosphere. A conservative light, shadow and bloom preset enabled by default, and a finer light grid. Files: `src/client/lightview.cpp`, `modules/game_shaders/`.

Not recommended now: HD sprite packs (no clean source, derivative art) and an engine swap (multi-month, and not what limits the look today).

Agent bridge, in dependency order:

- A1 Transport. A Lua module that opens a WebSocket to a local bridge process with the existing `g_http.ws` and `g_http.wsSend`, plus a small bridge written with the official Python or TypeScript SDK and speaking stdio to the AI host. A first version needs no C++ change. Verify on which thread socket callbacks run before touching game state from them.
- A2 State snapshot. One structured, read-only tool: player vitals, position, skills, inventory, containers, spectators with health, recent messages.
- A3 Acknowledged actions. Tools that wait for the matching client event and report the real outcome, and a `go_to(x, y, z)` tool built on `g_map.findPath` and `autoWalk`.
- A4 Behaviours as Lua scripts toggled by the AI (healing, looting, hunting routes), with the real-time loops running inside the client. Start from the `mods/game_bot` executor and its default configs rather than a new runtime.
- Later: a headless or no-render mode for running many agents at once.

If both tracks are wanted, V1 can go first because it is small and independent. A1 is the prerequisite for everything in the agent track.

## Constraints

- The Client Assets Gate in `AGENTS.md` applies to any work that touches client-assets installation: final paths stay `data/things/<version>/` and `data/sounds/<version>/`, there is no alternate runtime source, and the strict manifest defaults stay unchanged. Visual work that only changes `data/styles`, `data/images` and shaders does not touch that gate.
- Do not add Tibia-derived art to the repository (HD upscales, re-packaged sprites). The research also flagged the auto-installer's configured asset source (`init.lua:13`, `modules/client_assets/client_assets.lua:5`): a third-party repository that declares no license and whose layout matches a packaged official client, so its redistribution terms are unknown. That risk is separate from this document but applies to any "better assets" idea. This is not legal advice.
- Agent tooling is for private OpenTibia servers whose owners allow it.

## Open Questions

- Which layer matters most to players of the target servers? No player survey was done.
- Is demand for an OpenTibia MCP server real? A nearly empty field can mean opportunity or lack of interest.
- Should the fork have its own identity (name, logo, login art), or keep the upstream branding? The login logo is currently a text label reading "OTClient Redemption".
- Should the bridge be a separate repository?

## Sources

- Upstream and lineage: https://github.com/opentibiabr/otclient, https://github.com/edubart/otclient, https://github.com/OTCv8/otclientv8
- Precedent for GPU-side enhancement on original assets: https://oldschool.runescape.wiki/w/117_HD
- MCP specification: https://modelcontextprotocol.io/specification/2026-07-28
- The gameplay MCP bot: https://github.com/pumanitro/tibia-ots-mcp-bot
- Repository search: https://api.github.com/search/repositories?q=tibia+mcp
- The full research report and notes from 2026-12-16 are in `docs/research/better-opentibia-client-evaluation.md` and `docs/research/better-opentibia-client-evaluation/`.
