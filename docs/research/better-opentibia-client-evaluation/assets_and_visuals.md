# Better assets and visual upgrades for Tibia / OpenTibia clients (state as of December 2026)

Researcher notes. Method: primary sources fetched directly (GitHub API/READMEs, tibia.com legal pages, OTLand threads, DeepWiki format docs) plus direct inspection of the local fork at `C:\Users\diego\projects\otclient` (origin `diegoami/otclient`). No web-search tool was available; discovery went through DuckDuckGo HTML results and GitHub's search API, so coverage of Reddit/Discord is absent (see Gaps).

Evidence tags used on every bullet:
- **[P]** primary/verifiable (official page, repo API, source code, tool README).
- **[C]** community claim (forum post, self-reported, not independently verified).

Local-baseline facts about the reader's own fork (verified by reading the repo):
- **[P]** The fork auto-installs assets from `repository = "dudantas/tibia-client"` with `strictManifestSha256 = true`, `allowRawFallbackHashMismatch = false`, `installArchiveExtras = true`, `archiveExtraPrefixes = { "bin" }` — [local: init.lua:11-23](C:/Users/diego/projects/otclient/init.lua). Default local server entry uses `protocol = 1525` — [local: init.lua:76-81](C:/Users/diego/projects/otclient/init.lua).
- **[P]** Asset loading already supports the modern Tibia pipeline: it parses `catalog-content.json` and `appearances.dat` (Protocol Buffers; `object()`, `outfit()`, `effect()`, `missile()`) — [local: src/client/thingtypemanager.cpp:48-243](C:/Users/diego/projects/otclient/src/client/thingtypemanager.cpp); `src/client/thingtype.cpp:54-272` (`unserializeAppearance`, `applyAppearanceFlags`).
- **[P]** Sprite size is a runtime config value (`m_spriteSize`) and thing sizes are derived from sheet sprite size / configured sprite size — [local: src/client/gameconfig.cpp:138](C:/Users/diego/projects/otclient/src/client/gameconfig.cpp); `thingtype.cpp:90`.
- **[P]** Legacy extended format is implemented via feature flags: `GameSpritesU32` (32-bit sprite IDs), `GameSpritesAlphaChannel` (alpha SPRs), `GameEnhancedAnimations`, `GameIdleAnimations` (frame groups), `GameWingsAurasEffectsShader`, `GameNegativeOffset`-style negative offsets, plus a `.cwm` loader (`loadCwmSpr`, `m_cwmSpritesMetadata`) — [local: src/client/spritemanager.cpp:71-131, 167, 280](C:/Users/diego/projects/otclient/src/client/spritemanager.cpp); `thingtype.cpp:632, 664, 681, 1251`; `creature.cpp:393-453, 950`.
- **[P]** Shader infrastructure is already built in: `g_shaders` (`ShaderManager`), per-thing `setShader`/`setMountShader`/`setNameShader`, `UIMap:setShader`, framebuffer-backed shaders — [local: src/client/creature.cpp:315-493](C:/Users/diego/projects/otclient/src/client/creature.cpp); `item.cpp:66-85, 278-281`; `mapview.cpp:67-102, 980`; `luafunctions.cpp:535, 687-692, 916, 943, 1202-1205`.
- **[P]** The fork's upstream is the `mehah/otclient` → `opentibiabr/otclient` line ("OTClient - Redemption"): `https://api.github.com/repos/mehah/otclient` resolves to `opentibiabr/otclient`, whose README lists the same `docs/client-assets-auto-install.md` the fork contains — [GitHub API](https://api.github.com/repos/mehah/otclient); [upstream README](https://raw.githubusercontent.com/opentibiabr/otclient/main/README.md); [local: docs/client-assets-auto-install.md](C:/Users/diego/projects/otclient/docs/client-assets-auto-install.md).

---

## KQ1. What are the Tibia asset formats across protocol versions, and which tools read/convert them?

### Takeaway
Tibia has three asset-format generations: (1) legacy `.dat`+`.spr` (7.x–10.x) with several incompatible variants and an optional "extended" layout (32-bit sprite IDs, alpha, improved animation, frame groups); (2) Tibia 11+ `appearances.dat` (protobuf) + `catalog-content.json`/`catalog.xml` + LZMA-compressed sprite sheets (or PNG sheets); and (3) community containers such as OTCv8's `.cwm` for upscaled sprites. The reader's fork already loads all of (1)-extended, (2) and `.cwm`; tooling is plentiful but fragmented and much of it is low-adoption.

