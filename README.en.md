[简体中文](README.md) | **English** | [日本語](README.ja.md)

# Gaku-Mod-Tools Mod Directory

> Last updated: 2027-01-02

A community directory of open-source mods, plugins, loaders, and development tools for *Gakuen Idolmaster* (PC DMM) (学園アイドルマスター / Gakuen IDOLM@STER).

Projects do not need to belong to the `Gaku-Mod-Tools` organization or depend on `GakuLoader`—any public ecosystem project built around the Gakumas PC client is eligible for inclusion.

---

## Project Index

### Loaders, Plugin Frameworks & Infrastructure

| Project | Role & Relationship | Details | Last Updated |
| :--- | :--- | :--- | :--- |
| [GakuLoader](https://github.com/Gaku-Mod-Tools/GakuLoader) | Native DLL plugin loader (`version.dll`) for the PC DMM version, providing plugin discovery, lifecycle management, and shared host services. | [Details](projects/gakuloader.md) | 2026-12-08 |
| [GakuLoader-API](https://github.com/Gaku-Mod-Tools/GakuLoader-API) | MIT-licensed C11/C++ plugin ABI header contract repository extracted from `GakuLoader` (Single Source of Truth). | — | 2026-12-04 |
| [GakuMarket](https://github.com/Gaku-Mod-Tools/GakuMarket) | Official `GakuLoader` system plugin (`gaku.market`) providing multi-source plugin catalog aggregation, mirror routing, Ed25519 verification, and dependency/conflict resolution. (Requires `GakuLoader`) | — | 2026-12-10 |
| [GakuLoader-Registry](https://github.com/Gaku-Mod-Tools/GakuLoader-Registry) | Official and curated plugin registry for the `GakuLoader` plugin marketplace, including validation tools and GitHub Topic discovery snapshots. | — | 2026-12-10 |
| [Gakumas Localify RE](https://github.com/chihya72/gkms-localify-dmm-RE) / [crested-ezios Fork](https://github.com/crested-ezios/gkms-localify-dmm-RE) | Plugin framework (`version.dll`) for the PC DMM version, offering a `Ctrl+U` in-game overlay, plugin repository management, and built-in font/logging capabilities (including a `GakuLocalifyReHost` compatibility branch). | — | 2026-12-01 |
| [GakuLocalifyReHost](https://github.com/crested-ezios/GakuLocalifyReHost) | Standard `GakuLoader` ABI v1 host plugin that runs the `gkms-localify-dmm-RE` managed runtime and native overlay inside `GakuLoader`. (Requires `GakuLoader`) | — | 2026-12-04 |
| [Gakumas Mod Runtime](https://github.com/chihya72/gakumas-mod-runtime) | Standalone local AssetBundle loading and management plugin supporting visual asset replacement for costumes, hairstyles, models, and textures. | — | 2026-09-10 |

### Photography, Stage & Performance

| Project | Role & Relationship | Details | Last Updated |
| :--- | :--- | :--- | :--- |
| [GakuMotion](https://github.com/crested-ezios/GakuMotion) | GakuLoader plugin for MMD/VMD playback, multi-idol performances, facial expressions, camera control and audio sync. Find stable and beta builds on the [upstream Releases page](https://github.com/crested-ezios/GakuMotion/releases). | [Details](projects/gakumotion.md) | 2026-12-27 |
| [GakuAudio](https://github.com/crested-ezios/GakuAudio) | `GakuLoader`-based native audio capability plugin (`gakuaudio.core/v1`) providing multi-format local audio decoding, real-time spatial DSP effects, and offline audio mixing/rendering. (Requires `GakuLoader`) | — | 2026-12-09 |
| [VideoExporter](https://github.com/crested-ezios/VideoExporter) | `GakuLoader` v1 lockstep video recording and FFmpeg encoding export plugin for high-precision offline performance video capture. (Requires `GakuLoader`) | — | 2026-12-09 |
| [ScreenshotManager](https://github.com/crested-ezios/ScreenshotManager) | `GakuLoader` v1 offscreen/Present screenshot capture and ACES alpha matte extraction plugin. (Requires `GakuLoader`) | — | 2026-12-09 |
| [GakuBurstBridge](https://github.com/crested-ezios/GakuBurstBridge) | Optional native physics companion library for `GakuMotion` that forwards external motion poses into the Unity Burst Swing animation stream to drive official hair and skirt physics. | — | 2026-12-09 |
| [GakuStage](https://github.com/54yq/GakuStage) | GakuLoader plugin for playing native Live performances in Photo mode. Switch idols and vocals, control the camera, record in real time or export music videos with bilingual lyrics. | — | 2026-12-27 |
| [GakuLTM](https://github.com/yunjiansky-a11y/GakuLTM) | `GakuLoader`-based Live lighting timeline plugin supporting lighting keyframes synchronized with the `GakuMotion` timeline, independent light groups, and preset exchange with Blender. (Requires `GakuLoader`) | — | 2026-12-08 |
| [GakuActors](https://github.com/54yq/GakuActors) / [crested-ezios Fork](https://github.com/crested-ezios/GakuActors) | GakuLoader plugin for styling idols, importing external models and arranging multiple performers in Photo and Live modes. | — | 2026-12-27 |
| [GakuSMM](https://github.com/yunjiansky-a11y/GakuSMM) | `GakuLoader`-based scene model management plugin supporting categorized scene object scanning, search, hide/restore, and marquee selection. (Requires `GakuLoader`) | — | 2026-12-05 |
| [GakuSRM](https://github.com/yunjiansky-a11y/GakuSRM) | Upgraded successor to `GakuSMM` for scene resource management, adding preview playback for 317 in-game sound effects and an SFX timeline triggered along `GakuMotion` playback time. (Requires `GakuLoader`) | — | 2026-12-05 |

### Models, Costumes & Offline Authoring Tools

| Project | Role & Relationship | Details | Last Updated |
| :--- | :--- | :--- | :--- |
| [GakumasMI](https://github.com/chihya72/gakumas-modding) | Blender-based visual mod authoring pipeline for creating costume and hairstyle AssetBundles, providing model cleanup, bone mapping, and export toolchains. | — | 2026-09-10 |
| [Gakumas-PMX-Export](https://github.com/mr-quinn33/Gakumas-PMX-Export) | Unity project for exporting Gakumas characters and in-game models to `.pmx` files. | — | 2025-08-03 |
| [GakuenMME](https://github.com/croakfang/GakuenMME) | *Gakuen Idolmaster*-style HLSL shaders for MikuMikuDance. | — | 2026-03-12 |
| [Gakumas Photo Studio](https://github.com/JayAlbertZhao/gakumas-photo-studio) | Unity / Tuanjie-based character animation and scene rendering toolkit (UPM package `Gakumas.Toolkit`) and preview application. | — | 2026-09-27 |
| [Gakumas Player](https://github.com/a1415102876-alt/Gakumas-Player) | Browser-based WebGL 3D story player supporting Beat script staging, visual editing, and character motion/expression driving. | — | 2026-12-08 |
| [gakumas-core](https://github.com/AL-1Skiedo/gakumas-core) | Standalone open-source (AGPL-3.0) Unity 6 URP Live batch conversion pipeline that extracts and rebuilds plaintext UnityFS Live assets (Timeline, actor swing physics, lighting, camera, and VFX) into an independent Unity project. (Standalone upstream; does not require `GakuLoader`) | — | 2026-12-19 |

### Graphics, Display & Localization

| Project | Role & Relationship | Details | Last Updated |
| :--- | :--- | :--- | :--- |
| [gkms-localify-dmm](https://git.chinosk6.cn/chinosk/gkms-localify-dmm) / [GakuLoader Plugin Edition (hosted)](https://gitee.com/Abstergo_Ezios/gkms-localify-dmm) | PC DMM localization and enhancement mod (including the standalone upstream and a refactored `GakuLoader` plugin branch supporting text/texture replacement, multi-plugin coexistence, and service exports). | — | 2026-12-01 |
| [Gakumas Localify Official Plugins](https://github.com/chihya72/gkms-localify-dmm-RE-official-plugins) | Source code and feed for the 14 official `Gakumas Localify RE` plugins (including Chinese text/texture translation, FPS, graphics quality, windowing, physics, camera, Live unlock, etc.). (Requires `Gakumas Localify RE`) | — | 2026-11-29 |
| [Gakumas Localify RE pm Personal Plugins](https://github.com/chihya72/gkms-localify-dmm-RE-plugins-pm) | Open-source RE plugin feed maintained by `pm`, including experimental DLSS 5 neural rendering (`pm.dlss5`) and in-game photo replacement (`pm.photoswap`). (Requires `Gakumas Localify RE`) | — | 2026-11-24 |
| [GkmSuite](https://github.com/yumiaomaio/GkmSuite) | PC landscape adaptation and graphics enhancement plugin (`winmm.dll` injection, including a recording subsystem). | — | 2026-12-05 |
| [GakuFSR4](https://github.com/otokuso/GakuFSR4) | `GakuLoader`-based experimental AMD FSR 4 upscaling and frame generation plugin that bridges DX11 render data to DX12 for scaling and interpolation. (Requires `GakuLoader`) | — | 2026-11-20 |
| [GakuMas-TL](https://github.com/ImaterialC/GakuMas-TL) | Texture translation asset repository for the PC DMM version. | — | 2025-03-20 |
| [gakumas-translator](https://github.com/Samuei2000/gakumas-translator) | Zero-intrusion real-time Japanese-to-Chinese overlay translator for `gakumas.exe`, supporting local Ollama, DeepSeek, and OpenRouter. | — | 2026-11-22 |

### VR & Immersive Experiences

| Project | Role & Relationship | Details | Last Updated |
| :--- | :--- | :--- | :--- |
| [gakumas-VRify](https://github.com/KagaminTheMirror/gakumas-VRify) / [crested-ezios Plugin Fork](https://github.com/crested-ezios/gakumas-VRify) | Unofficial VR mod derived from `gkms-localify-dmm` (including the standalone proxy edition and `GakuLoader` plugin-integrated fork). (Derived from `gkms-localify-dmm`) | — | 2026-12-01 |
| [Gakumas VR](https://github.com/deadpixel134/gakumas-vr) | Meta Quest / OpenXR VR mod for the PC DMM version that renders supported 3D scenes as stereoscopic VR views and presents 2D UI on spatial panels. | — | 2026-11-19 |

### Unpacking, Decryption & Reverse Engineering Tools

| Project | Role & Relationship | Details | Last Updated |
| :--- | :--- | :--- | :--- |
| [Gakuen-idolmaster-ab-decrypt](https://github.com/nijinekoyo/Gakuen-idolmaster-ab-decrypt) | AssetBundle decryption tool for *Gakuen Idolmaster* (Python). | — | 2024-05-27 |
| [GkmasObjectManager](https://github.com/AllenHeartcore/GkmasObjectManager) | Python-based asset library CLI/GUI tool supporting manifest decryption/export, AssetBundle deobfuscation, and texture/audio/video format conversion. | — | 2026-12-08 |
| [GakumasAssetExplorer](https://github.com/shun-god/GakumasAssetExplorer) | Asset browsing, retrieval, and batch character voice/line export tool. (Derived from `GkmasObjectManager`) | — | 2026-12-05 |
| [HatsuboshiToolkit](https://github.com/DreamGallery/HatsuboshiToolkit) | Gakumas game asset retrieval and unpacking toolkit (Python). | — | 2026-11-16 |
| [Gakumas_Resource_Indexer](https://github.com/branch2026/Gakumas_Resource_Indexer) | Resource indexing tool that reads the DMM `octocacheevai` manifest and exports `gakumas-resource-index.json` offline. | — | 2026-11-29 |
| [gakumas-music-extractor](https://github.com/Graynish-50124/gakumas-music-extractor) | Windows GUI tool to search and extract music assets from *Gakuen Idolmaster* PC offline data. | — | 2026-10-21 |
| [gkmas-delta](https://github.com/Hoshisaki-Kyogiri/gkmas-delta) | Incremental asset updater tool for *Gakuen Idolmaster* (Python). | — | 2026-11-14 |
| [gkms-meta-dec](https://github.com/chinosk6/gkms-meta-dec) | Game metadata decryption tool. | — | 2025-04-26 |
| [campus-meta](https://github.com/vilebbit/campus-meta) | Automated `global-metadata` deobfuscation tool (C). | — | 2026-07-29 |
| [Gakumas_mod](https://github.com/dhlrunner/Gakumas_mod) | PC DMM reverse engineering helper supporting IL2CPP / protected `GameAssembly.dll` dumping and Unity function hook debugging. | — | 2025-03-19 |

### Launchers & System Utilities

| Project | Role & Relationship | Details | Last Updated |
| :--- | :--- | :--- | :--- |
| [Gakumas_Launcher](https://github.com/a4nqi3n/Gakumas_Launcher) | Lightweight launcher to start *Gakuen Idolmaster* PC directly without the DMM client. | — | 2025-12-13 |
| [gakumas-launcher](https://github.com/i0rph/gakumas-launcher) | Windows launcher for running the DMM PC version without DMM Game Player or VPN. | — | 2026-11-13 |
| [GKMSLauncher](https://github.com/DragonheartLX/GKMSLauncher) | Slint-based PC launcher that reads DMM launch parameters to start the game and manages plugin configs and updates. | — | 2026-11-29 |
| [gakumas-fast-launcher](https://github.com/iwaDev3/gakumas-fast-launcher) | Lightweight pure-Rust DMM launcher supporting proxy-based region-restriction bypass on startup. | — | 2026-12-07 |
| [gakumas-proton](https://github.com/0nikod/gakumas-proton) | Compatibility configuration guide/setup for running *Gakuen Idolmaster* PC under Linux / Proton. | — | 2026-12-07 |
| [gakumas-rich-presence](https://github.com/konattsu/gakumas-rich-presence) | Unofficial Windows Discord Rich Presence status sync daemon. | — | 2026-06-28 |
| [Gakumas-RPC-DMM](https://github.com/sino87/Gakumas-RPC-DMM) | Real-time Discord Rich Presence status display tool for *Gakuen Idolmaster* DMM. | — | 2026-12-03 |

### Automation & Assistant Scripts

| Project | Role & Relationship | Details | Last Updated |
| :--- | :--- | :--- | :--- |
| [MaaGakumasu](https://github.com/SuperWaterGod/MaaGakumasu) | MaaFramework-based automation assistant supporting dailies, Produce runs, and Idol Road for both PC DMM and emulators. | — | 2026-12-08 |
| [Gakumas_Helper](https://github.com/Kirinigh/Gakumas_Helper) | Assistant script tested and tuned for Windows DMM PC, covering dailies, Produce runs, and Arena win-rate opponent selection. (Derived from `MaaGakumasu`) | — | 2026-12-10 |
| [kotones-auto-assistant (kaa)](https://github.com/XcantloadX/kotones-auto-assistant) | Automated daily and Produce script supporting both PC DMM and emulators. | — | 2026-12-08 |
| [gakumas-assistant](https://github.com/skyfsj/gakumas-assistant) | YOLO- and OCR-based automation assistant supporting Windows PC / DMM mode and launching without DMMPlayer. | — | 2026-05-27 |
| [hiro-gakumas-hero](https://github.com/matto49/hiro-gakumas-hero) | LLM vision- and decision-driven automated card-play / Produce framework supporting Windows DMM. | — | 2026-12-09 |
| [gakumas-rehearsal-automation](https://github.com/Taka499/gakumas-rehearsal-automation) | Background auto-screenshot tool for Arena rehearsals in *Gakuen Idolmaster* DMM. | — | 2026-09-24 |
| [MaaGakumas](https://github.com/KiraKasumi/MaaGakumas) | MaaFramework (Windows Win32 controller) automation module providing LLM RL and benchmark environment interaction for GakumasBench. | — | 2026-11-25 |
| [GakuAutoTools](https://github.com/crested-ezios/GakuAutoTools) | `GakuLoader` ABI v1 background automation, virtual input, UI inspection, dynamic stdio MCP server, and declarative flow runner. (Requires `GakuLoader`) | — | 2026-12-09 |
| [GakuDebugger](https://github.com/54yq/GakuDebugger) | Inspect Unity scene objects, sample character bones and cameras over time, and analyze D3D11 draw calls via MCP. (Requires `GakuLoader` and `GakuAutoTools`) | — | 2027-01-02 |
| [ghl-maa-bridge](https://github.com/yzhouwang/ghl-maa-bridge) | Real-time bridge and deck ledger tool connecting GHL (Gakumas Headless Lab) policies/deciders to `MaaGakumasu`. (Works with `MaaGakumasu`) | — | 2026-11-29 |
| [Gakumancy](https://github.com/minase-chihiro/gakumancy) | Desktop assistant for *Gakuen Idolmaster* DMM PC offering one-click dailies, auto-Produce, Training, and Idol Road automation. | — | 2026-12-09 |
| [Gakumas-State](https://github.com/sino87/Gakumas-State) | C# library for reading current UI screen and gameplay state in *Gakuen Idolmaster* DMM. | — | 2026-12-03 |
| [gakumas-pilot](https://github.com/huochai67/gakumas-pilot) | Zero-LLM high-speed automation tool for the DMM version (Rust single-core + Tauri 2 GUI + Lua 5.4 hot-reload + BepInEx 6 bridge plugin). | — | 2026-12-10 |

---

## Areas Open for Exploration

The following areas currently lack standalone public projects or complete ecosystem tools. Community submissions of related projects, experimental prototypes, or research repositories are welcome:

- **In-Game Non-Linear Performance Choreography**: Multi-track timeline sequencers and director tools that interface in real time with in-game motion and camera APIs.

---

## Submission & Maintenance Guidelines

### Inclusion & Aggregation Principles
- **Aggregate Active Same-Origin Forks**: Actively maintained, feature-extending, or compatibility-adapting forks sharing a common technical origin and similar product positioning are, in principle, listed side by side in the "Project" column of the same entry (e.g., `[Upstream](...) / [xxx Fork](...)`).
- **List Independent Derivatives Separately**: Derivative projects that have established an independent product identity (such as a refactored new direction or standalone toolchain) may be listed as separate entries with their origin noted in "Role & Relationship".
- **Last Updated Date**: "Last Updated" reflects the date of the most recent valid commit across all branches of all repositories listed in that entry's "Project" column (both upstream and side-by-side forks).

### How to Add or Correct an Entry
Feel free to open a [Pull Request](https://github.com/Gaku-Mod-Tools/Mod-Directory/pulls) to edit this file (and add a detail page under `projects/` if appropriate), or submit repository links via [Issues](https://github.com/Gaku-Mod-Tools/Mod-Directory/issues). When submitting a new project, please include:

1. **Project Name & Public Repository URL**
2. **One-Sentence Summary** (briefly describing core functionality and the problem it solves)
3. **Category** (e.g., Loaders, Plugin Frameworks & Infrastructure, Photography, Stage & Performance, etc.)
4. **Project Relationship** (whether it is an independent upstream, or a fork / derivative / port of an existing project)
5. **Primary Prerequisites** (e.g., whether it requires `GakuLoader` or a specific runtime)

### Recommended Repository Topics (GitHub Topics)
If your project is hosted on GitHub, consider adding these topics in your repository settings to make discovery easier for other developers:

`gakumas` · `gakumas-mod` · `gakumas-plugin` · `gaku-mod-tools`

### Submission Boundaries
- This repository indexes only public tools and code links. **Never upload game client binaries, unpacked commercial art/audio assets, or unsanitized logs containing personal tokens or account credentials in Issues, PRs, or the repository.**
- Directory maintenance is manually reviewed to ensure project entries remain accurate and consistent with their corresponding repositories.
