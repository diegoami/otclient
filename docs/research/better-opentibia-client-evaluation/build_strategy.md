# Build strategy for a better-looking OpenTibia client (otclient fork): options, costs, precedents

Research date: 2026-12-16. Every bullet under "Cited Findings" is sourced; everything under "Inferences" is my own reasoning or estimate and is not sourced.

Source key:
- **[fork]** = local checkout of the user's fork [diegoami/otclient][fork] at HEAD `c689da8` (2026-12-11, "fix(entergame): guard version preload when client assets are not installed (#1870)"), 5,178 commits. `path:line` references point into that checkout. Its README states it is "Based on edubart/otclient • Rev: 2.760" and it is the OTClient Redemption line ([fork] `README.md:3,41`).
- GitHub metadata (stars, `pushed_at`, `archived`, license) was read from the GitHub REST/search API on 2026-12-16.

[fork]: https://github.com/diegoami/otclient
[redemption]: https://github.com/opentibiabr/otclient
[edubart]: https://api.github.com/repos/edubart/otclient
[otcv8-search]: https://api.github.com/search/repositories?q=OTCv8+in:name&per_page=3
[otcv8-dev]: https://github.com/OTCv8/otcv8-dev
[otclientv8]: https://github.com/OTCv8/otclientv8
[otcv8-archive]: https://github.com/opentibiabr/otcv8
[otarchive]: https://github.com/OTArchive/otclient
[tfs-readme]: https://raw.githubusercontent.com/otland/forgottenserver/master/README.md
[canary-readme]: https://raw.githubusercontent.com/opentibiabr/canary/main/README.md
[runelite]: https://api.github.com/repos/runelite/runelite
[rlhd-api]: https://api.github.com/search/repositories?q=117HD+in:name&per_page=1
[rlhd-readme]: https://raw.githubusercontent.com/117HD/RLHD/master/README.md
[classicuo-api]: https://api.github.com/search/repositories?q=ClassicUO+in:name&per_page=1
[classicuo-readme]: https://raw.githubusercontent.com/ClassicUO/ClassicUO/main/README.md
[modernuo]: https://github.com/modernuo/ModernUO
[kaetram-api]: https://api.github.com/repos/Kaetram/Kaetram-Open
[kaetram-org]: https://github.com/Kaetram
[openmw]: https://github.com/OpenMW/openmw
[mdn-webgpu]: https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API

## Key question 1: How is otclient architected (framework vs game modules, renderer, UI, Lua binding), and how hard is it to swap or extend the renderer or UI?

### Takeaway
otclient is a generic C++ engine (`src/framework`) plus a Tibia-specific C++ layer (`src/client`), with about 110k lines of Lua implementing all game UI. The renderer is a thin GL-2.0/GLES-2.0-style layer (`Painter` + `DrawPool`) that is called only from C++ and is not exposed to Lua, so a renderer swap is bounded by a few hundred C++ call sites; the visual result is constrained mainly by the asset model (32x32 sprites, integer tile size, per-tile CPU lighting) rather than by the draw code.

### Cited Findings

Layering and size
- `src/framework` holds core, graphics, html, input, luaengine, net, otml, platform, proxy, sound, stdext, ui, util, discord; `src/client` holds the Tibia game layer (105 entries: game, map, mapview, protocolgame*, thingtype*, spritemanager, lightview, uimap, uicreature, ...) — [fork] directory listings.
- README: "LUA scripting for all game interface functionality", "CSS-like syntax for UI design", "Written in C++20 and heavily scripted in LUA", "OTClient is a framework + Tibia APIs" — [fork] `README.md:30-36,47`.
- Measured in the checkout: 397 `.cpp/.h` files with 90,416 lines; Lua under `modules/` + `data/`: 248 files, 109,771 lines; 174 `.otui` style files; 79 module directories — [fork] (PowerShell `Measure-Object -Line`).
- Largest files: `protocolgameparse.cpp` 6,540 lines, `game.cpp` 1,882, `protocolgamesend.cpp` 1,636, `map.cpp` 1,355, `client/luafunctions.cpp` 1,227, `mapview.cpp` 875; renderer files are small: `drawpool.cpp` 438, `painter.cpp` 253; `uiwidget.cpp` 2,189 — [fork].
- Threading per README: main thread = sound, particles, texture loading, window events, drawing; thread 2 = connection, dispatcher, "collect information on what will be drawn on the Map"; thread 3 = collect UI draw information — [fork] `README.md:66-85`.

