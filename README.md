**简体中文** | [English](README.en.md) | [日本語](README.ja.md)

# Gaku-Mod-Tools 模组目录

> 最后维护时间：2027-01-02

面向《学园偶像大师》（学園アイドルマスター / Gakuen IDOLM@STER）PC DMM 版的开源模组、插件、加载器及开发工具社区目录。

项目无需属于 `Gaku-Mod-Tools` 组织，也不强制依赖 `GakuLoader`，只要围绕学马仕 PC 端展开的公开生态项目均可收录。

---

## 项目索引

### 加载器、插件框架与基础设施

| 项目 | 定位与关系 | 详情 | 最新更新时间 |
| :--- | :--- | :--- | :--- |
| [GakuLoader](https://github.com/Gaku-Mod-Tools/GakuLoader) | 面向 PC DMM 版的原生 DLL 插件加载器（`version.dll`），提供插件发现、生命周期管理及共享宿主服务。 | [详情页](projects/gakuloader.md) | 2026-12-18 |
| [GakuLoader-API](https://github.com/Gaku-Mod-Tools/GakuLoader-API) | 从 `GakuLoader` 独立提取的 MIT 许可 C11/C++ 插件 ABI 头文件契约仓库（Single Source of Truth）。 | — | 2026-12-18 |
| [GakuMarket](https://github.com/Gaku-Mod-Tools/GakuMarket) | `GakuLoader` 官方系统插件（`gaku.market`），提供多源插件目录聚合、镜像路由、Ed25519 校验与依赖冲突解析。（依赖 `GakuLoader`） | — | 2026-12-25 |
| [GakuLoader-Registry](https://github.com/Gaku-Mod-Tools/GakuLoader-Registry) | `GakuLoader` 插件市场的官方与精选插件注册表，含校验工具与 GitHub Topic 发现快照。 | — | 2026-12-27 |
| [Gakumas Localify RE](https://github.com/chihya72/gkms-localify-dmm-RE) / [crested-ezios Fork](https://github.com/crested-ezios/gkms-localify-dmm-RE) | 面向 PC DMM 版的插件框架（`version.dll`），提供 `Ctrl+U` 游戏内面板、插件库管理及内置字体/日志能力（含 `GakuLocalifyReHost` 兼容适配分支）。 | — | 2026-12-26 |
| [GakuLocalifyReHost](https://github.com/crested-ezios/GakuLocalifyReHost) | 标准 `GakuLoader` ABI v1 宿主插件，在宿主内运行 `gkms-localify-dmm-RE` 托管运行时与原生浮层。（依赖 `GakuLoader`） | — | 2026-12-26 |
| [Gakumas Mod Runtime](https://github.com/chihya72/gakumas-mod-runtime) | 独立的本地 AssetBundle 加载与管理插件，支持服装、发型、模型及贴图等视觉资产替换。 | — | 2026-12-23 |

### 摄影、舞台与演出

| 项目 | 定位与关系 | 详情 | 最新更新时间 |
| :--- | :--- | :--- | :--- |
| [GakuMotion](https://github.com/crested-ezios/GakuMotion) | 基于 GakuLoader 的 MMD/VMD 演出插件，支持多人演出、表情、运镜和音频同步。正式版和 Beta 均在[上游 Releases](https://github.com/crested-ezios/GakuMotion/releases) 发布。 | [详情页](projects/gakumotion.md) | 2026-12-27 |
| [GakuAudio](https://github.com/crested-ezios/GakuAudio) | 基于 GakuLoader 的原生音频能力插件（`gakuaudio.core/v1`），提供多格式本地音频解码、实时 DSP 空间音效与离线混音渲染。（依赖 `GakuLoader`） | — | 2026-12-10 |
| [VideoExporter](https://github.com/crested-ezios/VideoExporter) | 基于 GakuLoader v1 的锁步视频录制与 FFmpeg 编码导出插件，支持高精度离线演出成片录制。（依赖 `GakuLoader`） | — | 2026-12-18 |
| [ScreenshotManager](https://github.com/crested-ezios/ScreenshotManager) | 基于 GakuLoader v1 的离屏/Present 截图捕获与 ACES Alpha 透明通道提取插件。（依赖 `GakuLoader`） | — | 2026-12-10 |
| [GakuBurstBridge](https://github.com/crested-ezios/GakuBurstBridge) | GakuMotion 的可选原生物理伴生库，将外部动作姿态传递给 Unity Burst Swing 动画流以驱动官方头发和裙摆解算。 | — | 2026-12-18 |
| [GakuStage](https://github.com/54yq/GakuStage) | 基于 GakuLoader，在摄影模式中播放原生 Live，支持更换角色与演唱版本、自由运镜、实时录像和双语歌词 MV 导出。 | — | 2026-12-27 |
| [GakuLTM](https://github.com/yunjiansky-a11y/GakuLTM) | 基于 GakuLoader 的 Live 灯光时间轴插件，支持按 `GakuMotion` 时间轴打灯光关键帧、独立灯组及与 Blender 互换预设。（依赖 `GakuLoader`） | — | 2026-12-24 |
| [GakuActors](https://github.com/54yq/GakuActors) / [crested-ezios Fork](https://github.com/crested-ezios/GakuActors) | 基于 GakuLoader 的人物管理插件，支持造型搭配、外部模型导入，以及摄影和 Live 中的多人站位编排。 | — | 2026-12-27 |
| [GakuSMM](https://github.com/yunjiansky-a11y/GakuSMM) | 基于 GakuLoader 的场景模型管理插件，支持场景对象分类扫描、搜索、隐藏恢复与画面划选。（依赖 `GakuLoader`） | — | 2026-12-24 |
| [GakuSRM](https://github.com/yunjiansky-a11y/GakuSRM) | `GakuSMM` 后继升级版场景资源管理插件，新增 317 个游戏音效试听与跟随 `GakuMotion` 播放时间触发的音效时轴。（依赖 `GakuLoader`） | — | 2026-12-24 |

### 模型、服装与离线创作工具

| 项目 | 定位与关系 | 详情 | 最新更新时间 |
| :--- | :--- | :--- | :--- |
| [GakumasMI](https://github.com/chihya72/gakumas-modding) | 基于 Blender 的视觉 Mod 制作流水线，用于制作服装、发型等 AssetBundle，提供模型整理、骨骼映射与导出工具链。 | — | 2026-12-23 |
| [Gakumas-PMX-Export](https://github.com/mr-quinn33/Gakumas-PMX-Export) | 用于将学马仕角色与游戏模型导出为 `.pmx` 文件的 Unity 工程。（仓库已失效） | — | 已失效 |
| [GakuenMME](https://github.com/croakfang/GakuenMME) | 面向 MikuMikuDance 的《学园偶像大师》风格 HLSL 着色器。 | — | 2026-03-12 |
| [Gakumas Photo Studio](https://github.com/JayAlbertZhao/gakumas-photo-studio) | 基于 Unity / Tuanjie 的角色动画与场景渲染工具库（UPM 包 `Gakumas.Toolkit`）及预览应用。 | — | 2026-09-27 |
| [Gakumas Player](https://github.com/a1415102876-alt/Gakumas-Player) | 运行在浏览器中的 WebGL 3D 剧情播放器，支持 Beat 脚本演出、可视化编辑及角色动作/表情驱动。 | — | 2026-12-21 |
| [gakumas-core](https://github.com/AL-1Skiedo/gakumas-core) | 独立开源（AGPL-3.0）的 Unity 6 URP Live 演出批量转换管线，支持将明文 UnityFS 演出资产（Timeline、角色物理、灯光、镜头与特效）离线提取并重建为独立 Unity 工程。（独立上游，不依赖 `GakuLoader`） | — | 2026-12-25 |
| [gakuverse](https://github.com/storyxy3/gakuverse) / [Gakumas-master](https://github.com/storyxy3/Gakumas-master) | 非官方 3D Live 演出播放器，支持拍照、调镜头并运行 `GakuLoader` 官方插件（含自动更新的演出资料索引仓库）。 | — | 2026-12-26 |

### 画质、显示与本地化

| 项目 | 定位与关系 | 详情 | 最新更新时间 |
| :--- | :--- | :--- | :--- |
| [gkms-localify-dmm](https://git.chinosk6.cn/chinosk/gkms-localify-dmm) / [GakuLoader 插件版 (hosted)](https://gitee.com/Abstergo_Ezios/gkms-localify-dmm) | PC DMM 本地化与功能增强模组（含独立版上游与重构后的 `GakuLoader` 插件版分支，支持文本/贴图替换、多插件共存与服务导出）。 | — | 2026-12-26 |
| [Gakumas Localify 官方插件库](https://github.com/chihya72/gkms-localify-dmm-RE-official-plugins) | `Gakumas Localify RE` 官方 14 个插件的源码与订阅源（含汉化文本/贴图、帧率、画质、窗口、物理、镜头、Live 解锁等）。（依赖 `Gakumas Localify RE`） | — | 2026-12-14 |
| [Gakumas Localify RE pm 个人插件库](https://github.com/chihya72/gkms-localify-dmm-RE-plugins-pm) | `pm` 维护的 RE 开源插件订阅源，包含 DLSS 5 神经渲染实验版（`pm.dlss5`）与游戏内照片替换支持（`pm.photoswap`）。（依赖 `Gakumas Localify RE`） | — | 2026-12-14 |
| [zaevi/gakumas-re-plugins](https://github.com/zaevi/gakumas-re-plugins) | 面向 `Gakumas Localify RE` 的界面增强插件订阅源（培育周数与审查基准、回忆卡 HIF 图标、回忆按技能卡排序）。（依赖 `Gakumas Localify RE`） | — | 2026-12-20 |
| [GkmSuite](https://github.com/yumiaomaio/GkmSuite) | PC 端横屏适配与画质增强插件（`winmm.dll` 注入，含录制子系统）。 | — | 2026-12-26 |
| [GakuFSR4](https://github.com/otokuso/GakuFSR4) | 基于 GakuLoader 的 AMD FSR 4 超分与帧生成实验插件，将 DX11 渲染信息桥接至 DX12 执行缩放与插帧。（依赖 `GakuLoader`） | — | 2026-11-20 |
| [GakuMas-TL](https://github.com/ImaterialC/GakuMas-TL) | 面向 PC DMM 版的贴图翻译资源仓库。 | — | 2025-03-20 |
| [gkms_comic_data](https://github.com/chihya72/gkms_comic_data) | 《学园偶像大师》一格、四格漫画汉化贴图可选资源包。 | — | 2026-12-27 |
| [gakumas-translator](https://github.com/Samuei2000/gakumas-translator) | 面向 `gakumas.exe` 的零侵入实时日转中悬浮窗翻译工具，支持本地 Ollama、DeepSeek 与 OpenRouter。 | — | 2026-11-22 |

### VR 与沉浸式体验

| 项目 | 定位与关系 | 详情 | 最新更新时间 |
| :--- | :--- | :--- | :--- |
| [gakumas-VRify](https://github.com/KagaminTheMirror/gakumas-VRify) / [crested-ezios Plugin Fork](https://github.com/crested-ezios/gakumas-VRify) | 基于 `gkms-localify-dmm` 衍生的非官方 VR 模组（含独立代理版与 `GakuLoader` 插件集成复刻）。（衍生自 `gkms-localify-dmm`） | — | 2026-12-14 |
| [Gakumas VR](https://github.com/deadpixel134/gakumas-vr) | 面向 PC DMM 版的 Meta Quest / OpenXR VR 模组，将支持的 3D 场景渲染为立体 VR 视图，2D 界面以空间面板呈现。 | — | 2026-12-14 |

### 解包、解密与逆向工具

| 项目 | 定位与关系 | 详情 | 最新更新时间 |
| :--- | :--- | :--- | :--- |
| [Gakuen-idolmaster-ab-decrypt](https://github.com/nijinekoyo/Gakuen-idolmaster-ab-decrypt) | 《学园偶像大师》AssetBundle 文件解密工具（Python）。 | — | 2024-05-27 |
| [GkmasObjectManager](https://github.com/AllenHeartcore/GkmasObjectManager) | 基于 Python 的资源库 CLI/GUI 工具，支持清单解密导出、AssetBundle 解混淆及贴图/音视频格式转换。 | — | 2026-12-26 |
| [GakumasAssetExplorer](https://github.com/shun-god/GakumasAssetExplorer) | 资源浏览、获取与角色语音/台词批量导出工具。（衍生自 `GkmasObjectManager`） | — | 2026-12-23 |
| [HatsuboshiToolkit](https://github.com/DreamGallery/HatsuboshiToolkit) | 学马仕游戏资源获取与解包工具集（Python）。 | — | 2026-12-14 |
| [Gakumas_Resource_Indexer](https://github.com/branch2026/Gakumas_Resource_Indexer) | 读取 DMM 版 `octocacheevai` 清单并离线导出 `gakumas-resource-index.json` 的资源索引工具。 | — | 2026-11-29 |
| [gakumas-music-extractor](https://github.com/Graynish-50124/gakumas-music-extractor) | 从《学园偶像大师》PC 版离线数据中检索并提取音乐资产的 Windows GUI 工具。 | — | 2026-12-22 |
| [gkmas-delta](https://github.com/Hoshisaki-Kyogiri/gkmas-delta) | 学园偶像大师资源增量更新工具（Python）。 | — | 2026-11-14 |
| [gkms-meta-dec](https://github.com/chinosk6/gkms-meta-dec) | 游戏元数据解密工具。 | — | 2025-04-26 |
| [campus-meta](https://github.com/vilebbit/campus-meta) | `global-metadata` 自动反混淆工具（C）。 | — | 2026-07-29 |
| [Gakumas_mod](https://github.com/dhlrunner/Gakumas_mod) | PC DMM 版逆向辅助工具，支持 IL2CPP / 受保护 `GameAssembly.dll` 转储与 Unity 函数 Hook 调试。 | — | 2025-03-19 |

### 启动器与系统周边

| 项目 | 定位与关系 | 详情 | 最新更新时间 |
| :--- | :--- | :--- | :--- |
| [Gakumas_Launcher](https://github.com/a4nqi3n/Gakumas_Launcher) | 绕过 DMM 客户端直接启动《学园偶像大师》PC 版的轻量启动器。 | — | 2025-12-13 |
| [gakumas-launcher](https://github.com/i0rph/gakumas-launcher) | 无需 DMM Game Player 与 VPN 即可启动 DMM 版游戏的 Windows 启动器。 | — | 2026-11-13 |
| [GKMSLauncher](https://github.com/DragonheartLX/GKMSLauncher) | 基于 Slint 构建的 PC 版启动器，支持读取 DMM 启动参数启动游戏并管理插件配置与更新。 | — | 2026-11-29 |
| [gakumas-fast-launcher](https://github.com/iwaDev3/gakumas-fast-launcher) | 纯 Rust 编写的轻量 DMM 启动器，支持通过代理绕过地区限制启动游戏。 | — | 2026-12-07 |
| [gakumas-proton](https://github.com/0nikod/gakumas-proton) | 在 Linux / Proton 环境下运行《学园偶像大师》PC 版的兼容配置方案。 | — | 2026-12-07 |
| [gakumas-rich-presence](https://github.com/konattsu/gakumas-rich-presence) | Windows 端非官方 Discord Rich Presence 状态同步守护程序。 | — | 2026-06-28 |
| [Gakumas-RPC-DMM](https://github.com/sino87/Gakumas-RPC-DMM) | 面向《学园偶像大师》DMM 版的实时 Discord Rich Presence 状态展示工具。 | — | 2026-12-16 |

### 自动化与辅助脚本

| 项目 | 定位与关系 | 详情 | 最新更新时间 |
| :--- | :--- | :--- | :--- |
| [MaaGakumasu](https://github.com/SuperWaterGod/MaaGakumasu) | 基于 MaaFramework 的自动化助手，支持日常收菜、培育与偶像之路，适配 PC DMM 版与模拟器。 | — | 2026-12-26 |
| [Gakumas_Helper](https://github.com/Kirinigh/Gakumas_Helper) | 面向 Windows DMM PC 版测试与优化的日常、培育及竞技场胜率选敌辅助脚本。（衍生自 `MaaGakumasu`） | — | 2026-12-27 |
| [kotones-auto-assistant (kaa)](https://github.com/XcantloadX/kotones-auto-assistant) | 自动日常与培育脚本，支持 PC DMM 版与模拟器运行。 | — | 2026-12-14 |
| [gakumas-assistant](https://github.com/skyfsj/gakumas-assistant) | 基于 YOLO 与 OCR 的自动化辅助工具，支持 Windows PC / DMM 模式及脱离 DMMPlayer 启动。 | — | 2026-05-27 |
| [hiro-gakumas-hero](https://github.com/matto49/hiro-gakumas-hero) | 基于大语言模型视觉识别与决策的自动打牌/培育工程框架，支持 Windows DMM 版。 | — | 2026-12-25 |
| [gakumas-rehearsal-automation](https://github.com/Taka499/gakumas-rehearsal-automation) | 面向 DMM 版《学园偶像大师》的竞技场演习后台自动截图工具。 | — | 2026-12-27 |
| [MaaGakumas](https://github.com/KiraKasumi/MaaGakumas) | 基于 MaaFramework（Windows Win32 控制器）的自动化模块，为 GakumasBench 提供 LLM 强化学习与基准测试环境交互支持。 | — | 2026-11-25 |
| [GakuAutoTools](https://github.com/crested-ezios/GakuAutoTools) | 基于 GakuLoader ABI v1 的后台自动化、虚拟输入、UI 探测、动态 stdio MCP 服务与声明式流程运行器。（依赖 `GakuLoader`） | — | 2026-12-14 |
| [GakuDebugger](https://github.com/54yq/GakuDebugger) | 通过 MCP 检查 Unity 场景对象，连续采样角色骨骼与相机，并分析 D3D11 绘制记录。（依赖 `GakuLoader` 和 `GakuAutoTools`） | — | 2027-01-02 |
| [ghl-maa-bridge](https://github.com/yzhouwang/ghl-maa-bridge) | 将 GHL（Gakumas Headless Lab）策略与决策器实时桥接至 `MaaGakumasu` 的实时通信与卡组账本工具。（配合 `MaaGakumasu`） | — | 2026-11-29 |
| [Gakumancy](https://github.com/minase-chihiro/gakumancy) | 面向《学园偶像大师》DMM PC 版的桌面助手，提供一键日常、自动育成、研修与偶像之路功能。 | — | 2026-12-09 |
| [Gakumas-State](https://github.com/sino87/Gakumas-State) | 用于读取《学园偶像大师》DMM 版当前界面与游玩状态的 C# 开发库。 | — | 2026-12-16 |
| [gakumas-pilot](https://github.com/huochai67/gakumas-pilot) | 面向 DMM 版的 0-LLM 高速自动化工具（Rust 单核 + Tauri 2 GUI + Lua 5.4 热重载 + BepInEx 6 桥接插件）。 | — | 2026-12-27 |
| [GKMSMainWheel](https://github.com/yuzeis/GKMSMainWheel) | 学马仕考试引擎与 C++ 原生核心、培育模拟器（`GKMSPS`）、出牌网络（`GKMSUINet`）及统一分享码工具集。 | — | 2026-12-22 |
| [shedaniel/gakumas](https://github.com/shedaniel/gakumas) | 面向无头 Linux 环境的 DMM PC 版机器学习自动游玩与实时 AI 顾问（含 Rust 考试引擎与 Proton 宿主控制）。 | — | 2026-12-27 |

---

## 亟待探索与补充的方向

以下方向目前仍缺乏独立的公开项目或完整生态工具，欢迎社区提交相关项目、实验原型或研究仓库：

- **游戏内非线性演出编排**：与游戏内动作/镜头接口实时联动的多轨时间线编排器与导演工具。

---

## 提交与维护指南

### 收录与聚合原则
- **同源活跃 Fork 聚合展示**：具有共同技术起源、相近产品定位的活跃维护、功能扩展及兼容适配 Fork，原则上在同一条目的「项目」列中并列展示仓库链接（如 `[主仓库](...) / [xxx Fork](...)`）。
- **独立衍生项目单独收录**：已形成独立产品定位的衍生项目（如基于他项目重构的全新方向或独立工具链），可单独成条收录并在「定位与关系」中注明来源。
- **更新时间口径**：「最新更新时间」取该条目「项目」列所收录全部仓库（含主仓库与并列 Fork）所有分支中最近一次有效提交的日期。

### 如何新增或修正条目
欢迎直接发起 [Pull Request](https://github.com/Gaku-Mod-Tools/Mod-Directory/pulls) 修改本文件（必要时可在 `projects/` 下补充详情页），或通过 [Issues](https://github.com/Gaku-Mod-Tools/Mod-Directory/issues) 提交仓库链接。提交新项目时，请包含以下信息：

1. **项目名称与公开仓库链接**
2. **一句话定位**（简述核心功能与解决的问题）
3. **所属分类**（如加载器、插件框架与基础设施、摄影、舞台与演出等）
4. **项目关系**（是否为独立上游，或 Fork / 衍生 / 移植自某个现有项目）
5. **主要前置依赖**（如需要 `GakuLoader` 或特定运行时）

### 推荐仓库标签 (GitHub Topics)
若你的项目托管在 GitHub，建议在仓库设置中添加以下标签，方便其他开发者检索：

`gakumas` · `gakumas-mod` · `gakumas-plugin` · `gaku-mod-tools`

### 提交底线
- 仓库内仅索引公开工具与代码链接，**严禁在 Issue、PR 或仓库中上传游戏本体文件、解包商业美术/音频资产，以及包含个人 Token 或账号信息的未脱敏日志**。
- 目录维护以人工审核为主，确保项目信息准确且与对应仓库实际情况一致。
