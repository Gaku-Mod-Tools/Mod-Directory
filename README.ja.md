[简体中文](README.md) | [English](README.en.md) | **日本語**

# Gaku-Mod-Tools MOD ディレクトリ

> 最終更新日：2027-01-02

『学園アイドルマスター』（PC DMM版）向けのオープンソース MOD、プラグイン、ローダー、および開発ツールのコミュニティディレクトリです。

`Gaku-Mod-Tools` オーガニゼーションに属している必要はなく、`GakuLoader` への依存も必須ではありません。学マス PC 版を軸に展開されている公開エコシステムプロジェクトであれば掲載対象となります。

---

## プロジェクト一覧

### ローダー・プラグイン基盤・インフラ

| プロジェクト | 位置づけ・関係性 | 詳細 | 最終更新日 |
| :--- | :--- | :--- | :--- |
| [GakuLoader](https://github.com/Gaku-Mod-Tools/GakuLoader) | PC DMM版向けのネイティブ DLL プラグインローダー（`version.dll`）。プラグイン検出、ライフサイクル管理、共有ホストサービスを提供。 | [詳細ページ](projects/gakuloader.md) | 2026-12-08 |
| [GakuLoader-API](https://github.com/Gaku-Mod-Tools/GakuLoader-API) | `GakuLoader` から独立して切り出された MIT ライセンスの C11/C++ プラグイン ABI ヘッダ契約リポジトリ（Single Source of Truth）。 | — | 2026-12-04 |
| [GakuMarket](https://github.com/Gaku-Mod-Tools/GakuMarket) | `GakuLoader` 公式システムプラグイン（`gaku.market`）。マルチソースのプラグインカタログ集約、ミラールーティング、Ed25519 検証、依存・競合解決を提供。（要 `GakuLoader`） | — | 2026-12-10 |
| [GakuLoader-Registry](https://github.com/Gaku-Mod-Tools/GakuLoader-Registry) | `GakuLoader` プラグインマーケット向けの公式・厳選プラグインレジストリ。検証ツールと GitHub Topic 検出スナップショットを含む。 | — | 2026-12-10 |
| [Gakumas Localify RE](https://github.com/chihya72/gkms-localify-dmm-RE) / [crested-ezios Fork](https://github.com/crested-ezios/gkms-localify-dmm-RE) | PC DMM版向けのプラグインフレームワーク（`version.dll`）。`Ctrl+U` ゲーム内オーバーレイ、プラグインリポジトリ管理、内蔵フォント／ログ機能を提供（`GakuLocalifyReHost` 互換ブランチ含む）。 | — | 2026-12-01 |
| [GakuLocalifyReHost](https://github.com/crested-ezios/GakuLocalifyReHost) | `GakuLoader` 内で `gkms-localify-dmm-RE` マネージドランタイムとネイティブオーバーレイを動作させる標準 `GakuLoader` ABI v1 ホストプラグイン。（要 `GakuLoader`） | — | 2026-12-04 |
| [Gakumas Mod Runtime](https://github.com/chihya72/gakumas-mod-runtime) | 衣装・髪型・モデル・テクスチャ等の視覚アセット置換に対応する独立したローカル AssetBundle 読み込み・管理プラグイン。 | — | 2026-09-10 |

### 撮影・ステージ・演出

| プロジェクト | 位置づけ・関係性 | 詳細 | 最終更新日 |
| :--- | :--- | :--- | :--- |
| [GakuMotion](https://github.com/crested-ezios/GakuMotion) | MMD/VMD 再生、複数人の演出、表情、カメラ操作、音声同期に対応する GakuLoader プラグイン。正式版とベータ版は[本家のリリース一覧](https://github.com/crested-ezios/GakuMotion/releases)で配布。 | [詳細ページ](projects/gakumotion.md) | 2026-12-27 |
| [GakuAudio](https://github.com/crested-ezios/GakuAudio) | GakuLoader ベースのネイティブ音声プラグイン（`gakuaudio.core/v1`）。マルチ形式ローカル音声デコード、リアルタイム空間 DSP エフェクト、オフラインミキシング・レンダリングを提供。（要 `GakuLoader`） | — | 2026-12-09 |
| [VideoExporter](https://github.com/crested-ezios/VideoExporter) | GakuLoader v1 ベースのロックステップ録画＆FFmpeg エンコード書き出しプラグイン。高精度なオフライン演出動画出力に対応。（要 `GakuLoader`） | — | 2026-12-09 |
| [ScreenshotManager](https://github.com/crested-ezios/ScreenshotManager) | GakuLoader v1 ベースのオフスクリーン／Present 撮影および ACES アルファ透過チャンネル抽出プラグイン。（要 `GakuLoader`） | — | 2026-12-09 |
| [GakuBurstBridge](https://github.com/crested-ezios/GakuBurstBridge) | `GakuMotion` 向けの任意導入ネイティブ物理コンパニオンライブラリ。外部モーション姿勢を Unity Burst Swing アニメーションストリームへ渡し、公式の髪・スカート物理を駆動。 | — | 2026-12-09 |
| [GakuStage](https://github.com/54yq/GakuStage) | 撮影モードでゲーム内のライブを再生する GakuLoader プラグイン。アイドルや歌唱バージョンの変更、自由なカメラ操作、リアルタイム録画、2 言語の歌詞付き MV 出力に対応。 | — | 2026-12-27 |
| [GakuLTM](https://github.com/yunjiansky-a11y/GakuLTM) | GakuLoader ベースのライブ照明タイムラインプラグイン。`GakuMotion` タイムラインに沿った照明キーフレーム設定、独立ライトグループ、Blender とのプリセット相互交換に対応。（要 `GakuLoader`） | — | 2026-12-08 |
| [GakuActors](https://github.com/54yq/GakuActors) / [crested-ezios Fork](https://github.com/crested-ezios/GakuActors) | 衣装のコーディネート、外部モデルの読み込み、撮影やライブでの複数人の立ち位置調整に対応する GakuLoader プラグイン。 | — | 2026-12-27 |
| [GakuSMM](https://github.com/yunjiansky-a11y/GakuSMM) | GakuLoader ベースのシーンモデル管理プラグイン。シーンオブジェクトの分類スキャン、検索、非表示／復元、画面ドラッグ選択に対応。（要 `GakuLoader`） | — | 2026-12-05 |
| [GakuSRM](https://github.com/yunjiansky-a11y/GakuSRM) | `GakuSMM` の後継アップグレード版シーンリソース管理プラグイン。317 種類のゲーム内 SE 試聴と、`GakuMotion` 再生時間に連動する SE タイムラインを追加。（要 `GakuLoader`） | — | 2026-12-05 |

### モデル・衣装・オフライン制作ツール

| プロジェクト | 位置づけ・関係性 | 詳細 | 最終更新日 |
| :--- | :--- | :--- | :--- |
| [GakumasMI](https://github.com/chihya72/gakumas-modding) | 衣装や髪型などの AssetBundle を制作する Blender ベースのビジュアル MOD 制作パイプライン。モデル整理、ボーンマッピング、エクスポートツールチェーンを提供。 | — | 2026-09-10 |
| [Gakumas-PMX-Export](https://github.com/mr-quinn33/Gakumas-PMX-Export) | 学マスキャラクターおよびゲーム内モデルを `.pmx` ファイルとしてエクスポートする Unity プロジェクト。 | — | 2025-08-03 |
| [GakuenMME](https://github.com/croakfang/GakuenMME) | MikuMikuDance 向けの『学園アイドルマスター』風 HLSL シェーダー。 | — | 2026-03-12 |
| [Gakumas Photo Studio](https://github.com/JayAlbertZhao/gakumas-photo-studio) | Unity / Tuanjie ベースのキャラクターアニメーション・シーンレンダリングツールライブラリ（UPM パッケージ `Gakumas.Toolkit`）およびプレビューアプリ。 | — | 2026-09-27 |
| [Gakumas Player](https://github.com/a1415102876-alt/Gakumas-Player) | ブラウザ上で動作する WebGL 3D ストーリープレイヤー。Beat スクリプト演出、ビジュアル編集、キャラクターモーション／表情駆動に対応。 | — | 2026-12-08 |
| [gakumas-core](https://github.com/AL-1Skiedo/gakumas-core) | 独立オープンソース（AGPL-3.0）の Unity 6 URP ライブ演出一括変換パイプライン。平文 UnityFS ライブ資産（Timeline・キャラ物理揺れ・照明・カメラ・VFX）をオフライン抽出して独立 Unity プロジェクトへ再構築。（独立上流、`GakuLoader` 不要） | — | 2026-12-19 |

### 画質・表示・ローカライズ

| プロジェクト | 位置づけ・関係性 | 詳細 | 最終更新日 |
| :--- | :--- | :--- | :--- |
| [gkms-localify-dmm](https://git.chinosk6.cn/chinosk/gkms-localify-dmm) / [GakuLoader プラグイン版 (hosted)](https://gitee.com/Abstergo_Ezios/gkms-localify-dmm) | PC DMM ローカライズ＆機能強化 MOD（スタンドアロン上流およびテキスト／テクスチャ置換・複数プラグイン共存・サービス公開に対応したリファクタリング版 `GakuLoader` プラグインブランチを含む）。 | — | 2026-12-01 |
| [Gakumas Localify 公式プラグイン集](https://github.com/chihya72/gkms-localify-dmm-RE-official-plugins) | `Gakumas Localify RE` 公式 14 プラグインのソースコードとフィード（中国語テキスト／テクスチャ翻訳、フレームレート、画質、ウィンドウ、物理、カメラ、ライブ解放等）。（要 `Gakumas Localify RE`） | — | 2026-11-29 |
| [Gakumas Localify RE pm 個人プラグイン集](https://github.com/chihya72/gkms-localify-dmm-RE-plugins-pm) | `pm` が保守する RE オープンソースプラグインフィード。DLSS 5 ニューラルレンダリング実験版（`pm.dlss5`）やゲーム内写真置換（`pm.photoswap`）を含む。（要 `Gakumas Localify RE`） | — | 2026-11-24 |
| [GkmSuite](https://github.com/yumiaomaio/GkmSuite) | PC 版横画面対応＆高画質化プラグイン（`winmm.dll` インジェクション、録画サブシステム搭載）。 | — | 2026-12-05 |
| [GakuFSR4](https://github.com/otokuso/GakuFSR4) | GakuLoader ベースの実験的 AMD FSR 4 超解像＆フレーム生成プラグイン。DX11 描画情報を DX12 へブリッジしてアップスケール・フレーム補間を実行。（要 `GakuLoader`） | — | 2026-11-20 |
| [GakuMas-TL](https://github.com/ImaterialC/GakuMas-TL) | PC DMM版向けのテクスチャ翻訳アセットリポジトリ。 | — | 2025-03-20 |
| [gakumas-translator](https://github.com/Samuei2000/gakumas-translator) | `gakumas.exe` 向けの非侵襲リアルタイム日→中オーバーレイ翻訳ツール。ローカル Ollama、DeepSeek、OpenRouter に対応。 | — | 2026-11-22 |

### VR・没入体験

| プロジェクト | 位置づけ・関係性 | 詳細 | 最終更新日 |
| :--- | :--- | :--- | :--- |
| [gakumas-VRify](https://github.com/KagaminTheMirror/gakumas-VRify) / [crested-ezios Plugin Fork](https://github.com/crested-ezios/gakumas-VRify) | `gkms-localify-dmm` から派生した非公式 VR MOD（スタンドアロンプロキシ版および `GakuLoader` プラグイン統合フォークを含む）。（`gkms-localify-dmm` より派生） | — | 2026-12-01 |
| [Gakumas VR](https://github.com/deadpixel134/gakumas-vr) | PC DMM版向けの Meta Quest / OpenXR VR MOD。対応する 3D シーンをステレオ VR ビューで描画し、2D UI を空間パネルとして表示。 | — | 2026-11-19 |

### 展開・復号・リバースエンジニアリングツール

| プロジェクト | 位置づけ・関係性 | 詳細 | 最終更新日 |
| :--- | :--- | :--- | :--- |
| [Gakuen-idolmaster-ab-decrypt](https://github.com/nijinekoyo/Gakuen-idolmaster-ab-decrypt) | 『学園アイドルマスター』AssetBundle ファイル復号ツール（Python）。 | — | 2024-05-27 |
| [GkmasObjectManager](https://github.com/AllenHeartcore/GkmasObjectManager) | Python ベースのアセットライブラリ CLI/GUI ツール。マニフェスト復号・エクスポート、AssetBundle 難読化解除、テクスチャ／音声／動画形式変換に対応。 | — | 2026-12-08 |
| [GakumasAssetExplorer](https://github.com/shun-god/GakumasAssetExplorer) | アセット閲覧・取得およびキャラクターボイス／セリフ一括エクスポートツール。（`GkmasObjectManager` より派生） | — | 2026-12-05 |
| [HatsuboshiToolkit](https://github.com/DreamGallery/HatsuboshiToolkit) | 学マスゲームアセット取得・展開ツールセット（Python）。 | — | 2026-11-16 |
| [Gakumas_Resource_Indexer](https://github.com/branch2026/Gakumas_Resource_Indexer) | DMM版の `octocacheevai` マニフェストを読み取り、`gakumas-resource-index.json` をオフライン出力するリソースインデックスツール。 | — | 2026-11-29 |
| [gakumas-music-extractor](https://github.com/Graynish-50124/gakumas-music-extractor) | 『学園アイドルマスター』PC版のオフラインデータから楽曲アセットを検索・抽出する Windows GUI ツール。 | — | 2026-10-21 |
| [gkmas-delta](https://github.com/Hoshisaki-Kyogiri/gkmas-delta) | 『学園アイドルマスター』アセット差分更新ツール（Python）。 | — | 2026-11-14 |
| [gkms-meta-dec](https://github.com/chinosk6/gkms-meta-dec) | ゲームメタデータ復号ツール。 | — | 2025-04-26 |
| [campus-meta](https://github.com/vilebbit/campus-meta) | `global-metadata` 自動難読化解除ツール（C）。 | — | 2026-07-29 |
| [Gakumas_mod](https://github.com/dhlrunner/Gakumas_mod) | PC DMM版向けリバースエンジニアリング補助ツール。IL2CPP / 保護された `GameAssembly.dll` のダンプおよび Unity 関数フックデバッグに対応。 | — | 2025-03-19 |

### ランチャー・システム周辺ツール

| プロジェクト | 位置づけ・関係性 | 詳細 | 最終更新日 |
| :--- | :--- | :--- | :--- |
| [Gakumas_Launcher](https://github.com/a4nqi3n/Gakumas_Launcher) | DMM クライアントを経由せず『学園アイドルマスター』PC版を直接起動する軽量ランチャー。 | — | 2025-12-13 |
| [gakumas-launcher](https://github.com/i0rph/gakumas-launcher) | DMM Game Player や VPN なしで DMM版ゲームを起動できる Windows ランチャー。 | — | 2026-11-13 |
| [GKMSLauncher](https://github.com/DragonheartLX/GKMSLauncher) | Slint ベースの PC版ランチャー。DMM 起動引数を読み取ってゲームを起動し、プラグイン設定と更新を管理。 | — | 2026-11-29 |
| [gakumas-fast-launcher](https://github.com/iwaDev3/gakumas-fast-launcher) | Pure Rust 製の軽量 DMM ランチャー。プロキシ経由で地域制限をバイパスしてゲームを起動可能。 | — | 2026-12-07 |
| [gakumas-proton](https://github.com/0nikod/gakumas-proton) | Linux / Proton 環境で『学園アイドルマスター』PC版を動作させる互換構成ガイド／セットアップ。 | — | 2026-12-07 |
| [gakumas-rich-presence](https://github.com/konattsu/gakumas-rich-presence) | Windows 向け非公式 Discord Rich Presence ステータス同期デーモン。 | — | 2026-06-28 |
| [Gakumas-RPC-DMM](https://github.com/sino87/Gakumas-RPC-DMM) | 『学園アイドルマスター』DMM版向けのリアルタイム Discord Rich Presence ステータス表示ツール。 | — | 2026-12-03 |

### 自動化・補助スクリプト

| プロジェクト | 位置づけ・関係性 | 詳細 | 最終更新日 |
| :--- | :--- | :--- | :--- |
| [MaaGakumasu](https://github.com/SuperWaterGod/MaaGakumasu) | MaaFramework ベースの自動化アシスタント。デイリー消化、プロデュース、アイドルへの道に対応（PC DMM版・エミュレータ両対応）。 | — | 2026-12-08 |
| [Gakumas_Helper](https://github.com/Kirinigh/Gakumas_Helper) | Windows DMM PC版向けに検証・最適化されたデイリー、プロデュース、アリーナ勝率ベースの対戦相手選択補助スクリプト。（`MaaGakumasu` より派生） | — | 2026-12-10 |
| [kotones-auto-assistant (kaa)](https://github.com/XcantloadX/kotones-auto-assistant) | デイリー・プロデュース自動スクリプト。PC DMM版とエミュレータの両方に対応。 | — | 2026-12-08 |
| [gakumas-assistant](https://github.com/skyfsj/gakumas-assistant) | YOLO と OCR を用いた自動化補助ツール。Windows PC / DMM モードおよび DMMPlayer なしでの起動に対応。 | — | 2026-05-27 |
| [hiro-gakumas-hero](https://github.com/matto49/hiro-gakumas-hero) | 大規模言語モデルによる画像認識と判断を用いた自動カードプレイ／プロデュースフレームワーク（Windows DMM版対応）。 | — | 2026-12-09 |
| [gakumas-rehearsal-automation](https://github.com/Taka499/gakumas-rehearsal-automation) | DMM版『学園アイドルマスター』向けのアリーナ演習バックグラウンド自動撮影ツール。 | — | 2026-09-24 |
| [MaaGakumas](https://github.com/KiraKasumi/MaaGakumas) | MaaFramework（Windows Win32 コントローラ）ベースの自動化モジュール。GakumasBench 向けに LLM 強化学習およびベンチマーク環境との連携を提供。 | — | 2026-11-25 |
| [GakuAutoTools](https://github.com/crested-ezios/GakuAutoTools) | GakuLoader ABI v1 ベースのバックグラウンド自動化、仮想入力、UI 検査、動的 stdio MCP サーバー、および宣言的フローランナー。（要 `GakuLoader`） | — | 2026-12-09 |
| [GakuDebugger](https://github.com/54yq/GakuDebugger) | MCP 経由で Unity のシーン内オブジェクトを調べ、キャラクターのボーンとカメラの動きを継続的に記録し、D3D11 の描画コールを解析するツール。（要 `GakuLoader`、`GakuAutoTools`） | — | 2027-01-02 |
| [ghl-maa-bridge](https://github.com/yzhouwang/ghl-maa-bridge) | GHL（Gakumas Headless Lab）の戦略・意思決定器を `MaaGakumasu` へリアルタイム橋渡しする通信・デッキ台帳ツール。（`MaaGakumasu` と併用） | — | 2026-11-29 |
| [Gakumancy](https://github.com/minase-chihiro/gakumancy) | 『学園アイドルマスター』DMM PC版向けデスクトップアシスタント。ワンクリックデイリー、自動プロデュース、研修、アイドルへの道機能を提供。 | — | 2026-12-09 |
| [Gakumas-State](https://github.com/sino87/Gakumas-State) | 『学園アイドルマスター』DMM版の現在画面やプレイ状態を読み取るための C# 開発ライブラリ。 | — | 2026-12-03 |
| [gakumas-pilot](https://github.com/huochai67/gakumas-pilot) | DMM版向けのゼロ LLM 高速自動化ツール（Rust シングルコア + Tauri 2 GUI + Lua 5.4 ホットリロード + BepInEx 6 ブリッジプラグイン）。 | — | 2026-12-10 |

---

## 今後の開拓・補完が待たれる領域

以下の領域では現在まだ独立した公開プロジェクトや包括的なエコシステムツールが不足しており、関連プロジェクト、実験的プロトタイプ、研究リポジトリのコミュニティ投稿を歓迎します：

- **ゲーム内ノンリニア演出オーケストレーション**：ゲーム内のモーション／カメラ API とリアルタイム連携するマルチトラックタイムラインシーケンサーおよびディレクターツール。

---

## 掲載申請・メンテナンスガイド

### 掲載・集約の原則
- **同一ルーツの活発な Fork の集約表示**：共通の技術的起源と近いプロダクト定位を持ち、活発に保守・機能拡張・互換対応されている Fork は、原則として同一項目の「プロジェクト」列に並記します（例：`[メインリポジトリ](...) / [xxx Fork](...)`）。
- **独立派生プロジェクトの個別掲載**：独立したプロダクト定位を確立した派生プロジェクト（他プロジェクトをベースに全面再構築された新方向や独立ツールチェーン等）は、別項目として単独掲載し「位置づけ・関係性」に出典を明記できます。
- **最終更新日の基準**：「最終更新日」は、当該項目の「プロジェクト」列に掲載されているすべてのリポジトリ（メインリポジトリおよび並記 Fork を含む）の全ブランチにおける直近の有効コミット日付を採用します。

### 項目の追加・修正方法
[Pull Request](https://github.com/Gaku-Mod-Tools/Mod-Directory/pulls) を直接送信して本ファイルを編集（必要に応じて `projects/` 配下に詳細ページを追加）するか、[Issues](https://github.com/Gaku-Mod-Tools/Mod-Directory/issues) 経由でリポジトリ URL をお知らせください。新規プロジェクトを申請する際は、以下の情報を含めてください：

1. **プロジェクト名と公開リポジトリ URL**
2. **一言での位置づけ**（主な機能と解決する課題の概要）
3. **所属カテゴリ**（ローダー・プラグイン基盤・インフラ、撮影・ステージ・演出など）
4. **プロジェクト関係性**（独立した上流か、既存プロジェクトからの Fork / 派生 / 移植か）
5. **主な前提依存**（`GakuLoader` や特定のランタイムが必要かなど）

### 推奨リポジトリタグ（GitHub Topics）
プロジェクトを GitHub でホストしている場合、他の開発者が見つけやすいようリポジトリ設定に以下のトピックを追加することを推奨します：

`gakumas` · `gakumas-mod` · `gakumas-plugin` · `gaku-mod-tools`

### 掲載ガイドライン（禁止事項）
- 本リポジトリでは公開ツールおよびコードへのリンクのみをインデックスします。**Issue、PR、またはリポジトリ内にゲーム本体のバイナリファイル、展開済みの商用美術・音声アセット、および個人トークンやアカウント情報を含む未マスキングログをアップロードすることは厳禁です。**
- ディレクトリの保守は人手によるレビューを中心に行い、プロジェクト情報が正確で対象リポジトリの実態と一致していることを確認します。