Renderer
- `Painter` is documented as "using OpenGL 2.0 programmable rendering pipeline, compatible with OpenGL ES 2.0" and builds four GLSL programs (textured, solid color, replace-color, line) — [fork] `src/framework/graphics/painter.cpp:44-65`.
- `Painter::drawCoords` binds a program, sets uniforms, passes CPU pointers (`coordsBuffer.getVertexArray()` and the texture-coordinate array) to `setAttributeArray`, and issues one `glDrawArrays` per buffer — [fork] `painter.cpp:77-115`. No `glGenBuffers`/`glBindBuffer`/`glBufferData`/`glVertexAttribPointer` calls were found in `painter.cpp`, `coordsbuffer.cpp`, `drawpool.cpp` or `paintershaderprogram.cpp` — [fork] (ripgrep).
- Context creation: Windows requests EGL client version 3 and vcpkg pulls `angle` on Windows; Android tries EGL 3/2/1; X11 uses EGL 2/1; `OPENGL_ES=3|2` compile definitions exist — [fork] `src/framework/platform/win32window.cpp:359`, `vcpkg.json:51-61`, `androidwindow.cpp:129-133`, `x11window.cpp:668-670`, `src/CMakeLists.txt:91-93`.
- README advertises "Support DirectX", but a grep for `direct3d|d3d11|dxgi` under `src/` returns 0 files — [fork] `README.md:249` + ripgrep.
- Batching: `DrawPool` has five pool types (MAP, CREATURE_INFORMATION, LIGHT, FOREGROUND_MAP, FOREGROUND) and ordered draw layers (FIRST = ground, SECOND = border, THIRD = bottom & top, ...); a `DrawHashController` hashes consecutive draw objects to skip unchanged repaints; each pool has a refresh rate (constants FPS1/10/20/60, `setFPS`), an optional `FrameBuffer`, a scale factor, a `TextureAtlas` and a `SpinLock` — [fork] `src/framework/graphics/declarations.h:58-72`, `drawpool.h:32-83,105-122,209,351-362`.

Renderer coupling (the swap surface)
- `g_painter->` appears at 58 call sites in 11 files (17 of them under `src/client`); `g_drawPool.` appears at 296 call sites in `src/`; there are 0 uses of `g_painter`/`g_drawPool` in `modules/**/*.lua`; only 2 direct `gl*` calls exist under `src/client` — [fork] (ripgrep counts).
- Lua cannot reach the painter or the draw pools: no binding exists for `g_painter`/`g_drawPool`. What is bound: `g_graphics` (getViewportSize/getVendor/getRenderer/getVersion), `g_textures` (preload, clearCache), `g_shaders`, `g_particles`, `g_fonts`, etc. — [fork] `src/framework/luafunctions.cpp:467-531`.

Lighting, textures, zoom, HiDPI
- Lighting is computed on the CPU per tile: `LightView::updatePixels` loops over every map tile and light source, writes RGBA into a CPU buffer, uploads it via `m_texture->updatePixels`, and composites it with `CompositionMode::MULTIPLY`; the light texture is `setSmooth(true)`; falloff is `intensity = (-distanceNorm + light.intensity) * 0.2f` — [fork] `src/client/lightview.cpp:30-39,94-122,140-190`.
- Textures support optional mipmaps (software `image->nextMipmap()` loop and `buildHardwareMipmaps`) and `GL_LINEAR`/`GL_NEAREST` filtering with mipmap variants — [fork] `src/framework/graphics/texture.cpp:55-114,224-228`.
- Legacy sprites are split into 32x32 blocks ("protobuf does not use width and height, because sprite image is the exact sprite size, not split by 32x32") — [fork] `src/client/thingtype.cpp:1024`.
- Tile size is an integer (`uint16_t m_tileSize`) and the map is rendered into a pool framebuffer (`calcFramebufferSource`) before being blitted; three anti-aliasing modes exist: ANTIALIASING_DISABLED, ANTIALIASING_ENABLED, ANTIALIASING_SMOOTH_RETRO — [fork] `src/client/mapview.h:122,222,242`, `src/client/const.h:1073-1075`.
- HiDPI: `g_window.getDisplayDensity()` feeds scale and HUD scale; `DrawPool::setScaleFactor` scales pools — [fork] `src/framework/core/graphicalapplication.cpp:343,363,407`, `drawpool.h:101-107`.
- README perf caveats: creature information drawn via UIWidget costs "about ~20%" more than the direct Draw Pool path (tested with 60 monsters attacking each other); "Smooth Retro will consume a little more GPU" — [fork] `README.md:167-186`.

UI system and Lua binding
- `src/framework/ui` has 32 files: `UIWidget` (2,189 lines), box/anchor/grid/horizontal/vertical/flexbox layouts, `UITextEdit`, `UITranslator`, `UIWidgetHTML`, `UIParticles`, `UIQRCode`; styling is via 174 `.otui` files; README advertises "Support HTML/CSS Syntax" — [fork] directory listing, `README.md:209-223`.
- Lua surface: 37 singletons are bound (g_app, g_game, g_map, g_modules, g_ui, g_things, g_sprites, g_shaders, g_http, g_crypt, ...); `bindSingletonFunction` lines total 301 in `src/framework/luafunctions.cpp` and 362 in `src/client/luafunctions.cpp`; g_game has 198 bound-function lines, g_map 58, g_modules 11 — [fork] (ripgrep).
- `MapView` is itself a `LuaObject` (`class MapView final : public LuaObject`) — [fork] `src/client/mapview.h:32-33`.

