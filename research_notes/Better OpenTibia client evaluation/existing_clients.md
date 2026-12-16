# Existing Tibia / OpenTibia clients — landscape inventory (December 2026)

**Method and scope.** Data collected 2026-12-16. Star/fork/date figures were pulled from the GitHub REST API (authenticated `gh`, `api.github.com/repos/<owner>/<repo>`) for the repo linked in each row; "last commit" = latest commit on the default branch, "pushed" = last push to any branch. Forum content was extracted directly from thread pages on otland.net. No search tool or subagents were available, so one researcher covered all six questions with DuckDuckGo HTML as the only discovery layer — GitHub facts are strong, Reddit/Discord coverage is weak (see Gaps). Items marked "title only" were seen in OTLand thread lists but not opened. Items marked "snippet only" come from a search-result snippet, not the page.

Status labels used below: **Active** (commits within ~30 days), **Light maintenance** (commits in 2026 but sparse), **Dormant** (no commits for >12 months, not archived), **Frozen** (dormant, with a public history of being the leading fork), **Archived**, **Experimental** (pre-release / proof of concept).

---

## 1. State of upstream otclient (edubart) and the most active forks

### Takeaway
Upstream `edubart/otclient` is dormant (last commit 2024-09-14, no releases, 0 commits in 12 months) and OTCv8 is frozen (last public build "3.2 rev 4", Feb 2023; its framework was never open-sourced). The only actively maintained MIT lineage is **OTClient Redemption** (`opentibiabr/otclient`, which is where `mehah/otclient` now redirects; release 4.2 on 2026-11-22), which is also the base of the user's own fork. Late 2026 produced announcements (OTClient V9, RmlUi) but no shipped, maintained alternative.

### Cited Findings

**Inventory — otclient lineage**