### Cited Findings
**Legacy DAT/SPR binary format**
- **[P]** DAT holds item metadata, attribute flags and sprite references; SPR holds compressed pixel data; each sprite is a 32×32 RGBA image. DAT header = `uint32` signature + four `uint16` counts (item, outfit, effect, missile). Flags are read until terminator `0xFF`. Sprite count per thing = Width × Height × Layers × PatternX × PatternY × PatternZ × Frames — [DeepWiki: ottools/ItemEditor DAT and SPR formats](https://deepwiki.com/ottools/ItemEditor/6.3-dat-and-spr-file-formats).
- **[P]** ItemEditor models three plugin generations: PluginOne (client 7.x–8.x), PluginTwo (9.x; flags up to `0x21`, optional extended `uint32` sprite IDs), PluginThree (10.x+; flags up to `0x26` plus `0xFE`, always `uint32` sprite IDs, adds NoMoveAnimation, DefaultAction, Wrappable, Unwrappable, TopEffect, Usable) — [DeepWiki: ItemEditor](https://deepwiki.com/ottools/ItemEditor/6.3-dat-and-spr-file-formats).
- **[C]** Clients before 9.60 have a 65,535-sprite limit (16-bit IDs) — [xTibia: "[OTC] Aumentando limite de sprites"](https://xtibia.com/forum/topic/234452-otc-aumentando-limite-de-sprites/).
- **[C]** "dat/spr format specification changes between tibia versions and sprites must be 32x32 px" — [OTLand: Converting .dat, .spr to a sprite atlas (thread 259892)](https://otland.net/threads/converting-dat-spr-to-a-sprite-atlas.259892/) (search snippet; thread not opened).

**"Extended" DAT/SPR (OTCv8-style and later)**
- **[P]** ObjectBuilder Studio documents the extended variants explicitly: "standard or 32-bit sprite IDs", "RGB or transparency-enabled SPR payloads", "optional improved-animation records and frame groups", "DAT properties for the 10.10–10.56 object model", "custom OTCv8, PXG, and PokeTibia layouts"; and warns "file signatures alone do not identify every custom client layout" — [GitHub: NesDevr/objectbuilder-studio](https://github.com/NesDevr/objectbuilder-studio).
- **[C]** A Sept 2026 open-source DLL for the real 8.60 client implements the same limits being lifted: "Extended Sprites (> 65,535)" via 32-bit indexing, "Full 32-bit ARGB Alpha Transparency", a loader for "modern 10.x/12.x formats (signature `0x4A10`)", frame groups and complex animations, effects IDs 255→65,535, stats 16→32-bit — [OTLand thread 305562](https://otland.net/threads/release-c-tibia-8-60-extended-client-dll-full-open-source-32-bit-alpha-extended-sprites-modern-dat-in-game-market-limit-removals.305562/); repo https://github.com/rodrigopaixaorj/Tibia-860-Extended-DLL.
- **[P]** The extended feature set in OTClient is toggled by game features; a public asset pack documents the required ones: `GameEnhancedAnimations`, `GameIdleAnimations`, `GameSpritesU32`, optional `GamePlayerMounts`, plus a `Tibia.otfi` flag file for the map editor — [GitHub: Levi999x/15.x-with-8.60 README](https://github.com/Levi999x/15.x-with-8.60).
- **[P]** Fork implements these flags (see baseline facts above) — [local: spritemanager.cpp, thingtype.cpp](C:/Users/diego/projects/otclient/src/client/spritemanager.cpp).

**Tibia 11/12/13+ formats**
- **[P]** Modern clients use `appearances.dat` in Protocol Buffers "to define every object, creature, and effect"; sprite sheets are stored as `sprites-*.bmp.lzma` — [DeepWiki: orafal-dev/tibia-client-editor, Appearances tab](https://deepwiki.com/orafal-dev/tibia-client-editor/3.3-appearances-tab-(edit_appearances)); [MillhioreBT asset editor docs](https://editor.millhiorebt.com/docs).
- **[C]** `appearances.dat` is described as the Tibia 11 client's file with all client-side information needed for interaction decisions — [TibiaWiki: Appearances.dat](https://tibia.fandom.com/wiki/Appearances.dat) (search snippet).
- **[P]** A converter from legacy to modern layout generates `appearancesXXX.dat`, `catalog-content.json` and a `sprites` folder from `tibia.dat`/`tibia.spr` — [GitHub: slavidodo/opentibiaunity-datspr-converter](https://github.com/slavidodo/opentibiaunity-datspr-converter) (search snippet).
- **[P]** A DLL for parsing/exporting appearances from protobuf and reading single sprites/sheets from lzma files exists (extracted from mehah's OTC) — [GitHub: nekiro/ProtobufLib](https://github.com/nekiro/ProtobufLib); [OTLand: Protobuf Library (DLL), thread 280057](https://otland.net/threads/protobuf-library-dll.280057/).
- **[C]** A Nov 2026 OTC fork author states the original OTCv8 source "lacked native support for modern Tibia asset formats" and lists what he had to add: sprite sheets with LZMA decompression, `catalog-content.json`, protobuf `appearances.dat`, version-specific asset loading — [OTLand: OTCLIENT V9 C++23 show-off, thread 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/).
- **[P]** Fork already does this natively — [local: thingtypemanager.cpp:173-243](C:/Users/diego/projects/otclient/src/client/thingtypemanager.cpp).

**OTCv8 upscaled container (`.cwm`)**
- **[C]** OTCv8 supports upscaled sprites (64×64 and bigger) through a `Tibia.cwm` file placed next to `Tibia.dat` in `data/things/<ver>/`; "do not add there Tibia.spr cause OTClient will load this firstly" — [OTLand: How to use upscaled sprites (64x64 or bigger) in OTCv8, thread 288544](https://otland.net/threads/how-to-use-upscaled-sprites-64x64-or-bigger-in-otcv8.288544/).
- **[P]** Tooling: `npm run unpack-spr` (→ 32×32 BMP), `convert-to-png <from> <to> <size>`, `pack-cwm` (PNG dir → `.cwm`), `unpack-cwm` (→ PNG "same size as stored in cwm file"), `unpack-dat`/`pack-dat` (JSON round-trip) — [GitHub: ErikasKontenis/opentibia-tools](https://github.com/ErikasKontenis/opentibia-tools) (fork of ppnowak/opentibia-tools; 5 stars, 8 commits; sample output dated 2021-11-23 → **stale**).
- **[P]** Fork has a CWM loader — [local: spritemanager.cpp:71-131](C:/Users/diego/projects/otclient/src/client/spritemanager.cpp).

**Editors / converters (activity flagged)**
- **[P]** BaconBinary ObjectEditor (.NET, cross-platform): covers clients 7.30–10.98, frame groups, drag-and-drop, transparency; v0.1.0 released Dec 2025; announced ".basset"/"BaconSuit" format with encryption at "50% the size of .dat/.spr"; roadmap: Tibia 11+ protobuf, WASM, and a Godot-based client ("GClient") — [OTLand thread 303219](https://otland.net/threads/c-net-baconbinary-objecteditor-a-modern-high-performance-asset-editor.303219/); repo https://github.com/Ceetros/baconbinary-objecteditor. **Early (v0.1).**
- **[P]** ObjectBuilder Studio (Electron/TS, Windows x64, MIT, successor to punkice3407/ObjectBuilder): import/export 32×32 PNGs, bulk replace, deterministic DAT writes; "OTB editing is not implemented"; 2 stars, 7 commits → **very new, low adoption** — [GitHub](https://github.com/NesDevr/objectbuilder-studio).
- **[P]** Original Object Builder v0.5.5 is the reference for negative-offset DAT — [upstream README, "Support Negative Offset (.dat)"](https://raw.githubusercontent.com/opentibiabr/otclient/main/README.md).
- **[C]** OTEditor (Object Builder in Qt), Oct 2026 — [OTLand thread 305695](https://otland.net/threads/oteditor-object-builder-in-qt.305695/) (title/date only).
- **[P]** `tilaven/tibia-sprites-exporter`: CLI that extracts and splits all sprites from Tibia 11+ clients; tested against the client of 22.09.2025; prebuilt macOS/Windows/Linux binaries — [OTLand thread 299035](https://otland.net/threads/tibia-sprites-extractor-extract-split-group-sprites.299035/).
- **[C]** SPRx (.spr → PNG viewer/extractor), Jul 2026 — [OTLand thread 304889](https://otland.net/threads/sprx-tool-for-viewing-and-extracting-sprites-from-spr-files-to-png-images.304889/) (title only).
- **[C]** Legacy tools still recommended: SprEx, Tidus Spr Editor v1.5 — listed in [OTLand thread 288544](https://otland.net/threads/how-to-use-upscaled-sprites-64x64-or-bigger-in-otcv8.288544/).
- **[C]** "SpiderClientConverter" was used to downgrade 15.x assets to 8.60 DAT/SPR — [Levi999x/15.x-with-8.60](https://github.com/Levi999x/15.x-with-8.60).
- **[C]** Web tool that exports sprites from DAT/OTB/SPR into a ZIP, runs client-side — [OpenTibiaLibrary item image generator](https://item-images.ots.me/generator/).

### Inferences
- For the fork, format support is not the bottleneck: legacy extended, modern protobuf and `.cwm` all load today. The work is in *producing* better assets and packaging them into one of these containers.
- The extended legacy format is de facto a family of per-project layouts (OTCv8, PXG, PokeTibia); any asset pack must state which feature flags it expects, or loading breaks silently.
- Modern (Tibia 11+) assets are *not* higher resolution than 8.x assets — same 32×32 sprite grid, different container (see KQ7).

### Gaps
- No public written specification of the `.cwm` container was found (only the tool and the tutorial).
- `catalog.xml` (Tibia 11) vs `catalog-content.json` (12+) distinction and exact sheet layout (e.g., sprites per sheet) were not verified from a primary spec.
- OTEditor, SPRx and thread 305884 ("Best software and workflow for creating custom Tibia items/sprites?", Oct 2026) were seen only as titles.

---

## KQ2. What community HD / remastered asset packs exist?

### Takeaway
There is no canonical, openly licensed "HD Tibia" pack. What exists is: (a) a handful of AI-upscale experiments shared on OTLand/MEGA (13.x at 128×128, 7.72 at 96×96), each with acknowledged artifacts; (b) "downgrade" packs that re-container newer official sprites into old DAT/SPR (same 32×32 resolution, newer art); (c) one CC-licensed community sprite pack; and (d) paid/commercial sprite marketplaces. All official-derived packs are CipSoft IP.

### Cited Findings
**AI-upscaled packs**
- **[C]** "Tibia 7.72 HD (96x96) Sprites" (rudger, Nov 11 2026): all 7.72 sprites as 96×96 PNG plus a compiled `Tibia96.spr`; requires a patched 7.72 client (rudger/TFC-772-96x); **known issues: "eyes, face of creatures, NPCs and players don't look right" and "some borders/ground tiles"**; tools: chaiNNer, PixelPerfect, AI — [OTLand thread 306008](https://otland.net/threads/tibia-7-72-hd-96x96-sprites.306008/).
- **[C]** "128x128 AI enhanced sprites" (Codinablack, Feb 24 2024): official 13.34 sprites, 4× upscale, 1.19 GB 7z, base 128×128, sheets 1536×1536; recipe: chaiNNer + NCNN (or PyTorch) + PixelPerfect model; author declined other versions and said repacking into `.spr` is out of scope ("You can't... you must extract... and put it all back together") — [OTLand thread 288077](https://otland.net/threads/128x128-ai-enhanced-sprites.288077/).
- **[C]** Same thread: upscaling whole composed sheets beats per-sprite upscaling (a 4-sprite outfit shows "pixel imperfections" when slices are upscaled independently) — Erikas Kontenis, post #13; Codinablack agrees (#14) — [OTLand 288077](https://otland.net/threads/128x128-ai-enhanced-sprites.288077/).
- **[C]** Diminishing returns: "Upscaling higher than 128x128 probably is the limit... even after upscaling to 64x64 there is no real visible details"; size example "10mb vs 143mb" for the same sprite set at 32 vs 128 — [OTLand 288077, post #17](https://otland.net/threads/128x128-ai-enhanced-sprites.288077/).
- **[C]** A paid service existed: "for scailing 100$/100k sprites"; author says he spent "over 2 months to train/improve my AI model and to implement postprocessing" — [OTLand 288544, post #4](https://otland.net/threads/how-to-use-upscaled-sprites-64x64-or-bigger-in-otcv8.288544/).

**Newer-sprite "downgrade" packs (same resolution, newer art)**
- **[P]** Levi999x/15.x-with-8.60: "downgraded the 15.x assets to 8.60 DAT and SPR using SpiderClientConverter", original 8.60 outfits/items/effects retained, 8.70 outfit animations imported; "only supported for OTCv8"; ships `items.otb`, `items.xml`, `mounts.xml`, `outfits.xml`, `Tibia.otfi`; 11 stars, 15 commits — [GitHub](https://github.com/Levi999x/15.x-with-8.60).
- **[C]** "12.x Assets spr/otb usage for 8.6 (TFS 1.5)": "PROJECT CURRENTLY ON HOLD/NOT WORKING BECAUSE THERE IS NO OFFICIAL UP TO DATE items.otb FILE YET; Current Version: 13.16.13209" — [OTLand thread 283659](https://otland.net/threads/12-x-assets-spr-otb-usage-for-8-6-tfs-1-5.283659/) (search snippet).
- **[C]** "Downgraded 13.x assets to .dat/.spr format": tool that converts client 11+ assets to 10.00 `Tibia.dat`/`Tibia.spr` (export sheet PNG → slice 32×32 → build `.spr`; appearances → `.dat`) — [OTLand thread 273902](https://otland.net/threads/downgraded-13-x-assets-to-dat-spr-format.273902/) (search snippet).
- **[C]** "NvSo" 13x sprites are referenced as a drop-in for 8.6 with Improved Animations/Frame Groups disabled — [OTLand thread 285818](https://otland.net/threads/odb-file-new-outfits-for-8-6.285818/) (search snippet).

**Openly licensed / commercial sources**
- **[P]** peonso/opentibia_sprite_pack: "Free to use sprites from the OpenTibia community... available under the Creative Commons Attribution 4.0 International license", with AUTHORS.md and an OTClient+TFS guide — [GitHub README](https://raw.githubusercontent.com/peonso/opentibia_sprite_pack/master/README.md); [OTLand thread 254815](https://otland.net/threads/opentibia-sprite-pack.254815/).
- **[P]** OpenTibiaBR hosts a small community pack ("Pack Sprites 16x16 Icon Store", "Some Edited Weapons") — [docs.opentibiabr.com](https://docs.opentibiabr.com/opentibiabr/downloads/sprites).
- **[C]** spritegg.com: marketplace to "buy and sell Tibia sprites, OTServer assets" with its own licensing policy — [spritegg.com/licensing](https://spritegg.com/licensing) (search snippet).
- **[P]** LordeTyrael/PokeXGamesSprites exports another OT's (PokeXGames) sprites to PNG; PokeXGames asset encryption was reverse-engineered in sibling repos — [GitHub search result](https://github.com/LordeTyrael/PokeXGamesSprites). These are a third party's proprietary assets; no license file. **Do not treat as reusable.**
- **[C]** Demand signal: "Looking for Original Tibia-Style Sprites / Sprite Packs" (Jobs board, Aug 2026) — [OTLand thread 305281](https://otland.net/threads/looking-for-original-tibia-style-sprites-sprite-packs.305281/) (title only).

### Inferences
- Two distinct "better art" strategies are being conflated in the community: *higher resolution* (AI upscale; unproven quality, no clean pack) vs *newer official art in an old container* (downgrade packs; proven, but it is CipSoft art and still 32×32).
- No pack found ships in the modern (`appearances.dat` + sheets) or `.cwm` container with an explicit license and feature-flag manifest; anyone adopting one inherits legal exposure and must validate per-flag.

### Gaps
- Could not verify contents, licenses or current download links of NvSo/ODB packs or the MEGA-hosted 128×128 pack.
- No evidence found of any *hand-drawn* HD remaster pack for Tibia (only AI upscale and custom single sprites).
- Reddit/Discord-hosted packs were not searched.

---

## KQ3. Legal and licensing constraints around CipSoft assets

### Takeaway
CipSoft asserts "All rights reserved" on its client and grants no redistribution license; the only explicit asset permission found is the Video & Screenshot Policy, which permits asset use only inside videos/screenshots and says "You may not distribute them separately." Using unofficial clients is a Tibia Rules violation (account-level), and community practice is to ship code without assets and have users supply the official client. No CipSoft fan-project policy or documented takedown against sprite repos was found.

### Cited Findings
- **[P]** Tibia Service Agreement: by creating an account "or downloading the client software you accept the terms"; players "must abide by some rules ('Tibia Rules')"; page footer: "Copyright by CipSoft GmbH. All rights reserved." No license grant for assets appears — [tibia.com/support/agreement.php](https://www.tibia.com/support/agreement.php).
- **[P]** Tibia Rules 3.b "Using Unofficial Software to Play — Manipulating the official client program or using additional software to play the game" is a rule violation; 5.c "Violating Law or Regulations — Violating any applicable law, the Tibia Service Agreement or rights of third parties" — [tibia.com Tibia Rules](https://www.tibia.com/support/?subtopic=legaldocuments&page=rules).
- **[P]** CipSoft Video and Screenshot Policy: "You may use any assets from our games, but only to create videos or screenshots that are related to our games. You may not distribute them separately." and "CipSoft reserves the right to modify or revoke this permission at any time." — [TibiaFankit copy](https://raw.githubusercontent.com/galenginger/TibiaFankit/main/CipSoft%20Video%20and%20Screenshot%20Policy.txt).
- **[P]** The fork's configured asset source `dudantas/tibia-client` has **no license, no description**, ~1.4 GB, and a directory layout (`assets/`, `bin/`, `sounds/`, `storeimages/data8`, `3rdpartylicences`, `package.json`, `package.json.version`, `assets.json.sha256`) matching a packaged official client; pushed 2026-07-03, 65 stars, 43 forks — [GitHub API](https://api.github.com/repos/dudantas/tibia-client); [repo page](https://github.com/dudantas/tibia-client).
- **[C]** Community view (2015): "It is illegal to modify and redistribute CipSoft's Client"; "they doesn't care about OTS at all, so you 'maybe' never will get lawsuited"; safe pattern = distribute your program but "require the user to download the client externally" — [OTLand thread 228001](https://otland.net/threads/discussion-about-cipsoft-tibia-client-copyright.228001/).
- **[P]** Typical repo disclaimer: "Tibia and all products related to Tibia are subject to copyright and registered trademarks by CipSoft GmbH" — [whiskeytech29/tibia-resources](https://github.com/whiskeytech29/tibia-resources) (search snippet).
- **[P]** Comparable projects' posture: ClassicUO — "This project does not distribute any copyrighted game assets. In order to run this client you'll need to legally obtain a copy of the Ultima Online Classic Client." — [ClassicUO README](https://raw.githubusercontent.com/ClassicUO/ClassicUO/main/README.md). ObjectBuilder Studio — MIT code, "Proprietary game assets are not included." — [GitHub](https://github.com/NesDevr/objectbuilder-studio).
- **[P]** Rights-holder precedent (OSRS): Jagex asked that the 117 HD plugin's release be cancelled (Sept 2021), then after player outcry allowed it via RuneLite's Plugin Hub on 13 Sept 2021; in 2018 Jagex had demanded RuneLite's closure for alleged copyright infringement, resolved by closing the deobfuscation code — [OSRS Wiki: RuneLite/117 HD](https://oldschool.runescape.wiki/w/117_HD).

### Inferences
- An auto-installer that downloads official-derived files from a third-party GitHub mirror shifts the redistribution act onto the mirror, but the mirror itself (`dudantas/tibia-client`) is an unlicensed copy of CipSoft's client; its availability is the single point of legal and operational fragility for the fork.
- AI-upscaled and "downgraded" packs are derivative works of CipSoft art; the Video & Screenshot Policy does not cover them. Only the CC BY pack (and commissioned art) is clean.
- CipSoft's historical tolerance is community folklore, not policy; the Jagex/117HD episode shows a rights holder can reverse course under community pressure, and that a "faithful, optional, GPU-side" enhancement is the shape that got permitted.

### Gaps
- No CipSoft "fan project policy" document was found; tibia.com lists only Service Agreement, Extended Service Agreement, BattlEye EULA, Rules, Privacy, Token agreement — [Legal Documents index](https://www.tibia.com/support/?subtopic=legaldocuments).
- No documented DMCA/takedown by CipSoft against sprite or asset repos was found (absence of evidence, not evidence of absence).
- Whether `dudantas/tibia-client` has any arrangement with CipSoft is unknown; repo has no README.
- The Extended Tibia Service Agreement page was not read.

---

## KQ4. Which shader / graphics mods exist for otclient and OTCv8, and what do they add?

### Takeaway
The shader system is native and already present in the fork: GLSL fragment shaders applicable to the map, creatures, mounts, items, effects, missiles, text and UI, with optional framebuffer passes, selectable at runtime (Ctrl+Y) and assignable per-outfit by servers (auras/wings/shaders feature). The upstream additionally ships attached effects (APNG/PNG auras, particles), anti-aliasing modes, floor shadowing/fading, a rewritten light system and latency-adaptive camera. No separate "graphics enhancer" mod is needed; the gap is content (shaders/effects), not engine.

### Cited Findings
- **[P]** Fork's shipped shader catalogue: Map — Default, Fog, Rain, Snow, Gray Scale, Bloom, Sepia, Pulse, Old Tv, Party, Radial Blur, Zomg, Heat, Noise; Outfit — Default, Rainbow, Ghost, Jelly, Fragmented, cyclopedia-black, Outline (framebuffer), ForgeDonor/ForgeSuccess/ForgeFailed (framebuffer); Mount — Default, Rainbow; Text — Default, Gold Outline, Black Outline, Glow ("higher GPU cost"); hotkey `Ctrl+Y` — [local: modules/game_shaders/shaders.lua:1-111](C:/Users/diego/projects/otclient/modules/game_shaders/shaders.lua); fragment sources in `modules/game_shaders/shaders/fragment/*.frag`.
- **[P]** Map shaders receive uniforms for center/global coords, zoom, walk offset, enabling screen-space effects tied to camera — [local: src/client/mapview.cpp:80-95](C:/Users/diego/projects/otclient/src/client/mapview.cpp).
- **[P]** Graphics options already exposed in the fork: "Antialiasing Mode", "Enable lights", "Ambient light %", floor fading, floor view mode, "Draw effect after drawing the entire floor" — [local: modules/client_options/styles/graphics/graphics.otui:6-13 and effects.otui:14-78](C:/Users/diego/projects/otclient/modules/client_options/styles/graphics/effects.otui).
- **[P]** Upstream (opentibiabr/otclient, active: pushed 2026-12-11, 553 stars, MIT) lists: Attached Effects System "aura, wings…" supporting APNG and PNG external textures with per-lookType offset config; particles; "Shader with Framebuffer" for creature/items/UICreature; "Anti-Aliasing Mode Options" ("Smooth Retro will consume a little more GPU"); Floor Shadowing; Highlight Mouse Target; Floor View Mode (Normal, Fade, Locked, Always, Always with transparency); Floating Effects; "Latency-adaptive camera"; HUD scale; async texture loading; multi-threading; DirectX support; "Support HTML/CSS Syntax"; 3D positional sound — [upstream README](https://raw.githubusercontent.com/opentibiabr/otclient/main/README.md); [GitHub API activity](https://api.github.com/repos/mehah/otclient).
- **[P]** Protocol supports server-driven visuals: `GameWingsAurasEffectsShader` gates parsing of per-creature shader/aura/wings lists and outfit-window shader lists — [local: protocolgameparse.cpp:1736, 3252, 4021; protocolgamesend.cpp:893; game.cpp:421-448](C:/Users/diego/projects/otclient/src/client/protocolgameparse.cpp).
- **[P]** OTCv8 feature set (README): "Rewritten and optimized light rendering", "Better DirectX9 and DirectX11 support", "Adaptive rendering", "Crosshair, floor fading, extra health/mana bars", "Refreshed interface", "Full tibia 11.00 support"; claims "1 mln unique installations" in 2023 — [GitHub: OTCv8/otclientv8](https://github.com/OTCv8/otclientv8). **Stale:** dev repo last push 2024-07-20 — [GitHub API: OTCv8/otcv8-dev](https://api.github.com/repos/OTCv8/otcv8-dev); wiki untouched since Apr 2021 — [OTCv8 wiki](https://github.com/OTCv8/otclientv8/wiki).
- **[C]** Community asks for server-awardable shaders ("add shaders server side so people can earn them") — [OTLand thread 287234](https://otland.net/threads/server-side-shaders.287234/) (search snippet).
- **[C]** "Auras" = extra outfit in `.dat/.spr` rendered before/after the player outfit; "wings" = like a third addon wearable with any outfit; reference thread has 96 replies — [OTLand thread 291809](https://otland.net/threads/otclient-where-to-find-a-shaders-auras-wings.291809/) linking [thread 284325](https://otland.net/threads/otcv8-auras-and-wings.284325/).
- **[C]** Shader-tagged help threads are recurring (rain alignment, GM outline, switching shader on position change) — [OTLand shaders tag](https://otland.net/tags/shaders/).
- **[C]** Dynamic lighting: LightView "calculates and renders real-time lighting effects on the game map"; shader system "allows GPU-accelerated visual effects to be applied to any drawable element" — [DeepWiki: opentibiabr/otclient LightView and Shader System](https://deepwiki.com/opentibiabr/otclient/6.3-lightview-and-shader-system).

### Inferences
- 117HD-style enhancements that are purely GPU-side (bloom, fog, color grading, outline, screen-space lighting, anti-aliased scaling) are already reachable through the existing shader hooks without touching asset formats.
- Effects that need *new geometry or textures per object* (true normal-mapped tiles, HD sprites) are not provided by the shader system; they need new asset pipelines (see KQ7).

### Gaps
- No benchmark of GPU cost per shader in the fork was found.
- OTCv8's own shader list was not enumerated from a primary source (its wiki "Features" page lists only one unrelated item).

---

## KQ5. What UI / theming systems exist for otclient?

### Takeaway
Theming is fully data-driven: `.otui` style files (CSS-like OTML) under `data/styles` and per-module `styles/` folders, fonts/images under `data/`, plus OTCv8's "layouts" overlay mechanism and community Tibia-13/retro theme packs. The fork already contains a Tibia-13-like interface (cyclopedia, bottom menu, main panel, reward wall) and a `client_styles` module; a re-skin is mostly art + `.otui` work.

### Cited Findings
- **[P]** Fork ships 40+ global style files (`data/styles/10-*.otui` … `41-treeview.otui`, `0-vars.otui`) and per-module style sets (e.g., `client_options/styles/{graphics,interface,controls,misc,sound}`), a `client_styles` module, and a `dev_otui` gallery/picker — [local: data/styles](C:/Users/diego/projects/otclient/data/styles); [modules listing](C:/Users/diego/projects/otclient/modules).
- **[P]** Upstream describes the UI model: "LUA scripting for all game interface functionality", "CSS-like syntax for UI design", "styleable UI", "Support HTML/CSS Syntax", HUD scale, keybinds — [upstream README](https://raw.githubusercontent.com/opentibiabr/otclient/main/README.md).
- **[P]** Upstream community feature: "Layout based on Tibia 13 — by @marcosvf132" (store, minimap world time, outfit window compatible with attached effects/shaders, calendar, `client_bottommenu`) — [upstream README](https://raw.githubusercontent.com/opentibiabr/otclient/main/README.md).
- **[P]** OTCv8 "layouts": a folder under `layouts/<name>/` whose files override `/data` counterparts at load time; ships `retro` and `mobile`; `DEFAULT_LAYOUT = "retro"` in `init.lua` — [OTCv8 layouts README](https://github.com/OTCv8/otclientv8/tree/master/layouts); [OTCv8 README](https://github.com/OTCv8/otclientv8).
- **[C]** "Tibia Theme 1.2 by Zews" is bundled as a community feature upstream — [OTLand thread 230988](https://otland.net/threads/otc-tibia-theme-v1-2.230988/) (link from upstream README).
- **[C]** UmbralZ/otcv8-classicui — classic-UI variant of OTCv8 — [GitHub](https://github.com/UmbralZ/otcv8-classicui) (search snippet).
- **[C]** Classic UIs are sold privately ("Classic UI made for OTC (Available for V8 and Mehah)") — [YouTube 0DbqSr4jj0s](https://www.youtube.com/watch?v=0DbqSr4jj0s) (search snippet).
- **[C]** Tutorial site covering `otclient_dx` vs `otclient_gl` and OTCv8 setup — [victorneox docs-otcv8](https://victorneox.github.io/docs-otcv8/) (search snippet).
- **[C]** Alternatives outside OTUI: TFC (The-Forgotten-Client lineage) "made it look like Tibia 15.x, with the modern layout"; Jedi's Qt client; "Project Zero" (Qt/QML) — [OTLand thread 306068, post #8](https://otland.net/threads/otclient-v9-c-23-show-off.306068/).

### Inferences
- A "Tibia 11/13-like" look is the path of least resistance: upstream already has a Tibia-13 layout and the fork carries those modules; what varies is art (icons, backgrounds, frames) which is again CipSoft-derived unless redrawn.
- OTCv8's layout-overlay idea (override `data/` files by named layout) is a cheap mechanism for shipping multiple themes in the fork.

### Gaps
- No dedicated modern "UI theme pack" repository with an open license was found (themes are forum/Discord/paid distribution).
- Fonts licensing in `data/` was not inspected.

---

## KQ6. What do analogous retro-MMO communities do to modernize visuals, and what transfers to a Tibia client?

### Takeaway
The proven pattern in OSRS is 117HD: keep the original assets and add a GPU renderer with a suite of enhancements, shipped as an optional plugin and eventually sanctioned by the rights holder. UO's ClassicUO is a clean-room reimplementation that ships no assets. Within Tibia itself the same split is emerging (GPU shaders + attached effects in OTC forks vs. AI-upscaled sprite experiments), and AI upscale quality is the weak link.

### Cited Findings
- **[P]** 117 HD: "GPU renderer with a suite of graphical enhancements", installed via RuneLite Plugin Hub; new repo `117HD/RLHD` (90 stars, 2,498 commits) — [GitHub: 117HD/RLHD](https://github.com/117HD/RLHD).
- **[P]** Aim: "alter the graphics and textures of Old School RuneScape by making them high-definition (HD), while remaining faithful to the vanilla textures"; built over two years, ~2,000 hours; released 13 Sept 2021 after Jagex reversed its shutdown request — [OSRS Wiki: RuneLite §117 HD plugin](https://oldschool.runescape.wiki/w/117_HD); release date also in [RuneLite plugin stats](https://runelite.phyce.dev/plugin/117hd).
- **[P]** ClassicUO: open-source UO client on FNA-XNA/C#; runs on Windows (DX11/OpenGL/Vulkan), Linux, macOS (Metal), and in the browser; active (pushed 2026-12-05, 753 stars); BSD (README says "BSD 4", GitHub API reports BSD-2-Clause) — [README](https://raw.githubusercontent.com/ClassicUO/ClassicUO/main/README.md); [GitHub API](https://api.github.com/repos/ClassicUO/ClassicUO).
- **[C]** AI upscaling know-how in the Tibia community: "xbrz is the best algorithm for up-scaling"; best AI model "you will need to make yourself by blending models"; workflow "split, pad, upscale, crop, and merge... using chaiNNer" — [OTLand 288544, posts #12, #14](https://otland.net/threads/how-to-use-upscaled-sprites-64x64-or-bigger-in-otcv8.288544/). Complaints: results look "smudgey, like that standard Photoshop filter" — [OTLand 288077, post #5](https://otland.net/threads/128x128-ai-enhanced-sprites.288077/).
- **[C]** Negative result from 2018: months of training produced results "close to anti-aliasing" and "hallucinatory" weapons; thesis: "you can't get something from nothing" without a large paired dataset — Gesior.pl, [OTLand 288077, post #19](https://otland.net/threads/128x128-ai-enhanced-sprites.288077/) referencing [thread 256509](https://otland.net/threads/discussion-128x128-pixels-tibia-sprites-with-ai-neural-network.256509/).
- **[C]** Palette breakage: after `.spr → .bmp → .png 64x64 → .cwm`, "the outfit border colors are a bit off" on 8.60 with OTCv8; cause attributed to "the upscaling model ... the coloring layer" — [OTLand 288544, posts #19-20](https://otland.net/threads/how-to-use-upscaled-sprites-64x64-or-bigger-in-otcv8.288544/).
- **[C]** New Tibia client efforts (all pre-release or closed as of Nov 2026): OTClient V9 (C++23, OTCv8 base, modern asset loading, protocols 8.60–15.25, "beta", open-source "once... more stable", graphics work not started) — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/); Godot-based "GClient" — [OTLand 303219](https://otland.net/threads/c-net-baconbinary-objecteditor-a-modern-high-performance-asset-editor.303219/); shader-powered map editor "Mios" — [OTLand 304943](https://otland.net/threads/mios-map-editor-a-modern-collaborative-shader-powered-successor-to-rme.304943/) (title only).
- **[P]** Project health snapshot: edubart/otclient last push 2024-09-14 (709 stars, not archived) — [GitHub API](https://api.github.com/repos/edubart/otclient); OTCv8/otclientv8 164 commits/308 stars — [repo](https://github.com/OTCv8/otclientv8); opentibiabr/otclient pushed 2026-12-11 — [GitHub API](https://api.github.com/repos/mehah/otclient). **[C]** "OTClient V8 has been largely abandoned" — [OTLand 306068](https://otland.net/threads/otclient-v9-c-23-show-off.306068/).

### Inferences
- Transferable to the fork with low risk: GPU-side post-processing and lighting (map shader hook exists), smooth scaling/anti-alias modes, optional "HD look" presets, attached APNG effects/particles, latency-adaptive camera — none require new asset formats.
- Transferable but costly: AI upscale of the full sprite set needs a whole-object (composed-sheet) pipeline, palette-aware handling of outfit color layers, manual fixes for faces/borders, and still yields a 10× asset size — and the output stays CipSoft-derived.
- Non-transferable as "free": HD *art* only becomes clean if it is commissioned/CC-licensed (e.g., extending the peonso pack).

### Gaps
- 117HD's exact enhancement list (shadows, lights, water, etc.) was not captured from its settings guide.
- "OpenMeridian", "Terraavia", OpenMW, ModernUO were not researched (out of budget); no claims made.
- No data on how many players use upscaled packs or on retention/visual QA.

---

## KQ7. Technical limits of the 32×32 sprite approach vs newer asset pipelines

### Takeaway
Both the legacy and the modern official formats store the same 32×32 sprite grid; "newer pipeline" means better container/animation metadata, not higher resolution. Limits are: per-slice composition (seams when upscaling), 16-bit ID ceilings unless extended flags are on, 1-bit transparency unless alpha SPRs are enabled, per-version DAT flag drift, outfit color-replacement interacting with upscalers, and a ~4–16× size/VRAM cost for larger sprites with diminishing visual returns.

### Cited Findings
- **[P]** Sprites are 32×32 in SPR; multi-tile things are W×H slices composed at draw time — [DeepWiki: ItemEditor formats](https://deepwiki.com/ottools/ItemEditor/6.3-dat-and-spr-file-formats); fork composes frames from slices in `ThingType` — [local: thingtype.cpp:874-965, 1266-1275](C:/Users/diego/projects/otclient/src/client/thingtype.cpp).
- **[P]** Modern sheet sprites are still sized relative to the configured sprite size (`sheet->getSpriteSize() / g_gameConfig.getSpriteSize()`) — [local: thingtype.cpp:90](C:/Users/diego/projects/otclient/src/client/thingtype.cpp).
- **[P]** Sprite size is a config key (`m_spriteSize = node->value<int>()`) and propagates to the draw pool — [local: gameconfig.cpp:138; drawpoolmanager.cpp:42; graphicalapplication.h:57](C:/Users/diego/projects/otclient/src/client/gameconfig.cpp).
- **[P]** 16-bit → 32-bit sprite ID gating in the loader (`GameSpritesU32 ? getU32() : getU16()`) and alpha toggle (`GameSpritesAlphaChannel`) — [local: spritemanager.cpp:92, 167, 280; thingtype.cpp:681, 1251](C:/Users/diego/projects/otclient/src/client/spritemanager.cpp).
- **[C]** Upscaled sprites need a parallel container (`.cwm`) beside `.spr`, doubling the asset set (editors/RME still read 32×32 `.spr`) — [OTLand 288544](https://otland.net/threads/how-to-use-upscaled-sprites-64x64-or-bigger-in-otcv8.288544/).
- **[C]** The bundled upscale tool is nearest-neighbor only ("1x1 pixel becomes 2x2"), so 64×64 looks identical to 32×32 unless an external AI step is added — [OTLand 288544, post #7](https://otland.net/threads/how-to-use-upscaled-sprites-64x64-or-bigger-in-otcv8.288544/).
- **[C]** Per-slice upscaling produces misaligned seams; whole-sheet upscaling works better — [OTLand 288077, posts #13-14](https://otland.net/threads/128x128-ai-enhanced-sprites.288077/).
- **[C]** Full 13.34 set at 128×128 = 1.19 GB (7z); mobile comparison "10mb vs 143mb" — [OTLand 288077](https://otland.net/threads/128x128-ai-enhanced-sprites.288077/).
- **[C]** Known AI artifacts: faces/eyes of creatures/NPCs/players, some ground borders — [OTLand 306008](https://otland.net/threads/tibia-7-72-hd-96x96-sprites.306008/); outfit color layers — [OTLand 288544](https://otland.net/threads/how-to-use-upscaled-sprites-64x64-or-bigger-in-otcv8.288544/).
- **[P]** Outfit colors are applied at draw time by a color-replacement shader, which is bypassed when shaders/framebuffers are active — [local: creature.cpp:393-432](C:/Users/diego/projects/otclient/src/client/creature.cpp).
- **[P]** Format drift across versions and unrecognized custom layouts are a real parsing hazard — [ObjectBuilder Studio README](https://github.com/NesDevr/objectbuilder-studio); engine limits being patched in the real client (effects 255, stats 16-bit, outfit window size) — [OTLand 305562](https://otland.net/threads/release-c-tibia-8-60-extended-client-dll-full-open-source-32-bit-alpha-extended-sprites-modern-dat-in-game-market-limit-removals.305562/).
- **[P]** Performance features relevant to heavier assets: async texture loading ("spr file is not cached, consequently, less RAM"), texture atlas system planned, "Smooth Retro" AA "will consume a little more GPU", creature info via UIWidget costs ~20% vs draw pool — [upstream README](https://raw.githubusercontent.com/opentibiabr/otclient/main/README.md).

### Inferences
- Ceiling of the 32×32 approach with zero new art: shader-based lighting/bloom/fog/AA + attached effects. This is the 117HD-equivalent for Tibia and is realistic for the fork.
- Next tier (64×64/96×96 sprites) is technically supported today via `.cwm`/configurable sprite size, but requires a careful AI pipeline plus manual cleanup, roughly 4–16× asset size, and delivers "little noticeable difference" on small screens per community reports.
- The modern protobuf pipeline's advantages (frame groups, improved animation, LZMA sheets) are about animation and loading, and are already available to the fork for protocol ≥ 11 content.

### Gaps
- No measurements of VRAM/RAM or frame time for 64×64/96×96 sprite sets in OTClient.
- No verified upper bound on sprite size in the fork (code derives sizes dynamically; 128×128 demonstrated in OTCv8 per thread 288544 screenshots).
- Interaction between upscaled sprites and `GameSpritesAlphaChannel`/negative offsets was not tested.