### Inferences
- **Renderer swap is a C++-only, bounded job (option B).** Because no Lua module touches `g_painter`/`g_drawPool`, a new backend (persistent VBOs/instancing, GLES3-class features, a real post-process chain) can hide behind the existing `Painter`/`DrawPool` API without touching the ~110k lines of Lua, provided the semantics of `g_shaders`, `g_textures`, widget drawing and `UIMap` are preserved. The 58 painter + 296 draw-pool call sites are the realistic blast radius.
- **The "look" is limited by data, not only by the renderer.** Sprites are 32x32-class assets, tile size is integer, and lighting is a low-resolution CPU texture multiplied over the scene. Large visual gains need higher-resolution or vector/HUD art (the attached-effects/APNG path already allows this) and GPU light/shadow passes, not just a faster batcher.
- **Draw submission is the likely scaling limit.** Client-side vertex arrays with one `glDrawArrays` per coordinate buffer (no VBO APIs found in the draw path) points to per-draw CPU overhead as the main cost with many objects; this is exactly the kind of change that is invisible to Lua.
- **A headless core (option D) is plausible but not free.** Protocol and game state are C++ (`src/framework/net`, `src/client/protocol*`), but game objects are `LuaObject`s and notify the UI through Lua, so a headless core must still host the Lua engine and the `g_game`/`g_map` API surface (257+ bound functions) for existing modules to run.

### Gaps
- No profiling was done; the only public perf number found is the README's "~20%" UIWidget note. Draw-call counts, frame times and texture memory per protocol version are unverified.
- Whether the fork already has a non-graphical/headless mode was not verified.
- The edubart wiki and OTCv8 documentation site could not be fetched; architecture claims rest on the fork's source and README.

## Key question 2: Which rendering/UI improvements are documented as achievable in otclient or its forks?

### Takeaway
The Redemption line the fork is based on already ships the OTCv8 feature set (lighting with fading, floor fading, outfit/item/text shaders) plus a large shader pack, attached effects (APNG/PNG auras, particles), three anti-aliasing modes, HUD scaling and HTML/CSS-styled UI. Not evidenced: a general multi-pass post-processing pipeline, fractional zoom, or a finished texture-atlas system.

### Cited Findings
- README feature list: "graphics effects with shaders", "animated textures", "styleable UI", "transparency", "an OpenGL 2.0 ES engine that allows porting to mobile platforms" — [fork] `README.md:47`.
- Shipped shader sources in `modules/game_shaders/shaders`: 25 files (23 `.frag`, 2 `.vert`) including bloom, fog, outline, party, rain, snow, heat, sepia, pulse, oldtv, radialblur, noise, grayscale, cyclopedia, forge_success/failed/donor, text_glow, text_black_outline — [fork] (glob).
- Lua shader API: `g_shaders.createShader`, `createFragmentShader`, `createFragmentShaderFromCode`, `setupMapShader`, `setupTextShader`, `setupItemShader` — [fork] `src/framework/luafunctions.cpp:526-531`. README lists "Shader System Fix (CTRL + Y)" and creature/mount/map shader demos — `README.md:437-453`.
- "Shader with Framebuffer" for Creature, Items and UICreature is a sponsored feature; framebuffers are implemented with `glGenFramebuffers` — [fork] `README.md:470-485`, `src/framework/graphics/framebuffer.cpp:36`.
- OTCv8 features merged into this line: "Lighting System, Floor Fading, Path Finding, Module Shop, Module Outfit, Placeholder, UIGraph, Keybinds, Cam system" — [fork] `README.md:491-500`.
- Attached Effects: auras/wings as `.APNG`/PNG on creatures and tiles with per-looktype offsets, tile widgets — [fork] `README.md:131-159,188-207`; APNG support via libpng `apng` feature and an APNG loader — `vcpkg.json:14-19`, `src/framework/graphics/apngloader.cpp`.
- Anti-aliasing mode options ("Smooth Retro will consume a little more GPU") and `MapView::setAntiAliasingMode` — [fork] `README.md:167-174`, `mapview.h:122`.
- HUD scale, floor shadowing, floor view modes (Normal, Fade, Locked, Always, with transparency), floating effects, latency-adaptive camera — [fork] `README.md:225-250`.
- Fonts: a TTF loader and freetype in the dependency manifest — [fork] `src/framework/graphics/ttfloader.cpp`, `vcpkg.json:39`.
- "Texture Atlas System" is listed only as "(coming with engine improvements and draw-call reduction)"; a `textureatlas.cpp` exists and `DrawPool` holds a `TextureAtlasPtr` — [fork] `README.md:99-103`, `drawpool.h:119-122,359`.
- HTML/CSS syntax support (`uiwidgethtml.cpp`, `uilayoutflexbox.cpp`) and a community "Tibia Theme 1.2" — [fork] `README.md:209-223,456`.
- Perf features documented: asynchronous texture loading (".spr file is not cached, consequently, less RAM is consumed"), garbage collection of lua/texture/drawpool/thingtype, faster UIWidget add/remove/reposition — [fork] `README.md:56-63,88-97,114-120`.