| Client / repo | Tech | Stars / forks | Last commit (default branch) | Latest release | License | Status (Dec 2026) |
|---|---|---|---|---|---|---|
| [edubart/otclient](https://github.com/edubart/otclient) (upstream) | C++11 + Lua; "OpenGL 1.1/2.0 ES engine" | 709 / 406 | 2024-09-14 ("Make OutputMessage::addRawString available in Lua (#1218)") | none (API returns 404) | MIT text ("Copyright (c) 2010-2020 OTClient"); GitHub classifier shows NOASSERTION | **Dormant** — 0 commits since 2025-12-16 |
| [otland/otclient](https://github.com/otland/otclient) | same (GitHub fork of edubart) | 60 / 22 | 2024-05-18 (merge PR #58 `fix/optimized-xtea`) | none | MIT text | **Dormant** — 0 commits since 2025-12-16 |
| mehah/otclient | — | — | — | — | — | URL returns **HTTP 301 → `https://github.com/opentibiabr/otclient`**; REST path returns 404 |
| [opentibiabr/otclient](https://github.com/opentibiabr/otclient) — "OTClient Redemption" | C++20 + Lua; OpenGL and DirectX backends | 553 / 591 | 2026-12-11 (PR #1870) | 4.2 (2026-11-22) | MIT text; README: free for "commercial, non-commercial, closed or open projects" | **Active** — ≥100 commits since 2025-12-16 (API page cap); 22 open issues |
| [OTCv8/otclientv8](https://github.com/OTCv8/otclientv8) (binary distribution) | C++17 + Lua, OpenGL ES 2.0, OpenAL, PhysFS; DX9/DX11; ships `otclient_dx.exe`, `otclient_gl.exe`, `otclient_linux`, `otclient_mac`, `otclientv8.apk`, `d3dcompiler_47.dll`, `libEGL.dll`, `libGLESv2.dll` | 308 / 217 | 2023-02-26 ("Updated to OTCv8 3.2 rev 4") | "OTCv8 3.2 rev 4" (commit message; no GitHub release object) | LICENSE file present in repo (not read) | **Frozen** — 0 commits since 2025-12-16 |
| [OTCv8/otcv8-dev](https://github.com/OTCv8/otcv8-dev) ("developer edition": `client/` + Lua only) | C++17; VS2019 + pinned vcpkg; Android NDK r21 | 100 / 213 | 2023-02-27 ("Updated CI for pull requests"); repo pushes until 2024-07-20 | — | MIT text with added "Copyright (c) 2018-2023 OTCv8" | **Frozen**; framework `.cpp` files are closed |
| [OTAcademy/otclientv8](https://github.com/OTAcademy/otclientv8) | C++; "select backend (OpenGL, DirectX), platform (x86, x64)"; VS2022 | 62 / n/a | 2026-02-25 (docs PR #95) | none | GitHub: NOASSERTION; no `LICENSE`/`LICENSE.md` at repo root | **Light maintenance** — 11 commits since 2025-12-16, mostly bot/API fixes |
| [opentibiabr/otcv8](https://github.com/opentibiabr/otcv8) | based on otcv8-dev rev 229; Android (min 5.0) | 18 / 32 | 2024-06-21 | "binary-files" (2023-07-13) | MIT text | **Archived** |
| [OTCv8/otcv8-tools](https://github.com/OTCv8/otcv8-tools) | Lua tooling | 8 / 25 | pushed 2024-06-04 | — | NOASSERTION | Dormant |
| [l3k0t/OTClient-V9-Showcase](https://github.com/l3k0t/OTClient-V9-Showcase) ("OTClient V9") | C++23 + Lua on the OTCv8 code base | 3 / 0 | 2026-11-18 | private beta (2026-11-20) | none yet; author "planning to make OTClient V9 open source … once the project reaches a more stable stage" | **Experimental** (showcase repo only) |
| [fellipealbuquerque/otclient-rmlui](https://github.com/fellipealbuquerque/otclient-rmlui) | mehah-lineage client with RmlUi (HTML/CSS) integrated | 3 / 5 | 2026-10-10 | — | NOASSERTION | **Experimental** |
| [diegoami/otclient](https://github.com/diegoami/otclient) (the user's fork) | = Redemption (C++20 + Lua) | 0 / 0 | push 2026-12-14 | — | inherits parent's MIT LICENSE (not separately verified) | **Active**; GitHub reports `fork: true`, parent `opentibiabr/otclient` |

- Upstream README: otclient is "written in C++11 and heavily scripted in lua"; features "sound system, graphics effects with shaders, modules/addons system, animated textures, styleable user interface, transparency, multi language, in game lua terminal, an OpenGL 1.1/2.0 ES engine"; users "will need to download spr/dat files on your own and place them in `data/things/VERSION/`" — [edubart/otclient README](https://github.com/edubart/otclient)
- `mehah/otclient` is no longer an independent repo: an HTTP request to it returns `301` with `Location: https://github.com/opentibiabr/otclient`; `opentibiabr/otclient` has repo id 273278110, was created 2020-06-18 and is not itself flagged as a GitHub fork — [opentibiabr/otclient](https://github.com/opentibiabr/otclient). Stale links still point at the old name: the OTLand header ("OTClient - mehah's fork") — [otland.net](https://otland.net/threads/otclient-1-0-release.276283/); OpenTibiaList's "Modern clients" list — [opentibialist.eu/clients](https://opentibialist.eu/clients); the Redemption README's own wiki/shader links — [README](https://github.com/opentibiabr/otclient)
- OTClient Redemption README: "Written in C++20 and heavily scripted in LUA"; "Based on edubart/otclient • Rev: 2.760"; features list includes shaders (module `game_shaders`), "Support DirectX", async texture loading, texture atlas, Garbage Collection, "Shader with Framebuffer" (sponsored), outfit windows "compatible with attachEffect, shader", and a "Browser Client — @OTArchive" showcase picture — [README](https://github.com/opentibiabr/otclient)
- Redemption release history: 4.2 (2026-11-22), 4.1 (2026-08-15), 4.0 + hotfix (2026-01-13), "4.0 Beta 4 (UI Improve)" (2025-08-27), "4.0 Beta 3 (Texture Atlas/Async Texture Loading)" (2025-08-09), "4.0 Beta 2" (2025-06-27) — [releases](https://github.com/opentibiabr/otclient/releases)
- Redemption protocol matrix (README "Support Protocol"): TFS 7.72 (nekiro/Nostalrius downgrade) ✅ with flags; TFS 0.4 (8.6) ✅; TFS 1.5 (8.0 / 8.60) ✅ with flags; TFS 1.4.2 (10.98) ✅; TFS 1.6 (13.10) ✅; Canary 13.21 / 13.32 / 13.40 ✅; Canary 14.00 ~ 14.12 ✅; Canary 15.00 ~ 15.25 ✅ — [README](https://github.com/opentibiabr/otclient)
- Redemption "Mobile Project": "Compile on Android devices" ☑; "Compile on Apple devices" ☐; "Adapt the UI reusing the existing LUA code" ☐ — i.e. no touch-adapted UI yet — [README](https://github.com/opentibiabr/otclient)
- Redemption can generate encrypted data files at build/run time (`--encrypt <password>`), and credits "Tibia Theme 1.2 by Zews" — [README](https://github.com/opentibiabr/otclient)
- OTCv8 feature list by its author (kondra): "Rewritten and optimized rendering (60 fps on 11 years old computer)", "Better DirectX9 and DirectX11 support", adaptive rendering, rewritten light rendering, rewritten pathfinding/auto-walking, HTTP Lua API with JSON, auto updater, new filesystem, file encryption and compression, diagnostics, "Refreshed interface", new crash handler, new HTTP login protocol, ingame shop and news, hotkey manager, battle list, "Crosshair, floor fading, extra health/mana bars and panels", proxies (paid); claims it is "faster than original cipsoft client" — [OTLand 266603](https://otland.net/threads/otclientv8.266603/). First reply: "Unfortunately is Closed Source" — same thread
- OTCv8 licensing history: in April 2021 kondra open-sourced "whole client/ and lua part" via otcv8-dev; "Access to otcv8 framework and some features like bot protection is still a paid option"; price to drop yearly and "after some time (>3 years) it will become an open-source project"; at that time "300k installations, including 95k android installations … around 10k players every week … discord server has 4500 members"; he could spend "max 20h per month" — [OTLand 275790](https://otland.net/threads/otcv8-is-now-opened-for-c-developers.275790/). No full open-sourcing was found (otcv8-dev last commit 2023-02)
- otcv8-dev contribution rule: new features "must be optional and can be enabled via g_game.enableFeature", otherwise rejected — [otcv8-dev README](https://github.com/OTCv8/otcv8-dev)
- otclient.ovh (© 2026) self-description: "highly optimized, cross-platform 2D game engine built with C++17, Lua and OpenGL", "5k FPS on medium hardware", "1M+ installations worldwide", "250k Android installs", "4 platforms supported" (Windows, Android, Linux, macOS), Lua HTTP/HTTPS + WebSocket, auto-updater with recovery mode, "Built-in bot functionality, file encryption and compression, plus full Tibia 11.00 support with a flexible layouts system", "open source and actively developed" — [otclient.ovh](https://otclient.ovh). This conflicts with the repo data (no commit since 2023-02-26); site also lists Gunzodus as "Global Map 10.00/15.22 with OTC support"
- OTAcademy recent commits: "Increase cavebot lure count max to 30", "support minimum 1FPS", "findItem api search ammo slot", "fix vBot looting distance" (Jan–Feb 2026) — [commits](https://github.com/OTAcademy/otclientv8/commits)
- OTClient V9 (announced 2026-11-18 by l3k0t/alexxxxxx): "based on the original OTCv8 source code"; migrated "from C++17 to C++23"; modern asset loading (sprite sheets with LZMA, `catalog-content.json`, `appearances.dat` via Protocol Buffers); new protocol layer (ProtocolRegistry, ProtocolProfile, PacketReader/Writer…); targets "classic protocols, such as 8.60 and 10.98, and modern protocols, including 15.11 and 15.25"; integrated Cyclopedia, Bestiary/Bosstiary, Exaltation Forge, Wheel of Destiny, Quick Loot, Store, attached effects, imbuement tracker, etc., "adapted from OTClient Redemption"; "full runtime compatibility, graphics rendering, login, and gameplay still require testing"; "Protocol 15.25 remains a development target, not a fully verified release" — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/)
- V9 author on graphics: "I haven't started working on the graphics or visual improvements yet"; a beta screenshot posted 2026-11-20 shows visual bugs (per a reply with a screenshot); a commenter called it "AI slop"; author says "OTClient V8 has been largely abandoned" — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/)
- mehah's "OTClient 1.0" (2021-05-05): based on edubart rev 2.744, "Tested on Tibia 10.98"; features "Adaptive/Event-based Rendering", "New Light System", "Render Scale System (FAKE ONE)", "Idle Animation Support", "Highlight Mouse Target", "Crosshair", "Floor Shadowing", "Anti-Aliasing Option", "Floating Effects Option", "Tibia Theme 1.2 by Zews"; mehah himself: "V8 is better, both in performance and in features" — [OTLand 276283](https://otland.net/threads/otclient-1-0-release.276283/)
- Minor OTC derivatives: `soyfabi/OTC-Fonticak` ("fork of OTClient Mehah", 5★, pushed 2026-12-13), `izziot/otclient` (0★, 2026-02-16), `gpedro/mehah-otclient` (GitHub fork of opentibiabr/otclient, 2025-11-13), `libergod/otclient_compendium-bak` (archived) — [gh search results](https://github.com/search?q=otclient&type=repositories); "Greed OTC" 8.60 fork of mehah+edubart — [OTLand 280289](https://otland.net/threads/greed-otc-8-60-client-for-mehahs-fork.280289/) (its repo `fdc23/Greed-OTC` returned 404 on 2026-12-16)
- Bot/ecosystem modules on top of OTC: [Vithrax/vBot](https://github.com/Vithrax/vBot) (35★, pushed 2024-03-06), [mCodex/nExBot](https://github.com/mCodex/nExBot) (11★, pushed 2026-12-06, "for OTClientV8 and Opentibiabr's Otclient"), [BenDol/otclient-candybot](https://github.com/BenDol/otclient-candybot) (45★, 2023-03-21), [OTCv8/otcv8botserver](https://github.com/OTCv8/otcv8botserver) (websocket bot server, 2021), [RekzaiSharp/otclient-mods](https://github.com/RekzaiSharp/otclient-mods) (11★, 2024-07-05)
- OTCv8 operational signals in 2026 (titles only): "Beware of OTCv8 weakness! Someone is decrypting OTCv8 clients again!" (2026-05-24) — [304619](https://otland.net/threads/beware-of-otcv8-weakness-someone-is-decrypting-otcv8-clients-again.304619/); "OTCv8 & TFS1.7 <Can't log in>" (Apr 2026, 9 replies) — [304457](https://otland.net/threads/otcv8-tfs1-7-cant-log-in.304457/); "compiling source OTCv8 --error in vcpkg download" (2026-09-16) — [305528](https://otland.net/threads/compiling-source-otcv8-error-in-vcpkg-download.305528/)

### Inferences
- The `mehah/otclient` → `opentibiabr/otclient` 301, the 2020 creation date and forks named "mehah-otclient" having `opentibiabr/otclient` as parent all point to the mehah repository having been transferred into the OpenTibiaBR org and rebranded "OTClient Redemption". This makes Redemption (not edubart) the de-facto mainline, and it is what the user's fork tracks.
- "Actively maintained MIT OTC" in Dec 2026 means exactly one project (Redemption) plus small forks; OTAcademy/otclientv8 is a low-volume patch line, and OTCv8 proper should be treated as unmaintained (site marketing notwithstanding).
- OTCv8's moat for server owners was encryption/anti-bot plus performance; Redemption now offers encrypted file generation, which removes part of that moat, but its code base still mixes several lineages (mehah, OTCv8-derived sections, sponsored features) — relevant when judging code quality before building on it.

### Gaps
- Exact protocol range natively supported by OTCv8 was not found in a primary source (otcv8-dev README does not list it; the binary repo stores data in opaque files).
- User/player counts for Redemption, OTCv8 after 2021, and OTAcademy were not found; otclient.ovh's "1M+ installations" is self-reported and unverifiable.
- Commit counts are capped at 100 by the API page size; "≥100" is a lower bound.
- Open PR/issue backlog and contributor counts per fork were not collected (only 22 open issues for Redemption).

---

## 2. Other alternative clients (official, non-OTC, web, engine-based, tools)

### Takeaway
Outside the OTC family nothing is both maintained and widely adopted: the official CipSoft client is closed-source and Qt 6 / QML-based (CipSoft publishes its Qt patches); independent C++ clients (YATC, TFC) are stale; web clients are small and mostly abandoned; and the newest entrants (Oct–Dec 2026) are experimental Qt/QML clones of the official client.

### Cited Findings

**Official CipSoft client**
- CipSoft maintains a public repo described as "Qt source code in addition to patches developed by CipSoft GmbH for use in the Tibia Client" (homepage tibia.com), created 2019-10-18, 44★/18 forks, single branch `master`, last push 2026-09-22, no license detected — [CipSoft-Tibia/Qt5](https://github.com/CipSoft-Tibia/Qt5)
- Recent commits in that repo: "prevent garbage collector memory underflow" (2026-09-22), "Backport fix QTBUG-144701 to Qt 6.10.3" (2026-09-14), "Backport fix QTBUG-145239 to Qt 6.10.3" (2026-06-03), "Disable setting DPI per monitor awareness when QWebEngine starts up", "Prevent Qt Accessibility features from being activated", "Respect text antialiasing property for TextEdit and TextInput", "Revert forced text rendering workaround on M1" (all 2026-06-01) — [commits](https://github.com/CipSoft-Tibia/Qt5/commits/master). This shows the official client tracking Qt 6.10.x and embedding Qt WebEngine in 2026
- "September 14, 2016 - After extensive beta testing, Tibia 11 has been released today. The newest version of the stand-alone client comes along with a launcher" — [cipsoft.com](https://www.cipsoft.com/index.php/en/108-redevelopment-of-the-tibia-client)
- "Tibia 11 was the name given to the stand-alone client that was built from scratch to replace the existing Tibia 10 and Flash Client. It was released as a closed beta version on April 19, 2016 and for all players as the recommended client with the game version 11.00 … available for all three popular operating systems families: Windows, Linux and macOS" — snippet only — [TibiaWiki: Tibia 11](https://tibia.fandom.com/wiki/Tibia_11)
- Mac client follow-up: "May 18, 2017 - Last year's redevelopment of the Tibia client … this week the MacOS client for the game could be published" — snippet only — [cipsoft.com](https://www.cipsoft.com/en/129-release-of-tibia-11-mac-client)
- The official UI is QML: "an experimental Tibia client project built in C++ and Qt 6 around the original Tibia Qt/QML interface and resources … keeping the original QML files unchanged" — [OTLand 305645 (Project Zero)](https://otland.net/threads/project-zero-experimental-tibia-client-using-the-original-qt-qml-interface.305645/)
- Current official version per a clone project: "100% parity with CipSoft's client 15.33.0aa90c and launcher" — [qtclient README](https://github.com/qtclient/qtclient)
- Protocol break in the official client: "on 14.x RL Tibia changed protocol, now it uses number of XTEA blocks as network packet size, not number of bytes" (author of an OTCv8 proxy that works with official clients "7.x - 13.40") — [OTLand 305641](https://otland.net/threads/otcv8-proxy-standalone-client-7-x-13-40.305641/)
- Using the official binary on OT servers is still a practice: a newcomer "ended up" hex-editing Tibia 10.98 because configuring OTClient was "extremely frustrating" — [OTLand 303498](https://otland.net/threads/difference-between-ot-clients.303498/); tooling: [opentibiabr/client-editor](https://github.com/opentibiabr/client-editor) ("Patch Programmatically Client 11+ with OTServ RSA and Custom WebService URL", GPL-3.0, Go, 40★, pushed 2026-07-15)

**Inventory — non-OTC clients**

| Client / repo | Category | Tech | Stars / forks | Last push | Latest release | License | Status |
|---|---|---|---|---|---|---|---|
| [opentibia/yatc](https://github.com/opentibia/yatc) | independent C++ client | C++, SDL and OpenGL renderers, GLICT UI; protocols 8.0–8.54 | 68 / 29 | 2026-11-14 (dependabot merge; 61 commits in 12 months) | v0.3.2 (2021-04-14) | GPL-2.0+ | Light maintenance; features frozen on 8.x |
| [elderapo/The-Forgotten-Client](https://github.com/elderapo/The-Forgotten-Client) (TFC) | independent C++ client (by SaiyansKing) | C++ | 6 / 35 | 2021-07-28 | — | GitHub NOASSERTION; no `LICENSE` at root | Dormant upstream; third-party forks active in 2026 |
| [seenquev/RonClient](https://github.com/seenquev/RonClient) | independent C++ client | C++ | 10 / n/a | 2020-10-28 | — | MIT | Abandoned |
| [hampusborgos/sharptibiaclient](https://github.com/hampusborgos/sharptibiaclient) | C# movie player | C# + XNA; "only supports replaying tibia movies (.tmv)" | 13 / 15 | 2026-08-26 | — | none | Tool, not a playable client |
| [slavidodo/OpenTibia-Unity](https://github.com/slavidodo/OpenTibia-Unity) | Unity toolset | C# | 104 / 49 | 2021-01-28 | — | MIT | **Abandoned** |
| [krtr/TibiaJS](https://github.com/krtr/TibiaJS) | web client | TypeScript, WebGL, socket.io | 102 / 19 | 2019-03-11 | — | none | **Abandoned** |
| [homevarzea/tibiajs](https://github.com/homevarzea/tibiajs) | web client + server | Electron, React, TypeScript, Tailwind, PixiJS; C# server | 3 / 8 | 2026-05-22 | — | none | **Archived** (created 2026-03-07) |
| [renatorib/otcts](https://github.com/renatorib/otcts) | web client | TypeScript ("[WIP]") | 27 / 4 | 2025-12-26 | — | none | Stalled |
| [pedrogiampietro/gravak](https://github.com/pedrogiampietro/gravak) | HTML5 client + server (Tibia 7.4) | JavaScript | 8 / 5 | 2026-07-04 | — | none | Early (created 2025-12-18) |
| [gesior/otwebclient](https://github.com/gesior/otwebclient) | web client | TypeScript "based on edubart/otclient" | 5 / 4 | 2023-05-07 | — | none | Dormant |
| [Inconcessus/html5-tibia-client](https://github.com/Inconcessus/html5-tibia-client) | web client | JavaScript | 16 / 14 | 2023-03-25 | — | none | One-shot |
| [Inconcessus/Tibia74-JS-Engine](https://github.com/Inconcessus/Tibia74-JS-Engine) | JS engine (7.4) | JavaScript | 20 / 14 | 2026-11-19 | — | none | Active, small |
| [jeanbauer/tibia](https://github.com/jeanbauer/tibia) | browser Tibia ("For the nostalgic") | TypeScript | 67 / 6 | 2026-12-05 | — | none | Active, small |
| [qtclient/qtclient](https://github.com/qtclient/qtclient) ("otqt") | Qt/QML clone of official client | C++, Qt/QML; desktop + WASM | 0 / 0 | 2026-12-15 | — | README badge MIT; API NOASSERTION | Experimental (created 2026-12-02) |
| [omarcopires/project-zero](https://github.com/omarcopires/project-zero) | Qt 6 + original QML | C++/QML | 6 / 3 | 2026-10-07 | — | none | Halted by author |
| [dudantas/tibia-client](https://github.com/dudantas/tibia-client) | QML client | QML | 65 / 43 | 2026-07-03 | — | none | Unknown scope (no README text captured) |
| [LunarWaveSolutions/ProgramaOT-Cliente](https://github.com/LunarWaveSolutions/ProgramaOT-Cliente) | QML client (PT-BR) | QML, Qt 6 bundled | 0 / 0 | 2025-11-11 | — | none | One-shot |
| [open-source-force/dyrah](https://github.com/open-source-force/dyrah) | Tibia-like game | Rust | 42 / 6 | 2026-03-04 | — | GPL-3.0 | Small |
| [Ry-ot/Ryot](https://github.com/Ry-ot/Ryot) | Rust OT framework ("crates for building 2D tiled games") | Rust | 32 / n/a | 2024-05-18 | — | AGPL-3.0 | Dormant |
| [caiofb47/TopdownMMO](https://github.com/caiofb47/TopdownMMO) | Godot 4 Tibia-like | C#, Godot 4, .NET 9 server | 0 / n/a | 2026-03-03 | — | none | Toy project |

- Searches for "tibia webgpu" and "tibia bevy" returned no client (only Ryot for the latter); "tibia godot" returned only TopdownMMO — `gh search repos`, 2026-12-16 — [GitHub search](https://github.com/search?q=tibia+godot&type=repositories)
- Legacy OTClient-based Pokémon client `OLDtherubyproject/rubyclient` is archived (GPL-2.0, 2018) — [repo](https://github.com/OLDtherubyproject/rubyclient)
- TFC in 2026: a community member is downgrading TFC to 7.4/7.72 TFS ("If you want to use extended sprites then extend below in game.cpp (enableGameFeature(GAME_FEATURE_EXTENDED_SPRITES)"), and "Someone took that open source and made it look like Tibia 15.x, with the modern layout and everything, but it's still based on Fabian's original source" — [OTLand 304573](https://otland.net/threads/tfc-the-forgotten-client-partially-downgraded-to-7-4.304573/), [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/)
- "Custom QT Client" (JeiDi): "I set up a loop with an agent to create a client from scratch … The plan is to replicate the original client, since we have never had a leaked client and Cipsoft's client is superior to OTC. Current measured progress is about 22.85%" (20 posts on page 1; AI-generated Qt rewrite) — [OTLand 305772](https://otland.net/threads/custom-qt-client.305772/)
- Project Zero status: login, character selection, 15.25 handshake, basic static map rendering and CIP asset loading done; "movement, animated sprites, lighting, chat, inventory, and the game side panels are not yet fully implemented"; "The project is public because I no longer have enough time to continue developing it" — [OTLand 305645](https://otland.net/threads/project-zero-experimental-tibia-client-using-the-original-qt-qml-interface.305645/)
- qtclient/qtclient self-description: "CipSoft client port: CipSoft's client and launcher classes under CipSoft's names, written from CipSoft's binaries, on the official CIP QML UI (vendored, never hand-edited) and the CIP tip launcher protocol. Not affiliated with CipSoft GmbH"; "Desktop + WASM (Android/iOS scaffolds are experimental, not shipping)"; mod SDK with C ABI — [README](https://github.com/qtclient/qtclient). Related repos: `theisenbergh2/qtclient` (1★, 2026-11-05), `otquartz/otquartz` (404 on 2026-12-16)
- RME (map editor, not a client): [hampusborgos/rme](https://github.com/hampusborgos/rme) 324★/291 forks, last commit 2024-05-05, release v3.7 (2020-12-27) (old `hjnilsson/rme` URL now 404 but still linked from the OTLand header); [OTAcademy/RME](https://github.com/OTAcademy/RME) 66★, pushed 2026-01-28, "Maintained RME builds for modern OT protocols" — [OpenTibiaList tools](https://opentibialist.eu/clients); community overhaul thread "Remere's Map Editor: Redux" (Feb 2026, 138 replies, 28K views, last activity 2026-12-03) — [OTLand 303938](https://otland.net/threads/remeres-map-editor-redux-introducing-rme-overhaul-project-because-someone-had-to-do-it.303938/)
- Other tooling: [lehnox/Otui-Editor---Tibia](https://github.com/lehnox/Otui-Editor---Tibia) ("Visual OTUI/OTMD editor for OTClient, built with Python and PySide6", 13★, 2026-09-22); [nekiro/ots-creator](https://github.com/nekiro/ots-creator) (object editor "from classic Tibia.dat / Tibia.spr to Tibia 12+ protobuf assets", 19★, 2026-12-05)
- Headless/bot-side: OTCv8 ships a websocket bot server repo ([OTCv8/otcv8botserver](https://github.com/OTCv8/otcv8botserver), 2021); pixel bots for the official client such as [lucasmonstrox/PyTibia](https://github.com/lucasmonstrox/PyTibia) (294★, MIT, 2026-04-28) are bots, not clients
- Server side for context: [otland/forgottenserver](https://github.com/otland/forgottenserver) 1854★ GPL-2.0 (pushed 2026-12-14); [opentibiabr/canary](https://github.com/opentibiabr/canary) 678★ "Canary Server 15.25" GPL-2.0; [zimbadev/crystalserver](https://github.com/zimbadev/crystalserver) 136★ "Crystal Server for 15.30 protocol" GPL-2.0

### Inferences
- "Alternative client" in practice means: official binary (patched) for old protocols, or one of two OTC lines (Redemption for >10.98, OTCv8/OTAcademy for ≤10.98-ish). Everything else is hobby-scale by stars and activity.
- The cluster of Qt/QML projects in late 2026 (Project Zero, Custom QT Client, qtclient, ProgramaOT) indicates the community sees the official client's QML interface as the reference look and is trying to reuse it directly rather than re-skin OTUI.
- dyrah/Ryot/TopdownMMO are Tibia-like engines/servers, not Tibia-protocol clients, so they do not substitute for an OTC fork.

### Gaps
- Official client renderer (DirectX vs OpenGL), shader/effects pipeline and hardware requirements were not found from primary sources; only the Qt 6.10 / QML / Qt WebEngine facts are verified.
- Dates for the discontinued official Flash client were not confirmed (only that Tibia 11 replaced "Tibia 10 and Flash Client" in 2016).
- `dudantas/tibia-client` (65★ QML) scope and status are unknown (README did not match any filter).
- "Jetyum - 2D MMORPG that runs in the browser" (OTLand 305667, Oct 2026) was not checked for Tibia-protocol compatibility — title only.
- No reliable "Tibia client alternatives" list beyond OpenTibiaList's download page was found.

---

## 3. Which clients "look better" and how they achieve it

### Takeaway
No OTC-lineage client ships a modern-looking default interface; better looks come from three routes: engine-level shader/texture work (OTCv8 and Redemption), community re-skins and custom layouts (Zews' "Tibia Theme 1.2", Silva's Classic/Flash UI packs), and — new in 2026 — replacing the UI stack (RmlUi/HTML-CSS inside OTC) or cloning the official QML interface. The official CipSoft client is the community's visual reference.

### Cited Findings
- Baseline (upstream): "graphics effects with shaders … animated textures, styleable user interface, transparency" — [edubart/otclient README](https://github.com/edubart/otclient)
- OTCv8 route (rendering + layout system): "Rewritten and optimized rendering", "Rewritten light rendering", "Refreshed interface", "Crosshair, floor fading, extra health/mana bars and panels" — [OTLand 266603](https://otland.net/threads/otclientv8.266603/); "flexible layouts system" — [otclient.ovh](https://otclient.ovh)
- Redemption route (shaders on sprites/outfits + texture pipeline): "Shader with Framebuffer — creature / items / UI creature" showcase (sponsored), outfits "compatible with attachEffect, shader", releases tagged "UI Improve" and "Texture Atlas/Async Texture Loading" — [README](https://github.com/opentibiabr/otclient), [releases](https://github.com/opentibiabr/otclient/releases)
- mehah route (lighting/animation flags): "New Light System", "Idle Animation Support", "Highlight Mouse Target", "Crosshair", "Floor Shadowing", "Anti-Aliasing Option", "Floating Effects Option", "Render Scale System (FAKE ONE)" — [OTLand 276283](https://otland.net/threads/otclient-1-0-release.276283/)
- Re-skins: "Tibia Theme 1.2 by Zews" is bundled/credited in mehah 1.0 and Redemption — [OTLand 276283](https://otland.net/threads/otclient-1-0-release.276283/); a darker "real tibia" theme conversion was demonstrated for OTC 7.x — [OTLand 243300](https://otland.net/threads/otclient-vs-real-tibia-client-7-x.243300/); community UI packs "OTClient Tibia Classic UI … (Available for V8 and Mehah)" — [YouTube](https://www.youtube.com/watch?v=0DbqSr4jj0s) and "OTClient Tibia Flash UI … (Available for V8)" — [YouTube](https://www.youtube.com/watch?v=bkYX1tlqcA8) (snippet only); a Redemption 3.0.2 fork "with StoneDrakeUI and Candybot features" — [manuelmaldonado1/OTClient-Blackfun-3.0.2](https://github.com/manuelmaldonado1/OTClient-Blackfun-3.0.2)
- UI-stack replacement inside OTC (Oct 2026): RmlUi 6.3 hosted by OTClient's UI system; demos "Fantasy Skill Tree", "CipSoft-style Skill Tree", "Relic Core" built "using RML/RCSS and Lua instead of traditional OTUI layouts"; "I find RmlUi much easier and faster for creating custom interfaces, especially if you're familiar with HTML and CSS. It still uses OTClient's UI system to host the documents, so OTUI hasn't been completely replaced" — [OTLand 305852](https://otland.net/threads/showoff-the-future-of-otclient-ui-rmlui-skill-trees-cipsoft-style-relic-core.305852/); RmlUi itself: 4,737★, MIT, pushed 2026-12-14 — [mikke89/RmlUi](https://github.com/mikke89/RmlUi)
- Web-stack UI experiment (2026): with React/Tailwind/PixiJS "The client became modular, themeable, and much easier to iterate on than a traditional OTClient UI" (classic and modern UI modes), but "we ran into rendering/performance issues around the graphics engine, tile caching, and a few visual glitches"; pivot: "keeping the proven C++ rendering/client base, but making OTUI much more web-like" — [OTLand 304835](https://otland.net/threads/10-98-poke-tibia-in-electronjs-and-c.304835/)
- Official-look route: TFC fork "made it look like Tibia 15.x, with the modern layout and everything" — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/); Qt/QML clones reuse "the original Tibia Qt/QML interface and resources … keeping the original QML files unchanged" — [OTLand 305645](https://otland.net/threads/project-zero-experimental-tibia-client-using-the-original-qt-qml-interface.305645/)
- Not yet a factor: OTClient V9 — "I haven't started working on the graphics or visual improvements yet" — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/)

### Inferences
- The technical ceiling for visuals inside OTC is set by the engine features now present in Redemption (shaders, framebuffer effects, async textures/atlas, DirectX backend); what is missing is a designed, modern default UI rather than rendering capability.
- Two credible ways to get a "better looking" client without a rewrite are visible in the community: (a) skin/layout work on OTUI (proven, results depend on art), (b) hosting an HTML/CSS UI engine (RmlUi) inside OTC (demonstrated, unproven at scale). A third (cloning official QML) ties the project to CipSoft's assets.

### Gaps
- No objective comparison (screenshots, benchmarks) between Redemption's renderer and the official client was collected; "looks better" claims are community statements.
- Particle systems, smooth/ambient lighting, outline/anti-aliasing quality and HD/upscaling support were not documented in any README found; whether Redemption's shader module includes them is unverified.

---

## 4. Community criticism: otclient visuals/UI versus the official client

### Takeaway
Recurring complaints are not about raw rendering but about (a) "game feel"/performance versus the official client, (b) dated default themes ("default and retro") and dependence on hand-authored OTUI/Lua, and (c) setup friction; server owners additionally weigh encryption/anti-bot. Views differ by audience: OTLand server owners want OTC, while Tibia players on Reddit have criticized the official client and praised OTC's flexibility.

### Cited Findings
- Feel/performance: "I have stopped working on OTClient because its performance is not near enough to real tibias client. Players will quickly notice the feeling of real tibia's client is way better even when OTC is really smoother"; random kick-backs on war servers — Danger II (date of thread not captured) — [OTLand 243300](https://otland.net/threads/otclient-vs-real-tibia-client-7-x.243300/)
- Themes: "also waiting for an 'original' client theme, otclient default and retro are not my taste for a custom server. We have to move from Cipbia." — tarantonio (2021); reply from a moderator: "Feel free to make a good looking Layout" — [OTLand 275790](https://otland.net/threads/otcv8-is-now-opened-for-c-developers.275790/)
- Lua/OTUI exposure: "I'm not a big fan of having everything exposed through Lua and OTUI. I prefer a client built mostly in C++"; "I'd rather work on something like that than keep improving OTC" — Mateus Robeerto (2026-11-18) — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/)
- Official client as the bar: "we have never had a leaked client and Cipsoft's client is superior to OTC" — JeiDi — [OTLand 305772](https://otland.net/threads/custom-qt-client.305772/)
- Mobile UI: "Adapt the UI reusing the existing LUA code" is still unchecked in Redemption — [README](https://github.com/opentibiabr/otclient)
- Setup friction / fragmentation: newcomer "spent several hours" and "what I found extremely frustrating was configuring the client"; advice in replies: "do not use official otc client, its outdated, use v8 old repo or v8 otacademy or otc mehah" (Perun); "Use only v8 otacademy and mehah. Mehah is better if you're interested in new tibia (above 10.98)" (fridai); beginners told to "download and run .exe" of OTCv8 — [OTLand 303498](https://otland.net/threads/difference-between-ot-clients.303498/)
- Encryption as adoption blocker (server owners): "it lacks an encryption system to get fully adopted by otserver developers. It gives OTClientV8 an advantage over the rest" (tarantonio, 2021); mehah declined to implement it "especially since it is an open-src project" — [OTLand 276283](https://otland.net/threads/otclient-1-0-release.276283/). Counter-signal 2026: OTCv8 encrypted clients reportedly being decrypted (title only) — [OTLand 304619](https://otland.net/threads/beware-of-otcv8-weakness-someone-is-decrypting-otcv8-clients-again.304619/)
- Performance ranking by mehah himself: "V8 is better, both in performance and in features" — [OTLand 276283](https://otland.net/threads/otclient-1-0-release.276283/)
- Authoring tooling gap: a third-party "Visual OTUI/OTMD editor" appeared in Sept 2026 — [lehnox/Otui-Editor---Tibia](https://github.com/lehnox/Otui-Editor---Tibia)
- Opposite view from the Tibia player side (2017, snippet only): "The 'small companies' you point out did not make a better client, they modified the OTClient to their needs, the OTClient is extremely flexible so they could do all that with relative ease. CIP has made a decision with Tibia 11 which is to make it as similar to Tibia 10 as possible" — [r/TibiaMMO 61ta69](https://www.reddit.com/r/TibiaMMO/comments/61ta69/why_is_cip_so_incompetent_at_making_game_clients/)
- Reception of new UI work: V9 beta screenshot mocked; "AI slop" remark — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/)

### Inferences
- The perceived visual gap is mostly UI design and polish (themes, layouts, animation, feel), since engine-level effects already exist in the MIT lineage; a "better looking" fork would be judged on default UI quality, consistency and responsiveness rather than on shader count.
- Because the same people asking for better UI also complain about Lua/OTUI authoring, a UI approach with designer-friendly tooling (HTML/CSS-like) addresses a repeated pain point — consistent with the RmlUi and "web-like OTUI" experiments.

### Gaps
- r/Tibia and r/TibiaMMO could not be searched directly (Reddit fetch not attempted; search-engine `site:reddit.com` queries returned unrelated OSRS threads); only one 2017 thread snippet was found.
- OTLand/Discord discussions about visuals vs the official client beyond the threads above were not collected; no thread specifically comparing Redemption 4.x graphics with the official 15.x client was found.
- No quantitative UI/UX feedback (e.g. player retention, surveys) exists in the sources found.

---

## 5. Licensing constraints and code-reuse compatibility

### Takeaway
Every maintained OTC fork is MIT (permissive), so code can flow among edubart, Redemption/mehah, the open `client/` part of OTCv8 and OTAcademy with notice retention; OTCv8's closed framework, GPL clients (YATC), and the many "no license" repos cannot be reused, and clients that vendor CipSoft's QML/UI assets carry an unassessed IP risk.

### Cited Findings
- Upstream LICENSE (21 lines): "OTClient is made available under the MIT License / Copyright (c) 2010-2020 OTClient" followed by the standard MIT permission and notice clauses — [edubart/otclient LICENSE](https://github.com/edubart/otclient/blob/master/LICENSE). GitHub's classifier returns NOASSERTION for it (and for the forks below) because of the non-standard title line
- Redemption LICENSE: same MIT text ("Copyright (c) 2010-2020 OTClient"); README: "MIT License — you are free to use it for commercial, non-commercial, closed or open projects" — [opentibiabr/otclient](https://github.com/opentibiabr/otclient)
- OTCv8 developer edition LICENSE (22 lines): MIT text plus "Copyright (c) 2018-2023 OTCv8 (otclient@otclient.ovh)"; but only "client/ and lua part" are open, "Access to otcv8 framework and some features like bot protection is still a paid option" — [otcv8-dev LICENSE](https://github.com/OTCv8/otcv8-dev/blob/master/LICENSE), [OTLand 275790](https://otland.net/threads/otcv8-is-now-opened-for-c-developers.275790/)
- OpenTibiaBR's copy of OTCv8 carries the identical MIT text and is archived — [opentibiabr/otcv8 LICENSE](https://github.com/opentibiabr/otcv8/blob/main/LICENSE)
- OTAcademy/otclientv8: API reports NOASSERTION and no `LICENSE`/`LICENSE.md` exists at the repo root — [repo](https://github.com/OTAcademy/otclientv8)
- Redemption README still credits code from several origins ("Based on edubart/otclient Rev: 2.760", feature links into `mehah/otclient`, a section titled "OTClient V8 (Features)", "Sponsored (Features)") — [README](https://github.com/opentibiabr/otclient)
- Copyleft and unlicensed alternatives: YATC GPL-2.0+ — [opentibia/yatc](https://github.com/opentibia/yatc); dyrah GPL-3.0, Ryot AGPL-3.0 — [dyrah](https://github.com/open-source-force/dyrah), [Ryot](https://github.com/Ry-ot/Ryot); no license detected for TibiaJS, otcts, gravak, otwebclient, project-zero, qtclient (API), ProgramaOT, dudantas/tibia-client, sharptibiaclient; MIT for OpenTibia-Unity and RonClient — [OpenTibia-Unity](https://github.com/slavidodo/OpenTibia-Unity), [RonClient](https://github.com/seenquev/RonClient)
- Servers are copyleft: TFS GPL-2.0, Canary GPL-2.0, Crystal Server GPL-2.0, OpenCoreMMO GPL-3.0 — [forgottenserver](https://github.com/otland/forgottenserver), [canary](https://github.com/opentibiabr/canary), [crystalserver](https://github.com/zimbadev/crystalserver)
- CipSoft's Qt patch repo has no license file detected; Qt itself is not relicensed by that repo — [CipSoft-Tibia/Qt5](https://github.com/CipSoft-Tibia/Qt5)
- Assets: upstream requires users to supply `Tibia.spr`/`.dat` themselves ("You will need to download spr/dat files on your own") — [edubart/otclient README](https://github.com/edubart/otclient); qtclient vendors "the official CIP QML UI (vendored, never hand-edited)" and is "written from CipSoft's binaries" while stating "Not affiliated with CipSoft GmbH" — [README](https://github.com/qtclient/qtclient)
- OTCv8 contribution terms for the open part: features must be optional via `g_game.enableFeature` to be merged — [otcv8-dev README](https://github.com/OTCv8/otcv8-dev)

### Inferences
- Not legal advice: MIT-to-MIT reuse across edubart ↔ Redemption ↔ OTCv8 `client/` ↔ OTAcademy is compatible (keep the copyright lines). GPL client code (YATC) cannot be merged into an MIT fork without relicensing; repos with no license are "all rights reserved" by default and cannot be reused without permission.
- Vendoring CipSoft's QML interface or porting code "from CipSoft's binaries" (Project Zero, qtclient, Custom QT Client) likely conflicts with CipSoft's terms and cannot be adopted by a distributable open-source client; it is a research direction, not a code source.
- The user's fork already inherits Redemption's MIT license and its mixed provenance, so pulling OTCv8 `client/`-side fixes (e.g. via OTAcademy) is permissible in principle, but must be done by diff since OTCv8's framework diverged and is closed.

### Gaps
- OTCv8 binary-repo LICENSE text, The-Forgotten-Client license terms (no root LICENSE), and the exact license of CipSoft-Tibia/Qt5 (LGPL/GPL terms of upstream Qt) were not read.
- CipSoft's EULA/Tibia licence text on reverse engineering and asset reuse was not reviewed.

---

## 6. Rewrites in modern engines / stacks and their outcomes

### Takeaway
Every non-OTC rewrite found is abandoned, archived, halted or an early experiment with ≤104 stars: Unity (2021), WebGL TypeScript (2019), Electron + PixiJS (archived 2026), Qt/QML clones (Sept–Dec 2026, pre-alpha). No Godot, Bevy or WebGPU Tibia client exists on GitHub. Recent energy has shifted to modernizing OTC itself (C++23 "V9", RmlUi UI, web-like OTUI) rather than replacing it.

### Cited Findings
- Unity: [slavidodo/OpenTibia-Unity](https://github.com/slavidodo/OpenTibia-Unity) — 104★/49 forks, MIT, created 2018-07-26, last push 2021-01-28 (abandoned); related `MagistrAVSH/TibiaUnityInternal` (2★, 2019), `mestereod/TibiaUnity3D` (0★, 2020) — [GitHub search](https://github.com/search?q=tibia+unity&type=repositories)
- WebGL/TypeScript: [krtr/TibiaJS](https://github.com/krtr/TibiaJS) — 102★, last push 2019-03-11 (abandoned); `Rikezenho/tibia-js-experiment` 22★ (2023) — [search](https://github.com/search?q=tibia.js&type=repositories)
- Electron/React/PixiJS: built a modular, themeable client with classic and modern UI modes, then "ran into rendering/performance issues around the graphics engine, tile caching" and put the project on hold; repo archived — [OTLand 304835](https://otland.net/threads/10-98-poke-tibia-in-electronjs-and-c.304835/), [homevarzea/tibiajs](https://github.com/homevarzea/tibiajs) (archived)
- Qt 6 + original QML: reached static map rendering only; released because the author "no longer have[s] enough time to continue developing it" — [OTLand 305645](https://otland.net/threads/project-zero-experimental-tibia-client-using-the-original-qt-qml-interface.305645/), [omarcopires/project-zero](https://github.com/omarcopires/project-zero) (6★, pushed 2026-10-07)
- AI-agent Qt rewrite: self-reported "22.85%" progress; community skepticism about stability/security ("Reverse engineering the original doesn't automatically inherit its stability or security") — [OTLand 305772](https://otland.net/threads/custom-qt-client.305772/)
- Qt/QML + WASM port: claims "100% parity with CipSoft's client 15.33.0aa90c", created 2026-12-02, 0★, unverified — [qtclient/qtclient](https://github.com/qtclient/qtclient)
- In-place modernization: OTClient V9 (C++23 on OTCv8, new asset/protocol layers, 15.x target) — private beta, planned open source — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/); RmlUi inside OTC — demos only, 3★ — [OTLand 305852](https://otland.net/threads/showoff-the-future-of-otclient-ui-rmlui-skill-trees-cipsoft-style-relic-core.305852/)
- Godot / Bevy / WebGPU: no Tibia-protocol client found; only `caiofb47/TopdownMMO` (Godot 4, 0★) and the Rust server framework Ryot (AGPL-3.0, 32★, 2024) — [GitHub search](https://github.com/search?q=tibia+godot&type=repositories)
- Rust game (not OTC protocol): dyrah "A simple Tibia-like MORPG", 42★, GPL-3.0 — [repo](https://github.com/open-source-force/dyrah)
- Other web attempts and sizes: gravak (8★, 2026), otcts (27★, WIP), Tibia74-JS-Engine (20★, 2026-11), jeanbauer/tibia (67★, 2026-12), otwebclient (5★, 2023) — see table in section 2
- Community framing (2026): "Jedi's client, TFC and Project Zero are all worth checking out. I think it is a better time to work on these projects instead of OTC" vs. V9 author: "I don't believe we should abandon a project simply because its development has slowed down" — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/)

### Inferences
- The failure pattern is consistent: web/GUI-framework rewrites get an attractive, themeable UI quickly but stall at the tile engine/protocol/performance layer, which OTC has accrued over 15 years. OTC forks get the engine for free but keep the dated UI layer. A hybrid — OTC engine with a designer-friendly UI stack — is the direction two independent teams converged on in 2026 (RmlUi; "web-like OTUI").
- Building a new client "from scratch" in Unity/Godot/Bevy has no precedent of success in this ecosystem; the realistic decision is between (a) reskinning/extending Redemption's OTUI, (b) integrating a modern UI library into the OTC engine, or (c) waiting on/merging with OTClient V9, which is not yet open.

### Gaps
- No post-mortems with technical detail for OpenTibia-Unity or TibiaJS were found.
- qtclient's "100% parity" claim and Project Zero's renderer quality were not independently verified.
- Performance numbers comparing Redemption/OTCv8 with the official client are self-reported only (OTCv8: "60 fps on 11 years old computer", "5k FPS").
- Whether any closed/commercial custom clients (e.g. server-specific C++/Qt clients) exist beyond forum mentions was not researched.
