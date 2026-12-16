# Bots, automation, proxies and LLM/MCP integration for Tibia / OpenTibia clients and servers (state as of 2026-12-16)

> **Method / legend.** Researched without a search tool: primary pages were fetched directly; repo status (stars, `pushed_at`, `archived`) comes from the GitHub REST API on 2026-12-16; DuckDuckGo was used only for discovery, and items marked **[snippet]** were seen only as search snippets (page not fetched in full). Facts about the reader's own fork cite local `path:line` instead of a URL. Tags: **[OFFICIAL]** = concerns CipSoft official servers; **[OT]** = private-server tooling; **[ACTIVE]** = pushed within ~12 months; **[STALE]** = no push for 2+ years; **[TINY]** = <15 stars.

## 1. What hooking strategies do Tibia/OT bots use, and what are their strengths and weaknesses?

### Takeaway
Tibia automation uses four hook layers, often combined: (1) Lua modules embedded in otclient forks (OTCv8 `game_bot`, vBot), (2) MITM packet proxies that decrypt XTEA traffic (Blackd Proxy, TibiaAPI), (3) DLL injection / memory reading, and (4) pixel/CV + input simulation. Open-source activity in 2026 is concentrated in pixel bots and OTCv8-style Lua bots; the only existing Tibia MCP bot is a proxy + DLL-injection hybrid that needs administrator rights and memory offsets.

### Cited Findings