### Inferences
- otclient shaders are per-object/per-map fragment effects applied by the existing painter, not a scene-level render graph. Outfit/item effects, outline, fog and animated overlays are configuration/Lua work available today (option A); screen-space effects such as real bloom chains or deferred lighting would be new engine work (option B).
- Because `m_tileSize` is integer, "smooth zoom" needs a floating-point camera scale in the map draw pool or supersampling; the three AA modes suggest the authors addressed perceived quality with filtering instead of fractional zoom.

### Gaps
- The OTCv8 documentation/wiki could not be fetched, so OTCv8-exclusive renderer features are confirmed only through the fork README list and repo metadata.
- No documentation of a generic post-processing pipeline was found; this is absence of evidence, not proof that no fork has one.

## Key question 3: Protocol compatibility (7.x to 15.x, RSA/XTEA/session key, protobuf) and reusable protocol code

### Takeaway
The fork supports client protocols 7.6 through 15.25 in one binary using per-version feature flags. Login is RSA-wrapped XTEA on older protocols and session-key (web login) on 13+, with protobuf appearance catalogs from 12.81+. Protocol knowledge lives only inside large reference implementations (otclient parser, TFS, Canary); no standalone maintained protocol library was found.

### Cited Findings
- README: "Client 7.6 ~ 12.85 ~ 12.92, 13.00 ~ 15.25 support (protobuf)"; the compatibility matrix lists TFS 7.72 (Nekiro/Nostalrius downgrades), TFS 0.4 (8.6), TFS 1.5 (8.0/8.60), TFS 1.4.2 (10.98), TFS 1.6 (13.10) and Canary 13.21/13.32/13.40, 14.00-14.12, 15.00-15.25 — [fork] `README.md:254-261,586-597`.
- Version handling is by feature flags rather than per-version code paths: `protocolgameparse.cpp` (6,540 lines) has 133 lines with `getFeature(Otc::...)` and 9 lines with `getProtocolVersion()`; `protocolgamesend.cpp` has 1,636 lines — [fork] (ripgrep).
- Login packet: with `GameLoginPacketEncryption` the client writes a 0 byte and a freshly generated 4xU32 XTEA key (RSA-encrypted block); with `GameSessionKey` it sends a session-key string and the character name instead; client >= 1281 also sends a version string and >= 1334 an asset identifier — [fork] `src/client/protocolgamesend.cpp:50-98`.
- XTEA encrypt/decrypt is implemented in `src/framework/net/protocol.cpp:351-403`; RSA uses OpenSSL (`RSA_public_encrypt`, `RSA_private_decrypt`) in `src/framework/util/crypt.cpp:258-295`; checksums via `enableChecksum()` (`protocolgame.cpp:53`) — [fork].
- From client 12.81 (protocol >= 1281) the client loads protobuf appearance catalogs unless `GameLoadSprInsteadProtobuf` is set; protobuf is a vcpkg dependency — [fork] `src/client/game.h:334`, `spritemanager.cpp:218`, `thingtype.cpp:875`, `thingtypemanager.cpp:210-282`, `vcpkg.json:26`.
- Per-version feature lag in the roadmap: 11.50 loot container, 11.80 cyclopedia map, 12.20 search locker/party list, 12.30 prey tracker, 12.90 podium, 14.12 quickloot keybind, 15.00 aim-at-target, 15.12 UI map conditions and 15.14 battle-list keybinds are at 0%; 14.12 cyclopedia magical archive at 5%; 15.25 protocol features at 100% — [fork] `README.md:567-581`.
- Canary (server, C++20 + Lua, GPL-2.0) documents "Multiprotocol runtime profiles" for "current, 11.00, and 8.60 runtime contracts", recommends "Assets Editor" as "single asset source of truth, then export legacy-compatible .dat/.spr packages for 8.60 clients", and runs a separate `opentibiabr/login-server` webservice for client login — [Canary README][canary-readme].
- The Forgotten Server README points users to "OTClient (github.com/mehah/otclient)" as its client — [TFS README][tfs-readme].
- Upstream edubart/otclient describes itself as "An alternative tibia client for otserv written in C++11 and Lua..." — [GitHub API][edubart].