#### 1a. Client-embedded Lua modules [OT]
- OTClientV8's feature list includes "Advanced bot", "HTTP/HTTPS lua API with JSON support", "WebSocket lua API", "Rewritten path finding and auto walking"; it "reached 1 mln unique installations, including 250k android installations" in 2023. Binary repo: 308★, last push 2023-02-26 **[STALE]** — [OTCv8/otclientv8](https://github.com/OTCv8/otclientv8). Sources: 100★, last push 2024-07-20 **[STALE]** — [OTCv8/otcv8-dev](https://github.com/OTCv8/otcv8-dev).
- OTCv8 ships a `game_bot` module with vBot 4.8 as a default config — [modules/game_bot/default_configs/vBot_4.8/vBot/extras.lua](https://github.com/OTCv8/otcv8-dev/blob/master/modules/game_bot/default_configs/vBot_4.8/vBot/extras.lua).
- vBot: "main repository of bot profile for OTClientV8" with `cavebot/`, `targetbot/`, `vBot/` directories; 35★, last push 2024-03-06 **[STALE]** — [Vithrax/vBot](https://github.com/Vithrax/vBot).
- "kondrah's bot window ... press edit -> macros -> paste"; supports callbacks and sound alarms (`playAlarm()`) **[snippet]** — [OTLand: scripts/macros for kondras otclientv8 bot](https://otland.net/threads/scripts-macros-for-kondras-otclientv8-bot.267394/). A later post mentions an "otcv8 bot server" outage caused by "a bug in the botserver code" and the `otclient.ov~` domain being unreachable **[snippet]** — [page 4](https://otland.net/threads/scripts-macros-for-kondras-otclientv8-bot.267394/page-4) (suggests OTCv8 bots can be driven from a hosted remote server; unverified).
- nExBot: "High-performance Tibia bot for OTClientV8 and Opentibiabr's Otclient with smart targeting, cavebot, healing & multi-client support"; 11★, pushed 2026-12-06 **[ACTIVE][TINY]** — [mCodex/nExBot](https://github.com/mCodex/nExBot).
- CandyBot: "designed to fill the 'bot' gap for OTClient. Botting is a big part of OpenTibia"; 37★, last push 2023-03-21 **[STALE]** — [BenDol/otclient-candybot](https://github.com/BenDol/otclient-candybot).
- Older/smaller Lua bots: [GustavoBlaze/kingdom-bot](https://github.com/GustavoBlaze/kingdom-bot) (6★, 2019 **[STALE]**), [Gozzim/GozzimHUD](https://github.com/Gozzim/GozzimHUD) ("Tibia ZeroBot Scripts", 5★, pushed 2026-10-09).
- The reader's fork contains no bot module: `modules/` has 79 entries, none named `game_bot` (local: `modules/`).
  - **Correction, 2026-12-16:** wrong. The bot is the mod `mods/game_bot` ("Advanced OTClientV8 Bot"), which ships the `cavebot_1.3` and `vBot_4.8` default configs; it was missed because only `modules/` was searched.

#### 1b. Proxy / MITM at packet level [OT mainly; historically OFFICIAL]
- Blackd Proxy: "cavebot gratuito compatible con Tibia hasta la version 11.11. Open source" **[snippet]** — [blackdtools.es/blackdproxy.php](https://blackdtools.es/blackdproxy.php). GitHub repo (Visual Basic, 8★, created 2015, last push 2022-04-01 **[STALE]**): "Blackd Proxy for Tibia up to 10.99 rev5 and Tibia 11.10. Now all configs are available for free, for everybody" — [blackdtools/Blackd-Proxy-CLASSIC/releases](https://github.com/blackdtools/Blackd-Proxy-CLASSIC/releases).
- TibiaAPI (jo3bingham): "an open-source, cross-platform proxy written in C#" with two stated purposes, "Keeping track of protocol changes" and "Serving as a means to help and advance Open-Tibia servers (via abilities like map tracking)"; ships CLI apps `Record`, `Redact`, `Extract` (recordings → OTBM maps, item/monster/NPC lists), `Watch` (replays a recording to a client as a fake server). Setup: point the client's `loginWebService` at `http://127.0.0.1:7171/` and replace the RSA key with the Open-Tibia public key. GPL-3.0, 85★, last push 2025-04-24 — [jo3bingham/TibiaAPI](https://github.com/jo3bingham/TibiaAPI).
- TibiaTrace: "Analisador de protocolo do Tibia e proxy transparente escrito em C++23"; 27★, pushed 2026-12-09 **[ACTIVE]** — [luanluciano93/TibiaTrace](https://github.com/luanluciano93/TibiaTrace).
- Others: [ubap/z07](https://github.com/ubap/z07) ("A high-performance Go MITM proxy and automation engine", 5★, pushed 2026-03-01), [beats-dh/proxy](https://github.com/beats-dh/proxy) (Rust "tibia proxy client", 2★, 2026-02), [d33tah/tibiaproxy](https://github.com/d33tah/tibiaproxy) ("An experimental Tibia MMORPG proxy", Python, 2014 **[STALE]**). GitHub "tibia proxy" search: 13 repos — [search API](https://api.github.com/search/repositories?q=tibia+proxy).
- pumanitro/tibia-ots-mcp-bot: "A man-in-the-middle proxy bot for the DBVictory game, controlled through Claude Code via MCP"; "intercepts and decrypts all game traffic using XTEA encryption keys"; "patches the client's memory to redirect traffic through 127.0.0.1"; 1★, created 2026-02-14, last push 2026-03-10 — [pumanitro/tibia-ots-mcp-bot](https://github.com/pumanitro/tibia-ots-mcp-bot).

#### 1c. DLL injection / memory reading
- pumanitro's DLL "hooks XTEA encrypt", "walks creature map tree" (`std::map<uint32, Creature*>` every 100 ms), "calls Game::attack() from the game thread via WndProc hook", "reads player health directly from game memory"; DLL ↔ Python over a named pipe; "Claude Code must be running as Administrator for memory patching to work"; "Windows (required for memory patching and DLL injection)". README states these are "capabilities that can't be achieved through the proxy alone" — [pumanitro/tibia-ots-mcp-bot](https://github.com/pumanitro/tibia-ots-mcp-bot).
- Classic TibiaAPI (memory-reading, exported from code.google.com): 12★, last push 2020 **[STALE]** — [ianobermiller/tibiaapi](https://github.com/ianobermiller/tibiaapi); packet sniffer 6★ — [AtefR/Sniffer](https://github.com/AtefR/Sniffer).
- [supergillis/tibia-hook](https://github.com/supergillis/tibia-hook): "a shared library that can be injected into the Tibia process. It can intercept and fake packets from client and server"; archived, 2012 **[STALE]**. [lolrapa/Tibia-Server-Packet-Reader](https://github.com/lolrapa/Tibia-Server-Packet-Reader): "intercepts packet sent to server by tibia via dll injection" (C#, 2015 **[STALE]**). [ismaelfsilva/Tibia12Api](https://github.com/ismaelfsilva/Tibia12Api): "C++ API library for Open Tibia protocol 12.x - packet structures, game protocol, and memory operations"; archived.
- [MUN1Z/MBot](https://github.com/MUN1Z/MBot): C# bot "utilizando as bibliotecas TibiaApi e kedrahcore" (2016 **[STALE]**).

#### 1d. Pixel / computer vision + input simulation (works against the unmodified official client)
- PyTibia: "Fastest Tibia PixelBot. A great bot for Auto, Cavebot, Healing, Macro, Refill, Targeting and Training!"; 294★, pushed 2026-04-28 **[ACTIVE]** — [lucasmonstrox/PyTibia](https://github.com/lucasmonstrox/PyTibia). It is the top-starred of 341 repos for "tibia bot" — [search API](https://api.github.com/search/repositories?q=tibia+bot).
- [paulordyl/TibiaPilotNG](https://github.com/paulordyl/TibiaPilotNG) ("The most advanced PixelBot for Tibia with Cavebot, Refiller, Depositer and more", 61★, pushed 2026-03-05), [wojtas99/OTibia_Bot](https://github.com/wojtas99/OTibia_Bot) ("EasyBot is great to automate almost every action in Tibia game", 127★, pushed 2026-05-28), [MuriloChianfa/TibiaAuto12](https://github.com/MuriloChianfa/TibiaAuto12) ("PixelBot For Tibia Client v.12 (Ready To Global)", 192★, archived, last push 2022-12 **[STALE]**).
- AutoHotkey: [Nhan2904/tibia-nodie-companion](https://github.com/Nhan2904/tibia-nodie-companion) ("Tibia Nodie Alternative 2026: Open-Source AutoHotkey Healing Macros and Scripts for Windows"; 54★; created 2026-09-21, pushed 2026-12-15; repo topics include `battleeye`), [alfredomtx/oldbot](https://github.com/alfredomtx/oldbot) ("50,000+ lines of AutoHotkey v1, open sourced after 8 years", 17★), [sergiorosendo/tibia_nodie](https://github.com/sergiorosendo/tibia_nodie) (2020 **[STALE]**).
- [jmjp/PyTibiaBot](https://github.com/jmjp/PyTibiaBot) ("Simple bot made for tibia, with pyautogui, opencv", 2019 **[STALE]**); [cnmoro/TibiaAutoHealer](https://github.com/cnmoro/TibiaAutoHealer) ("works by checking the colors of the game pixels", 2019 **[STALE]**).
- Low-trust promotional repo (claim not verified): [Exaurportrays/Tibia-Open-Tibia-Bot-Farmer-2026](https://github.com/Exaurportrays/Tibia-Open-Tibia-Bot-Farmer-2026) ("undetected bot for Windows 10/11...").

#### 1e. Closed-source / commercial
- MageBot: "new professional client modification for the MMORPG Tibia ... because of the recent anti-bot stance taken by Cipsoft, our software is only officially licensed and recommended for use on otserv" **[snippet]** — [tibiadb.com](http://tibiadb.com/).
- [bmega-net/bbot](https://github.com/bmega-net/bbot): "BBot is an advanced client modification for Tibia" (Pascal, 11★, last push 2022-12 **[STALE]**); [TheUltDev/XenoBotScripts](https://github.com/TheUltDev/XenoBotScripts): "Bot scripts powered by XenoBot" (Lua, 9★, 2019 **[STALE]**).
- Commercial listings surfaced by search, not fetched, technique unknown **[snippet]**: [tibiacopilot.com](https://www.tibiacopilot.com/) ("Your Tibia character, on autopilot"); [drenoxbot.com/en/cipsoft](https://drenoxbot.com/en/cipsoft) (claims an "anti-detection system invisible to anti-cheats, including BattlEye" for a 2027 plan, and that it "already runs on OTs using the CipSoft client"); [tibiapilot.com/compare](https://tibiapilot.com/compare) (compares TibiaPilot with TibiaBot NG, ElfBot, vBot, BlackD Proxy, TibiaAuto).

### Inferences
- Comparison derived from the findings above (assessment, not a sourced claim):

| Strategy | State fidelity | Robustness | Platforms | Needs |
|---|---|---|---|---|
| Embedded Lua (OTCv8 `game_bot`, vBot) | Exact (tiles, creatures, containers) | Tied to client fork maintenance | Whatever the client builds for (OTCv8: Windows/Android/Linux/macOS) | A modifiable client; server acceptance |
| MITM proxy | Exact for parsed packets | Breaks on protocol change (TibiaAPI lists tracking changes as a core purpose) | Any OS with a TCP stack | Login/RSA redirection; XTEA session key |
| DLL injection / memory | Exact, fastest | Fragile (offsets), crashes | Windows, admin rights | Per-version offsets |
| Pixel/CV + input | Approximate (OCR/template matching) | UI- and resolution-sensitive | Windows mostly | Nothing but the official client |

- The proxy + DLL stack in the only Tibia MCP bot exists to recover things an embedded client already has as API calls (creature list, HP, native attack). For an otclient fork owner, strategies 1b–1d are largely redundant.
- Pixel bots dominate public GitHub stars because they are the only option on official servers, not because they are technically best.

### Gaps
- OTLand thread content (OTCv8 "bot server", kondrah bot API surface) is snippet-level only.
- No reliable usage or market-share data for Blackd Proxy, MageBot, XenoBot, BBot; current maintenance status of MageBot/XenoBot unknown.
- TibiaBot NG / ElfBot (historical closed-source bots) were not researched.

## 2. What open-source projects expose Tibia/OpenTibia protocol or game state?

### Takeaway
There is no single maintained protocol specification; protocol knowledge lives in server implementations (TFS, Canary, Crystal, small Rust/Go servers) and proxy libraries (TibiaAPI in C#, TibiaTrace in C++). "Headless bot" and "server-side bot" projects exist but are tiny prototypes, and no first-party bot API was found for TFS or Canary.

### Cited Findings

#### Protocol documentation
- No canonical "OTServ protocol" document was found. Search surfaced an auto-generated DeepWiki page for TFS's protocol system ([deepwiki.com/otland/forgottenserver/6.1-protocol-system](https://deepwiki.com/otland/forgottenserver/6.1-protocol-system)), an OTLand thread on "Tibia 14 Packet Structure" ([otland.net](https://otland.net/threads/tibia-14-packet-structure.290345/)), and the general server-setup guide [docs.otland.net](https://docs.otland.net/).
- GitHub search "tibia protocol" returns only 16 repositories in total — [search API](https://api.github.com/search/repositories?q=tibia+protocol).

#### Server implementations (the de-facto protocol reference)
- The Forgotten Server: "A free and open-source MMORPG server emulator written in C++ ... a fork of the OpenTibia Server project"; 1,854★, pushed 2026-12-14 **[ACTIVE]**; README links a Scripting Reference and recommends OTClient at `mehah/otclient` — [otland/forgottenserver](https://github.com/otland/forgottenserver).
- Canary: "Canary Server 15.25 for OpenTibia community"; 678★, pushed 2026-12-10 — [opentibiabr/canary](https://github.com/opentibiabr/canary). Crystal Server: "for 15.30 protocol"; 136★, pushed 2026-12-14 — [zimbadev/crystalserver](https://github.com/zimbadev/crystalserver). OpenCoreMMO: "Modern MMORPG server emulator written in C#"; 495★, pushed 2026-12-15 — [OpenCoreMMO/OpenCoreMMO](https://github.com/OpenCoreMMO/OpenCoreMMO).
- Upstream otclient: 709★, last push 2024-09-14 **[STALE]** — [edubart/otclient](https://github.com/edubart/otclient).

#### Packet / protocol libraries by language
- C#: TibiaAPI (see §1b) — [jo3bingham/TibiaAPI](https://github.com/jo3bingham/TibiaAPI); map extraction from packets — [jo3bingham/sharpmaptracker](https://github.com/jo3bingham/sharpmaptracker) ("read and parse Tibia packets to extract map information, and it saves the extracted map as a OpenTibia map (OTBM)", 23★, 2016 **[STALE]**).
- C++: TibiaTrace (see §1b).
- Go: [ubap/z07](https://github.com/ubap/z07); status-protocol client — [mic-kul/open-tibia-status-protocol-golang](https://github.com/mic-kul/open-tibia-status-protocol-golang) (2018 **[STALE]**).
- Rust: [diegoQuinas/oxidia](https://github.com/diegoQuinas/oxidia) ("an Open Tibia server written in Rust (protocol 10.98, OTClient Redemption)", 8★, pushed 2026-10-24), [rsribeiro/legbone](https://github.com/rsribeiro/legbone) ("Experimental server for early versions (1.0 to 6.x) of the game Tibia made in Rust", 21★, pushed 2026-06-19), [Inquis1t0r/OxideTibia](https://github.com/Inquis1t0r/OxideTibia) ("supporting the classic 7.6 protocol"), [vccolombo/tibia-server-login](https://github.com/vccolombo/tibia-server-login) ("handles Tibia 7.6 protocol login", 2022 **[STALE]**).
- Python/Perl: [cymruu/python-tibia](https://github.com/cymruu/python-tibia) ("Playing with tibia packets", 2018 **[STALE]**), [athreef/Game-Tibia-Packet](https://github.com/athreef/Game-Tibia-Packet) ("Session layer support for the MMORPG Tibia", Perl), [athreef/Crypt-XTEA](https://github.com/athreef/Crypt-XTEA), packet captures — [a3f/tibia-pcaps](https://github.com/a3f/tibia-pcaps). GitHub "tibia packet" search: 20 repos — [search API](https://api.github.com/search/repositories?q=tibia+packet).
- No actively maintained pure Python/JS/Go/Rust *client-side* protocol library comparable to TibiaAPI was found.

#### Headless and server-side bots
- tibia-playerbots-project: "A Tibia 8.60 real-map server built toward a population made mostly of autonomous players ... Bots run inside the server as database-backed `Player` objects: no graphical client, network connection, external bot API, renderer, or dedicated thread is required for each bot." Shared controller handles hunting regions, navigation, combat, healing, looting, depots, NPC trade, banking, spells, death recovery; "This is a prototype, not a simulated population"; integrates Giorox Angelion TFS 1.5 downgrade 8.6 and OTClient Redemption (`opentibiabr/otclient`); 4★, created 2026-07-24, pushed 2026-12-15 — [adrunkhuman/tibia-playerbots-project](https://github.com/adrunkhuman/tibia-playerbots-project).
- Headless clients: [luanluciano93/nexus-bot-stress](https://github.com/luanluciano93/nexus-bot-stress) ("Stress test de alta performance para servidores Canary/OpenTibiaBR (Tibia 15.23) - Rust + tokio", 1★, pushed 2026-12-13), [Brunofhf/rookbot](https://github.com/Brunofhf/rookbot) (Python, 0★). GitHub "opentibia bot" search: 6 repos — [search API](https://api.github.com/search/repositories?q=opentibia+bot).
- Server-side scripting reference: [TFS Script Interface wiki](https://github.com/otland/forgottenserver/wiki/Script-Interface) (linked from the TFS README; page not read in detail).

### Inferences
- For a client-side MCP bridge none of these libraries are needed: the client already parses every packet into game objects.
- Server-side bots (playerbots style) are the natural home for "AI-driven NPC population" features, since the server owns complete state and can act without a network round trip; a client-side agent is the right tool when the goal is a player-like agent, tooling, or reuse across servers.
- "Canary/TFS bot API": none found; bots are implemented by modifying the server source.

### Gaps
- TFS/Canary script layout (creaturescripts/actions/talkactions/"revscriptsys") and any non-Lua scripting support were not verified from a source.
- No first-party bot API documentation for TFS or Canary found; search was not exhaustive.

## 3. What anti-cheat / bot detection exists, and what are the ToS / legal implications?

### Takeaway
On official Tibia any automation is a rule violation (§3b "Using Unofficial Software to Play"), backed by client-side BattlEye since March 2017 and sanctions up to permanent account deletion without warning. On private servers no anti-bot mechanism was found in TFS or Canary; whether bots are allowed is the server owner's decision.

### Cited Findings

#### Official servers [OFFICIAL]
- Tibia Rules §3 Cheating: "a) Bug Abuse — Exploiting obvious errors of the game or any other part of CipSoft's services. b) Using Unofficial Software to Play — Manipulating the official client program or using additional software to play the game." — [tibia.com/support/tibiarules.php](https://www.tibia.com/support/tibiarules.php).
- Sanctions: "Violating or attempting to violate the Tibia Rules may lead to a temporary suspension of characters and accounts. In severe cases the removal or modification of character skills, attributes and belongings, as well as the permanent removal of characters and accounts without any compensation may be considered ... can be imposed without any previous warning." Also §5b "Attacking CipSoft Service — Attacking, disrupting or damaging the operation of any CipSoft server" and §5c "Violating any applicable law, the Tibia Service Agreement or rights of third parties." — same page.
- Extended agreement: "CipSoft GmbH reserves the right to temporary or permanently discontinue the game service for users if they violate one or more of the game rules." **[snippet]** — [extended agreement](https://www.tibia.com/support/?subtopic=legaldocuments&page=extendedagreement); [Tibia Service Agreement](https://www.tibia.com/support/agreement.php); [BattlEye EULA](https://www.tibia.com/support/battleye.php).
- BattlEye: CipSoft announced the integration on 2017-02-15; it went live 2017-03-21 "Starting today the anti-cheat solution by Tübingen based BattlEye Innovations' is a part of the Tibia Client. Running in the background, BattlEye acts as a protective shield which prevents the use of cheats ingame. Data will be collected and analysed during the initial testing phase." **[snippet]** — [CipSoft press release](https://www.cipsoft.com/en/122-cooperation-with-battleye-innovations); "On February 15, 2017 CipSoft announced it would integrate BattlEye into Tibia. This integration started on March 21, 2017" **[snippet]** — [TibiaWiki: BattlEye](https://tibia.fandom.com/wiki/BattlEye); CipSoft FAQ: "The sole purpose of BattlEye is to detect and prevent the use of cheat programs" **[snippet]** — [tibia.com support entry 115](https://www.tibia.com/support/?subtopic=gethelp&entryid=115).
- Third-party corroboration from TibiaAPI's README: "Because of BattlEye, Windows support is limited to official servers not protected by BattlEye (Zuna and Zunera). However, currently, TibiaAPI can be used with ANY official server on Linux and macOS ... it's quite possible that CipSoft/BattlEye will eventually block its use ... I also do NOT recommend using this library with your main account(s)". The text appears to date from the Zuna/Zunera era and may be outdated — [jo3bingham/TibiaAPI](https://github.com/jo3bingham/TibiaAPI).
- Earlier enforcement initiative: "Anti-Cheating Measures Reloaded" **[snippet]** — [tibia.com news 1207](https://www.tibia.com/news/?subtopic=newsarchive&id=1207).

#### Private servers [OT]
- Neither the TFS nor the Canary README mentions anti-bot or anti-cheat features — [otland/forgottenserver](https://github.com/otland/forgottenserver), [opentibiabr/canary](https://github.com/opentibiabr/canary).
- The only "guard" toolkit surfaced is DDoS defense, not bot detection: "Monitor toolkit for Tibia / Open Tibia servers. Packet-level iptables mitigation, SYN-flood throttling, attack forensics (pcap), Discord alerts" — [FeTads/otguard](https://github.com/FeTads/otguard).
- Bot-capable clients are distributed to server owners for customization: OTCv8's README has a "Quick Start for server owners" section — [OTCv8/otclientv8](https://github.com/OTCv8/otclientv8). At least one server project embraces bots as players — [adrunkhuman/tibia-playerbots-project](https://github.com/adrunkhuman/tibia-playerbots-project).
- Server-side rule enforcement exists only insofar as owners script it (e.g., Tibia's own `game_ruleviolation` UI module exists in the reader's client, local: `modules/game_ruleviolation/`).

### Inferences
- CipSoft's lever is contractual: account/character sanctions under the Tibia Rules and Service Agreement. Bot or MCP work on an otclient fork should be scoped and documented as private-server tooling.
- On private servers the practical constraint is each owner's rules, not a technical control; nothing found prevents a custom client from exposing an agent API.

### Gaps
- No case law or criminal precedent regarding Tibia botting found; nothing here is legal advice.
- Current BattlEye detection techniques, and whether the Linux/macOS gap described in TibiaAPI's README still exists, could not be verified.
- Per-server bot policies for popular OT servers were not surveyed.

## 4. What exists at the intersection of LLM agents and games, including Tibia?

### Takeaway
Tibia + MCP is a brand-new niche: 10 GitHub repos, all created in 2026, at most 11 stars, and only one drives a character (via proxy + DLL injection); the rest wrap TibiaWiki or TibiaData. In the wider field, API/code-driven agents (Voyager, Factorio Learning Environment) handle long-horizon tasks that screen + keyboard agents (SIMA, Cradle) do not, and that API-driven style matches the Lua interface an otclient fork already has.

### Cited Findings

#### Tibia-specific MCP and LLM projects
- GitHub search "tibia mcp": 10 repositories — [search API](https://api.github.com/search/repositories?q=tibia+mcp).
  - **Gameplay control:** [pumanitro/tibia-ots-mcp-bot](https://github.com/pumanitro/tibia-ots-mcp-bot) ("DBVictory Bot"), 1★, created 2026-02-14, last push 2026-03-10. MCP tools listed in the README: `walk`, `autowalk`, `stop`, `turn`; `attack`, `follow`, `set_fight_modes`; `say`, `use_item`, `move_item`, `look_at`; `list_actions`, `toggle_action`, `remove_action`, `restart_action`; cavebot `start_recording`/`stop_recording`/`list_recordings`/`play_recording`/`stop_playback`/`delete_recording`; `get_status`, `send_ping`, `logout`. Architecture: `mcp_server.py` → `proxy.py` (XTEA) → `protocol.py` → `game_state.py`, plus `dll_bridge.py` and a dashboard API over WebSocket `ws://127.0.0.1:8090` and HTTP `127.0.0.1:8089`. Dependencies: `pymem mcp websockets`. "Claude Code sends commands to the MCP server, which translates them into game packets." Background "actions" are pluggable Python scripts (auto_targeting, eat_food, power_up, speed_up, auto_rune, cavebot, packet_sniffer, full_light).
  - **Knowledge/data only (no gameplay):** [miltonhit/tibia_mcp](https://github.com/miltonhit/tibia_mcp) ("Give your AI access to the entire TibiaWiki database", 11★, pushed 2026-06-14), [tibia-sh/tibiawiki-mcp](https://github.com/tibia-sh/tibiawiki-mcp) ("An offline MCP server for TibiaWiki"), [tibia-sh/mcp.tibia.sh](https://github.com/tibia-sh/mcp.tibia.sh) ("The hosted TibiaWiki MCP server at https://mcp.tibia.sh/wiki, deployed to Cloudflare", pushed 2026-12-11), [tibiadata/tibiadata-api-mcp](https://github.com/tibiadata/tibiadata-api-mcp) (created 2026-11-15), [tibia-cacau/tibia-damage-mcp](https://github.com/tibia-cacau/tibia-damage-mcp) (pushed 2026-12-13); no-description repos [caioavidal/TibiaMcp](https://github.com/caioavidal/TibiaMcp) (C#) and [Kadokk/Tibia_MCP](https://github.com/Kadokk/Tibia_MCP) (TypeScript).
- "tibia llm" search: [ecuracosta/TibiaLore](https://github.com/ecuracosta/TibiaLore) ("turns Tibia quests into immersive, narrated stories using AI (LLMs, TTS), web scraping, and a Discord bot with lore, dialogue, and music", 3★, pushed 2025-03-30), [nadson-dr/tibia-radar](https://github.com/nadson-dr/tibia-radar) ("Aplicação com IA e LLM com intuito de avaliar personagens em leilão"), [ssbreno/krathus-forge-tibia-llm](https://github.com/ssbreno/krathus-forge-tibia-llm) — [search API](https://api.github.com/search/repositories?q=tibia+llm).
- No LLM-driven NPC or AI-populated OT server was found beyond these.

#### MCP servers for other games
- [yuniko-software/minecraft-mcp-server](https://github.com/yuniko-software/minecraft-mcp-server): "A Minecraft MCP Server powered by Mineflayer API. It allows to control a Minecraft character in real-time, allowing AI assistants to build structures, explore the world, and interact with the game environment through natural language instruction"; TypeScript, 850★, created 2025-03-20, pushed 2026-04-04. Underlying bot library: [PrismarineJS/mineflayer](https://github.com/PrismarineJS/mineflayer) ("Create Minecraft bots with a powerful, stable, and high level JavaScript API", 7,864★, pushed 2026-12-13).
- Note: GitHub search for "mcp minecraft" is dominated by the Minecraft "Mod Coder Pack", which also abbreviates to MCP — [search API](https://api.github.com/search/repositories?q=mcp+minecraft).

#### LLM game-agent research and benchmarks
- **Voyager** (NVIDIA, Caltech, UT Austin, Stanford; 2023): "the first LLM-powered embodied lifelong learning agent in Minecraft"; three components: "an automatic curriculum that maximizes exploration", "an ever-growing skill library of executable code", and "a new iterative prompting mechanism that incorporates environment feedback, execution errors, and self-verification". "We opt to use code as the action space instead of low-level motor commands." Reported results: "3.3x more unique items, travels 2.3x longer distances, and unlocks key tech tree milestones up to 15.3x faster than prior SOTA" — [voyager.minedojo.org](https://voyager.minedojo.org/), [arXiv 2305.16291](https://arxiv.org/abs/2305.16291). Code: 7,376★, last push 2024-04-03 **[STALE]** — [MineDojo/Voyager](https://github.com/MineDojo/Voyager).
- **SIMA** (Google DeepMind; 2024-03): "Scalable Instructable Multiworld Agent, a generalist AI agent for 3D virtual settings"; "Our AI agent doesn't need access to a game's source code, nor bespoke APIs. It requires just two inputs: the images on screen, and simple, natural-language instructions provided by the user. SIMA uses keyboard and mouse outputs"; trained with eight studios on nine games; "evaluated across 600 basic skills"; tasks "that can be completed within about 10 seconds" — [DeepMind blog](https://deepmind.google/discover/blog/sima-generalist-ai-agent-for-3d-virtual-environments/), [arXiv 2404.10179](https://arxiv.org/abs/2404.10179). Follow-up "SIMA 2: An Agent that Plays, Reasons, and Learns With You in Virtual 3D Worlds" (November 2025) — [DeepMind blog](https://deepmind.google/blog/sima-2-an-agent-that-plays-reasons-and-learns-with-you-in-virtual-3d-worlds/).
- **Cradle** (BAAI; 2024): "perform complex computer tasks via the same unified interface humans use, i.e. screenshots as input and keyboard & mouse operations as output"; environments: Red Dead Redemption 2, Stardew Valley, Cities: Skylines, Dealer's Life 2 and desktop software; "RDR2 ... requires real-time combat, so we need to pause the game to wait for GPT-4o's response and then unpause the game to execute the actions" — [BAAI-Agents/Cradle](https://github.com/BAAI-Agents/Cradle), [arXiv 2403.03186](https://arxiv.org/abs/2403.03186). 2,617★, last push 2024-11-07 **[STALE]**.
- **Factorio Learning Environment** (2025): "a high-level Python API to Factorio, ii) a persistent coding environment for LLM agents to interact with the game through iterative program synthesis, and iii) a Python object model of game entities" **[snippet]** — [arXiv 2503.09617](https://arxiv.org/abs/2503.09617), [JackHopkins/factorio-learning-environment](https://github.com/JackHopkins/factorio-learning-environment).

### Inferences
- No public LLM agent was found that uses a Tibia client's embedded Lua API; the single gameplay example uses the heaviest hooking stack. A Lua-native MCP bridge in an otclient fork would be the first of its kind that GitHub search shows.
- Research pattern: structured API plus code-as-action (Voyager, FLE) yields composable, stored, verifiable skills; vision + keyboard (SIMA, Cradle) is general but limited to short tasks and needs real-time games paused while the model thinks. Tibia is real-time, so the practical design is an LLM that writes or selects Lua policies executed by the client loop, rather than one that issues keystrokes.
- Closest architectural precedent: `minecraft-mcp-server` is an external Node process wrapping a bot library and speaking MCP to the host; the analogue is a bridge process connected to an otclient Lua module.

### Gaps
- The Factorio Learning Environment details are snippet-level only.
- A broader enumeration of game MCP servers failed (GitHub search rate-limited on "mcp game").
- No benchmark or paper on LLM agents in Tibia found; no vendor blog (e.g., a Gemini/Claude "plays Minecraft via MCP" post) was verified.

## 5. What would an MCP server on an otclient fork need to expose, and what does the Lua API already provide?

### Takeaway
In the reader's fork, every required action, state getter, and event hook is already one Lua call (`g_game.*`, `g_map.*`, object methods, `g_game.on*` callbacks). What is missing is transport: the fork has HTTP and WebSocket *clients* exposed to Lua but no server endpoint, so an MCP bridge is glue code plus one new embedded endpoint or an external bridge process.

### Cited Findings
All items below are from the reader's fork at `C:\Users\diego\projects\otclient` (bindings live in `src/client/luafunctions.cpp`, not the stock `luaglobals.cpp`).

#### Actions already bound to Lua (`g_lua.bindSingletonFunction("g_game", ...)`)
- Movement: `walk` (261), `autoWalk` (262), `forceWalk` (263), `turn` (264), `stop` (265).
- Targeting/combat: `attack` (280), `cancelAttack` (281), `follow` (282), `cancelFollow` (283), `cancelAttackAndFollow` (284).
- Items and containers: `look` (266), `move` (267), `moveToParentContainer` (268), `rotate` (269), `wrap` (270), `use` (271), `useWith` (272), `useInventoryItem` (273), `useInventoryItemWith` (274), `findItemInContainers` (275), `open` (276), `openParent` (277), `close` (278), `refreshContainer` (279).
- Chat and NPC: `talk` (285), `talkChannel` (286), `talkPrivate` (287), `openPrivateChannel` (288), `requestChannels` (289), `joinChannel` (290), `leaveChannel` (291), `closeNpcChannel` (292), party functions (296–301).

#### State already bound
- Session/meta: `g_game.getContainers` (360), `getLocalPlayer` (365), `getProtocolVersion` (367), `getClientVersion` (369), `getWorldName` (374).
- Map queries: `g_map.getTile` (167), `getTiles` (168), `getThing` (159), `getCreatureById` (171), `getSpectators` (173), `getSpectatorsInRange` (174), `getSpectatorsInRangeEx` (175), `getSpectatorsByPattern` (217), `findPath` (176), `findEveryPath` (216), `isSightClear` (214), `findItemsById` (209).
- Objects: `Tile:getThings` (1056), `Tile:getItems` (1057), `Tile:getTopThing` (1060), `Tile:getPosition` (1067); `Thing:getPosition` (542), `Thing:getTile` (541); `Creature:getName` (649), `getHealthPercent` (650), `getManaPercent` (651), `getDirection` (662); `LocalPlayer:getHealth` (1011), `getMaxHealth` (1012), `getMana` (1017), `getStamina` (1024), `getSkillLevel` (1008), `getSkillLevelPercent` (1010), `getExperience` (1014), `getLevel` (1015); `Container:getItems` (503), `getItemsCount` (504), `getName` (506), `getCapacity` (508); `Item:getCount` (833), `getName` (861); `UIMap:getPosition` (1224), `getTile` (1225), `getSpectators` (1230).

#### Events already dispatched into Lua (`g_lua.callGlobalField("g_game", "<event>", ...)`)
- `src/client/game.cpp`: `onDeath` (228), `onTextMessage` (280), `onTalk` (285), `onWalk` (683), `onAutoWalk` (716), `onForceWalk` (759), `onUse` (859), `onUseWith` (887), `onCancelAttackAndFollow` (1040), `onAttackingCreatureChange` (1748), `onFollowingCreatureChange` (1759), `onFightModeChange` (249), `onChaseModeChange` (250), `onGameStart` (193), `onGameEnd` (206), `onLogin` (153), `onPing` (257), `onModalDialog` (505), `onOpenNpcTrade` (453), `onPlayerGoods` (458), `onChannelList` (339), `onAddVip` (385).
- `src/client/localplayer.cpp`: `onResourcesBalanceChange` (618). `src/client/protocolgameparse.cpp`: `onNpcChatWindow` (813), `onChangeWorldTime` (891).

#### Networking already present
- Client side only: `src/framework/pch.h` includes `IXHttp.h`, `IXHttpClient.h`, `IXWebSocket.h`, `IXWebSocketMessage.h` (lines 93–97); `vcpkg.json` lists `ixwebsocket` (34) and `luajit` (47). Lua receives `g_http` callbacks `onGet`, `onPost`, `onGetProgress`, `onPostProgress`, `onDownload`, `onDownloadProgress`, `onWsOpen`, `onWsMessage`, `onWsError`, `onWsClose` (`src/framework/net/protocolhttp.cpp`: 200–255, 443–502, 958–1012). The browser build uses `emscripten_websocket_*` (`protocolhttp.cpp`: 529–560).
- No server: a case-insensitive search of `src/**/*.{h,cpp,lua}` for `IXWebSocketServer|IXHttpServer|WebSocketServer|HttpServer|remoteServer|enableRemote` returns no matches.
- Threading: "The Close callback runs on the WebSocket's own worker thread" and cleanup is deferred to the dispatcher (`protocolhttp.cpp`: 991–993, 939–943), so anything called from a socket callback must be marshalled to the main thread before touching game state.

### Inferences
- Mapping to MCP primitives: **resources** = snapshot builders over the getters above (player, tile, nearby creatures, containers, path preview); **tools** = thin wrappers over the bound actions (one tool each, or coarser "go to position" built on `findPath` + `autoWalk`); **events** = the `on*` hooks turned into notifications or resource updates. Nearly all of it is glue.
- Integration shapes, given no server exists today: (a) add an embedded WebSocket/HTTP server in C++ (the vendored `ixwebsocket` library ships server classes, though the fork uses none) and speak MCP Streamable HTTP directly from the client; (b) keep C++ untouched and write a Lua module that uses the existing `g_http` WebSocket *client* to dial out to an external bridge process written with the Python/TypeScript MCP SDK; (c) stdio only if the MCP host is the process that launches the client.
- What "improving or rebuilding the client" could add beyond glue: a documented, thread-safe read-only state API (deterministic snapshots including full creature and tile lists), a structured event log, a headless/no-render mode for running many agents in evaluation harnesses (Voyager/SIMA style), and exposing client-side pathfinding as an agent tool.
- Relative to other hook layers (§1), the embedded route gives exact HP/mana/positions with no XTEA/RSA work, no memory offsets, no administrator rights, and no per-version packet tracking; its cost is that it only works where this client is used (private servers).

### Gaps
- `g_map` event hooks (e.g., creature appear/disappear, tile update) were not searched; only `g_game` events were enumerated.
- Inventory getter names and `getMaxMana`-style accessors were not individually verified.
- A JSON API (`g_json`) in this fork was not verified in this pass.
- Constraints on embedded servers for the Android and browser (Emscripten) builds were not researched.

## 6. What does MCP look like as of 2026, and how would a C++/Lua desktop client integrate?

### Takeaway
The current specification revision is 2026-07-28: JSON-RPC 2.0 with stateless, self-contained requests and two standard transports (stdio and Streamable HTTP), plus custom transports. Official SDKs exist for ten languages (TypeScript, Python, Rust, Go, C#, Java, Kotlin, Swift, Ruby, PHP) but not C++ or Lua, so a C++/Lua client integrates either by embedding an HTTP endpoint or by pairing with a small bridge process in an SDK language.

### Cited Findings

#### Protocol
- Current revision 2026-07-28. "The protocol uses JSON-RPC 2.0 messages"; "Stateless, self-contained requests"; "Per-request capability negotiation". Servers offer Resources, Prompts, Tools; clients may offer Elicitation; utilities include "Progress tracking, Cancellation, Subscriptions, Completion, Pagination, Caching, Error reporting" — [Specification overview](https://modelcontextprotocol.io/specification/latest).
- Extensions are opt-in and capability-negotiated; notable ones are **Tasks** ("Asynchronous execution of long-running operations, with polling, mid-flight input, and durable handles"), **Skills over MCP** ("Rich, structured instructions for agent workflows"), and **MCP Apps** ("Interactive UI elements ... rendered inline within conversations") — same page; [Extensions overview](https://modelcontextprotocol.io/extensions/overview); [modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps).

#### Transports
- "Protocol semantics are identical on every transport. A transport is a binding." Standard bindings: "stdio: newline-delimited messages over the standard streams of a client-launched subprocess" and "Streamable HTTP: each message is an HTTP POST to a single MCP endpoint; replies arrive as a JSON object or a request-scoped SSE stream" — [Transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports), [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio), [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http).
- Message directions: "servers do not initiate JSON-RPC requests and clients do not send JSON-RPC responses"; a binding "MUST deliver ... server-sent responses and notifications to the client" — same page.
- Custom transports: clients and servers "MAY implement additional custom transport mechanisms ... over any communication channel that supports bidirectional message exchange"; those over "a reliable bidirectional byte stream (e.g., Unix domain sockets or TCP) SHOULD reuse the stdio framing". "Earlier protocol revisions established a connection-scoped session with an initialize handshake and allowed servers to initiate JSON-RPC requests", with fallback rules for interoperating — same page.

#### Official SDKs (GitHub API, 2026-12-16)
- [typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) 13,926★; [python-sdk](https://github.com/modelcontextprotocol/python-sdk) 25,167★ (MIT); [rust-sdk](https://github.com/modelcontextprotocol/rust-sdk) 4,237★; [go-sdk](https://github.com/modelcontextprotocol/go-sdk) 5,477★ ("Maintained in collaboration with Google"); [csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk) 4,691★ ("Maintained in collaboration with Microsoft"); [java-sdk](https://github.com/modelcontextprotocol/java-sdk) 3,776★ ("with Spring AI"); [kotlin-sdk](https://github.com/modelcontextprotocol/kotlin-sdk) 1,505★ ("with JetBrains"); [swift-sdk](https://github.com/modelcontextprotocol/swift-sdk) 1,605★ ("with Apple"); [php-sdk](https://github.com/modelcontextprotocol/php-sdk) 1,700★; [ruby-sdk](https://github.com/modelcontextprotocol/ruby-sdk) 980★. All were last pushed between 2026-12-09 and 2026-12-16.
- No C++ or Lua SDK in the official organization: `modelcontextprotocol/cpp-sdk` and `modelcontextprotocol/lua-sdk` both return HTTP 404 — [api.github.com/repos/modelcontextprotocol/cpp-sdk](https://api.github.com/repos/modelcontextprotocol/cpp-sdk), [api.github.com/repos/modelcontextprotocol/lua-sdk](https://api.github.com/repos/modelcontextprotocol/lua-sdk).
- Ecosystem tooling: official community registry [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry); "Deterministic testing tools for MCP servers" [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector); reference servers [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers).

### Inferences
- stdio assumes the MCP host launches the server process, so a user-launched GUI client cannot simply be the stdio server for an already-running host. Two viable shapes follow: embed a Streamable HTTP endpoint in the client, or let the host launch a small bridge (Python/TypeScript SDK over stdio) that connects to the client over WebSocket or TCP. Between bridge and client the MCP-side framing rules do not apply; any simple JSON protocol works.
- With no C++/Lua SDK, hand-writing MCP (JSON-RPC + Streamable HTTP + authorization) in C++ is possible but is a maintenance liability against a spec that changed transport and session models across revisions (2026-07-28 dropped the `initialize` session in favor of stateless requests). The bridge approach keeps protocol logic in a supported SDK and reduces client work to JSON over a socket, which OTCv8 already demonstrates with its "WebSocket lua API".
- Because requests are stateless and servers cannot initiate requests, each snapshot must be self-contained; game events should be surfaced through notifications/subscriptions rather than expecting the server to call back into the model mid-request.
- The Tibia MCP bot repo is the reference shape (`mcp_server.py` → game state → transport), with its proxy and DLL layers replaced by a client-side Lua module.

### Gaps
- The 2026-07-28 pages on subscriptions/notifications, authorization, and Tasks were not read in detail; exact event-push semantics for the new revision are unverified.
- Community (non-official) C++ or Lua MCP SDKs were not searched.
- Which MCP hosts accept remote (Streamable HTTP) servers or custom transports was not verified.