### Inferences
- **The cost of protocol support for a new client is the feature-flag matrix, not the encryption.** RSA/XTEA are commodity primitives, but reproducing 133 feature-flag branches across a 6.5k-line parser (plus market, store, cyclopedia, imbuement and similar packets) is the bulk of the work, and "the versions people run" (7.7x downgrades, 8.6, 10.98, 13.x-15.x) means carrying all of it.
- **13+ protocols assume a web login stack.** Session-key login implies an HTTP login service (Canary ships `login-server`), so a new client must implement or reuse that flow; this is a hidden dependency for option C.
- **Option D fits protocol reuse well:** the parser/sender and thing loaders are plain C++ with no rendering dependency, so they could be wrapped as a library shared by native, web and mobile front-ends.

### Gaps
- No standalone, maintained Tibia protocol library or neutral specification was found or verified. TFS's README does not list supported versions (it defers to its wiki, not fetched).
- Per-version packet details (e.g., 13.x challenge timestamps) were not enumerated; the fork's `protocolgameparse.cpp` is the authoritative client-side reference used here.
- OTLand protocol threads and the TFS wiki were not fetched.

## Key question 4: Licensing (otclient license, dependencies, CipSoft assets, "Tibia" trademark)

### Takeaway
The client code is MIT. The unresolved items are the legal status of redistributing CipSoft's Tibia assets and the use of the "Tibia" name; neither could be verified from a primary source, and every precedent project avoids both by shipping no assets and using its own name.

### Cited Findings
- otclient is MIT ("free to use it for commercial, non-commercial, closed or open projects") — [fork] `LICENSE:1-21`, `README.md:601-603`.
- Dependency manifest: asio, abseil, cpp-httplib, cppcodec, discord-rpc, liblzma, libarchive, libobfuscate, libogg, libpng (apng), libvorbis, nlohmann-json, openal-soft, openssl, parallel-hashmap, physfs, protobuf, pugixml, stduuid, stb, zlib, bshoshany-thread-pool, fmt, ixwebsocket (not on wasm32), spdlog, utfcpp, freetype, inih, luajit (not on android and wasm32), opengl (windows/linux), glew, angle (windows) — [fork] `vcpkg.json:4-62`.
- Precedent licenses: RuneLite BSD-2-Clause ([GitHub API][runelite]); ClassicUO BSD (GitHub API: BSD-2-Clause; its README says "released under the BSD 4 license") ([API][classicuo-api], [README][classicuo-readme]); ModernUO GPL-3.0 ([repo][modernuo]); OpenMW GPLv3 ([README][openmw]); Kaetram MPL-2.0 ([GitHub API][kaetram-api]); 117HD/RLHD "Other" (non-SPDX license) ([search API][rlhd-api]); Canary GPL-2.0 ([README][canary-readme]).
- Asset policy precedents: ClassicUO: "This project does not distribute any copyrighted game assets. In order to run this client you'll need to legally obtain a copy of the Ultima Online Classic Client." and "Using a custom client to connect to official UO servers is strictly forbidden." — [ClassicUO README][classicuo-readme]. OpenMW: "You need to own the game for OpenMW to play Morrowind." — [OpenMW README][openmw].
- The fork's `docs/client-assets-auto-install.md` contains no statement about the legal source or license of the Tibia assets it installs (no mention of CipSoft, tibia.com or license terms) — [fork] (ripgrep).

### Inferences
- Redistributing CipSoft assets is the main legal risk in every option and is independent of the code license. The pattern used by ClassicUO/OpenMW (ship code only; use the user's own copy or an authorized source at first run) is the safe one, and the fork's auto-installer architecture could support it if its asset source is legitimate.
- A new client should carry its own product name, as every long-lived precedent does.

### Gaps
- CipSoft's legal/asset-license page returned HTTP 404 when fetched (attempt: `https://www.tibia.com/support/encyclopedia/content?subtopic=Legal+Agreement`). Trademark status of "Tibia" was not verified from any primary source.
- Individual dependency licenses (e.g., LuaJIT, OpenSSL) were not audited.

## Key question 5: Cross-platform options (desktop, browser, mobile) and C++/OpenGL vs web-native vs Godot/Unity

### Takeaway
The fork already builds for desktop, browser (Emscripten 6.0.13, WebGL2, pthreads, fixed 1 GB initial memory) and Android (Gradle, precompiled LuaJIT), while iOS is still an open README task. The pthread/fixed-memory web recipe is restrictive to host, and WebGPU is "Limited availability" and not Baseline.

### Cited Findings
- Browser build: `Dockerfile.browser` pins emsdk 6.0.13, uses the `wasm32-emscripten-pthread` vcpkg triplet and links with `-pthread -matomics -mbulk-memory -s ALLOW_MEMORY_GROWTH=0 -s INITIAL_MEMORY=1073741824 -s USE_PTHREADS=1 -s PTHREAD_POOL_SIZE=4 -s WASM=1 -s NO_EXIT_RUNTIME=1 -fno-lto` — [fork] `Dockerfile.browser:38-41,63-76`.
- Link options include `-sMAX_WEBGL_VERSION=2` and `-sALLOW_MEMORY_GROWTH=0` — [fork] `src/CMakeLists.txt:948,955`.
- The vcpkg manifest excludes luajit on android and wasm32; the Android build instead requires a precompiled LuaJIT archive (CMake fails with a fatal error otherwise) — [fork] `vcpkg.json:46-49`, `src/CMakeLists.txt:285-297`.
- Android: EGL context with version fallbacks; Gradle project under `android/` (app, gradle, build.gradle, BUILDING.md) — [fork] `src/framework/platform/androidwindow.cpp:129-133`, `android/` listing.
- iOS is not yet a target: README "The Mobile Project" tasks are "Compile on Android devices [x]", "Compile on Apple devices [ ]", "Adapt the UI reusing the existing LUA code [ ]" — [fork] `README.md:504-510`.
- Browser precedent in the family: OTArchive/otclient, "OTClient Redemption adapted to work when built with emscripten", forked from opentibiabr/otclient, branch `browser`, 9 stars / 7 forks, 4,785 commits — [GitHub][otarchive]; listed in the fork README as "Browser Client — @OTArchive" — [fork] `README.md:408-414`.
- Managed-stack precedent: ClassicUO supports "Browser [Chrome]; Windows [DirectX 11, OpenGL, Vulkan]; Linux [OpenGL, Vulkan]; macOS [Metal, OpenGL, MoltenVK]" from one codebase — [ClassicUO README][classicuo-readme].
- Web-native precedent: Kaetram-Open, "open-source 2D HTML5 MMORPG. It is an extended version of BrowserQuest (BQ).", TypeScript, default branch `develop`, topics include html5-canvas and tileset — [GitHub API][kaetram-api]. The org also hosts a fork of the Godot engine (updated 2024-12-09) and godot-google-play-billing (2024-05-30) — [Kaetram org][kaetram-org].
- MDN on WebGPU: "Limited availability"; "not Baseline because it does not work in some of the most widely-used browsers"; secure contexts only; a "compatibility mode" (`featureLevel: "compatibility"`) restricts to a subset that runs on OpenGL ES 3.1 / Direct3D 11-class APIs — [MDN WebGPU API][mdn-webgpu].

### Inferences
- **Threads plus fixed memory on the web is restrictive to host.** `USE_PTHREADS` implies SharedArrayBuffer/cross-origin-isolation requirements, and `ALLOW_MEMORY_GROWTH=0` with a 1 GB initial heap can fail on constrained browsers; I did not verify these Emscripten semantics against the Emscripten docs in this pass.
- **WebGPU is not a near-term path for this codebase**: the web build targets WebGL2 through Emscripten's GL emulation, and WebGPU itself is not Baseline.
- **Web-native (TypeScript + WebGL/WebGPU)** buys instant updates and browser reach but means re-implementing the whole C++ asset/protocol core (~90k LOC) and giving up binary parity with desktop/mobile. **Godot/Unity** has the same rewrite cost as a TS client plus an engine runtime; engine licensing was not researched. **C++/GL core** keeps one codebase across desktop, web and Android, capped at GLES/WebGL2-class features.
- **Option D is the way to get both**: compile the protocol/asset/game core once and bind thin platform front-ends to it.

### Gaps
- Emscripten's WebGPU documentation could not be fetched (three URL guesses returned 404).
- Which Lua VM the wasm build uses was not verified.
- Godot/Unity licensing, export sizes and per-platform store constraints were not researched.

## Key question 6: Precedents: how other retro-MMO communities modernized their clients

### Takeaway
The durable precedents are either an enhancement layer on an open client (117HD on RuneLite) or a from-scratch client that requires the user's own assets (ClassicUO, OpenMW); all are multi-year, few-maintainer projects.

### Cited Findings
- RuneLite: "Open source Old School RuneScape client", Java, BSD-2-Clause, created 2016-04-30, pushed 2026-12-14, 5,539 stars, 5,874 forks — [GitHub API][runelite].
- 117HD: repo is now `117HD/RLHD`, "Old School RuneScape GPU renderer with a suite of graphical enhancements.", Java, created 2022-07-01, pushed 2026-12-10, 90 stars, 90 forks, license "Other" (non-SPDX) — [search API][rlhd-api], [README][rlhd-readme].
- 117HD is distributed as a RuneLite Plugin Hub plugin ("Download RuneLite... Search for '117 HD'... Click Install") — [README][rlhd-readme].
- ClassicUO: "An open source implementation of the Ultima Online Classic Client", C# on FNA-XNA ("C# is chosen because there is a large community of developers working on Ultima Online server emulators in C#, because FNA-XNA exists"), created 2018-08-30, pushed 2026-12-05, 753 stars, 444 forks — [README][classicuo-readme], [search API][classicuo-api].
- ClassicUO status: "The client is currently under heavy development but is functional... primarily tested against Ultima Online free shards."; its "Legal" section says the code "has been written using the following projects as a reference: OrionUO, Razor, UltimaXNA, ServUO" — [README][classicuo-readme].
- ModernUO: "Highly Performant & Scalable Ultima Online Server Emulator", .NET 11, GPL-3.0, 377 stars, 252 forks, 3,373 commits, two collaborators listed — [repo][modernuo].
- Kaetram: created 2019-05-27, pushed 2026-10-13, 765 stars, 219 forks, TypeScript, MPL-2.0 — [GitHub API][kaetram-api].
- OpenMW: "open-source open-world RPG game engine that supports playing Morrowind... You need to own the game for OpenMW to play Morrowind", C++, GPL-3.0, version 0.53.0, 6.8k stars, 1.2k forks, 39,853 commits, platforms Windows 10+/macOS 14.8+/Linux, "We do not support 32-bit platforms." — [GitHub][openmw].
- OpenMW on compatibility: "Pre-existing modifications created for the original Morrowind engine can be hit-and-miss... Some mods also rely on quirky behaviour or engine bugs in order to work." — [GitHub][openmw].

### Inferences
- **Two viable archetypes map directly onto the options.** 117HD is the "option B" archetype (a GPU renderer plus enhancements layered on an existing open client that owns protocol and UI), started 2022 and still pushed in Dec 2026. ClassicUO and OpenMW are the "option C" archetype (ground-up client/engine that reuses original assets but rewrites everything else), and both took many years to become "functional" with tiny core teams.
- **Asset handling is uniform:** none of the precedents ships copyrighted game data; the client loads the user's own installation. For Tibia, the equivalent is loading the user's (or an authorized) Tibia asset install, which the fork's client-assets auto-install already addresses technically.
- **Engine choice follows the ecosystem:** ClassicUO picked C#/FNA because the UO server ecosystem is C#; for OpenTibia the ecosystem is C++ (TFS, Canary, otclient), which argues against a C#/Unity or GDScript rewrite unless a different goal (mobile store presence, web reach) dominates.

### Gaps
- 117HD's README only links to the Plugin Hub and Discord; its GPU requirements, asset-licensing model and contributor count were not retrievable.
- Kaetram's README and the status of its Godot fork were not fetched; how it handles assets is unverified.
- "OpenTibia in Unity/Godot" projects and Minecraft-related analogies were not found through verifiable sources in this pass.

## Key question 7: Team sizes, timelines and failure modes of otclient forks and ground-up rewrites

### Takeaway
Public data shows a fragmented fork lineage in which most lineages went dormant (edubart upstream: no push since 2024-09; OTCv8 repos: no push since 2023/2024, one archive), while only the Redemption line (opentibiabr/otclient) and the user's fork stayed active; the recurring cost driver is per-version protocol/feature churn.

### Cited Findings
- edubart/otclient: created 2010-11-18, `pushed_at` 2024-09-14, 709 stars, 406 forks, not archived — [GitHub API][edubart].
- opentibiabr/otclient (the `mehah/otclient` URL redirects here): "An alternative tibia client for otserv written in C++20 and Lua...", created 2020-06-18, pushed 2026-12-11, 553 stars, 591 forks, primary language Lua, not archived — [GitHub API][redemption].
- OTCv8 line: `OTCv8/otcv8-dev` ("OTCv8 Development repository (source code)") created 2021-02-22, pushed 2024-07-20, 100 stars, 213 forks; `OTCv8/otclientv8` ("Clean, ready to use version of OTClientV8 - Alternative, highly optimized Tibia client") pushed 2023-02-26, 308 stars, 217 forks; `opentibiabr/otcv8` ("OTCv8 for OpenTibia Community.") is `archived: true`, pushed 2024-06-21 — [search API][otcv8-search]. The formerly canonical `kondrah/otclient` repo returns 404 on the API — [fetch attempt](https://api.github.com/repos/kondrah/otclient).
- Browser fork: OTArchive/otclient has 9 stars and 7 forks — [GitHub][otarchive].
- Per-version churn is visible in the fork README roadmap (many version-specific features at 0%) — [fork] `README.md:567-581`; the README also flags a bundled "Encryption System" as "unsafe implementation" — `README.md:299-307`.
- Precedent timelines: ClassicUO created 2018-08-30 and still "under heavy development" with one person listed with direct push access — [README][classicuo-readme], [API][classicuo-api]; OpenMW at version 0.53.0 after 39,853 commits — [GitHub][openmw]; RuneLite created 2016-04-30 — [API][runelite]; Kaetram created 2019-05-27 — [API][kaetram-api].
- Sponsorship pattern in the fork README: features labelled "Sponsored" (Bot V8 "adapted 85%", Shader with Framebuffer, Full Cyclopedia, Wheel of Destiny) alongside volunteer "Community" features — [fork] `README.md:465-489`.

### Inferences
- **Failure mode 1: upstream abandonment and fork fragmentation.** The original repo stopped receiving pushes in 2024, OTCv8's repos stopped in 2023/2024, and the community consolidated on the Redemption fork. Betting on a fork means tracking an active upstream (Redemption) or owning the whole maintenance burden.
- **Failure mode 2: protocol treadmill.** Every Tibia release adds packets and features; a client that targets many protocols accumulates feature flags (133 in this parser) and never-finishing per-version roadmaps. A ground-up client would need to pick a narrow protocol set to be feasible.
- **Failure mode 3: single-maintainer bus factor.** ClassicUO lists one person with push access; the OTCv8 and edubart repos went dormant when their main authors stopped. Long-lived rewrites survive only with a funded or steady core (OpenMW, RuneLite) or sponsorship (as in the Redemption README).
- **Estimated cost, no public data (estimate):** option A is weeks-to-months of focused work for renderer-level improvements; option B is months for a small team (rewrite of ~700 lines of renderer plus the 32-file UI layer while preserving the Lua-facing API); option C is multi-year for a small team because at least ~12.3k lines of client protocol/game-state code (parse 6,540 + send 1,636 + game 1,882 + map 1,355 + mapview 875) must be re-created before any UI exists, and the UI itself is ~110k lines of Lua in the current client; option D sits between B and C.

### Gaps
- No public team-size or hours data exists for any otclient fork; the counts above are repo activity, not headcount.
- OTLand forum and r/Tibia threads about failed rewrites could not be searched with the available tools (no web search); community sentiment is unverified.

## Key question 8: What do the findings imply for choosing between A (extend the fork), B (new renderer/UI on the otclient core), C (ground-up new client) and D (headless core plus front-ends)?

### Takeaway
The evidence favors A now and B as the structured path to a "better-looking" client, because the renderer is decoupled from the 110k-line Lua UI and from protocol code; C is a multi-year rewrite that buys little for this genre; D is worth doing only as a by-product of B if browser/mobile front-ends are a primary goal.

### Cited Findings
- The renderer swap surface is small and C++-only (58 painter call sites in 11 files, 296 draw-pool call sites, 0 in Lua) — [fork] (ripgrep), see Key question 1.
- The protocol/game-state code that C would have to recreate is at least 12,288 lines before thing loaders, minimap and related systems — [fork] file sizes, see Key question 1.
- The fork already ships shader, attached-effect, AA, HiDPI and HTML/CSS UI mechanisms (Key question 2) and supports protocols 7.6-15.25 (Key question 3).
- Browser and Android builds exist; iOS does not (Key question 5).
- Precedents: layer-on-open-client (117HD, active since 2022) vs ground-up (ClassicUO since 2018 "under heavy development"; OpenMW at 0.53.0 after 39,853 commits) — Key question 6.

### Inferences
- **A (continue extending the fork)**: lowest cost; immediate visual wins come from new fragment shaders via `g_shaders`, higher-resolution attached effects (APNG/PNG), UI themes (.otui, HTML/CSS) and HiDPI/AA settings. Limits: integer tile size and CPU lighting remain unless engine work is done; browser/Android targets cap GL features at GLES/WebGL2-class.
- **B (new renderer/UI layer on the same core)**: the best cost/benefit for "better-looking". Replace `Painter`/`DrawPool` internals with persistent GPU buffers and instancing, add a framebuffer post-process chain (bloom.frag already exists), move lighting to the GPU or to a higher-resolution light buffer, and allow fractional zoom. Protocol, game logic and Lua modules stay intact. Main risk: the UI restyle must keep the Lua-facing widget API or the 110k Lua lines must be migrated.
- **C (ground-up client in a modern engine)**: only justified if the goal is a different platform business (web-native, consoles) or dropping legacy protocols; otherwise it re-creates solved problems (protocol matrix, asset loaders, 79 modules) and, per precedent, takes years with a small team.
- **D (headless core plus front-ends)**: technically natural because protocol and asset code are rendering-independent C++, but game objects are LuaObjects and the UI is Lua, so "headless" still means hosting Lua; adopt it only if multiple front-ends (web, mobile, native) are the actual goal, and do it after B's renderer abstraction exists.
- **Decision rule (estimate):** if the target is a better-looking client for existing servers within 3-6 months, choose A; if it is a visually modern client with a new UI within 6-18 months, choose B; choose C or D only with a funded multi-person team and a multi-year horizon.

### Gaps
- No measured development-time data exists for any of A-D; the ranges above are estimates derived from code size and precedent timelines, not from tracked projects.
- Host requirements of the pthread-based wasm build (cross-origin isolation headers) and the feasibility of a WebGPU backend through Emscripten were not verified against primary documentation.
