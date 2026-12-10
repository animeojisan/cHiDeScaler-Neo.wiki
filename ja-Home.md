# cHiDeScaler-Neo Wiki

[English](Home) | [日本語](ja-Home)

![cHiDeScaler-Neo](images/hero.jpg)

**cHiDeScaler-Neo（Neo）** は、PC上のウィンドウをリアルタイムにキャプチャして、AIアップスケーリング・ノイズ除去・フレーム補間などをかけて表示するWindows用のポータブルアプリです。配信動画、動画プレーヤー、ゲーム、ノベルゲームなど、ウィンドウに映るものなら何でも高画質化できます。

インストールは不要です。ZIPを展開して `cHiDeScaler-Neo.exe` を起動するだけで使えます。

---

## はじめての方へ

| 手順 | 内容 | ページ |
|---|---|---|
| 1 | Releasesからダウンロードして展開・起動（どれを落とす？→ [ダウンロード早見表](ja-Download-Guide)） | [導入と基本操作](ja-Getting-Started) |
| 2 | 拡大したいウィンドウをクリック → プリセットを選んで「拡大」 | [導入と基本操作](ja-Getting-Started#基本の使い方) |
| 3 | 画質を上げる：キャプチャ解像度とプリセットを選ぶ | [アップスケーリング](ja-Upscaling) |
| 4 | もっと滑らかに：フレーム補間（NeoRIFE）とブースト | [フレーム補間](ja-Frame-Interpolation) |
| 5 | もっと速く：GPU専用のバックエンドを入れる | [ONNXバックエンドと追加パック](ja-ONNX-Backends) |

> 画質を大きく左右するのは **キャプチャ解像度** です。フィルター選びの前に [アップスケーリング](ja-Upscaling#キャプチャ解像度が画質を決める) を一読しておくと、失敗が少なくなります。

---

## ドキュメント

### はじめに
- [導入と基本操作](ja-Getting-Started) — ダウンロード、起動、最初の拡大、アップデート
- [ダウンロード早見表](ja-Download-Guide) — GPU別に必要なZIPがひと目でわかる
- [画面と操作項目](ja-Interface-and-Controls) — GUIの全項目、操作パネル、統計、ショートカット
- [言語ファイルを追加する](ja-Custom-Languages)

### 画質を上げる
- [フィルターとプリセット](ja-Filters-and-Presets) — 標準プリセット一覧、プリセットの作り方
- [内蔵ONNXフィルター](ja-Built-in-ONNX-Filters) — AnimeJaNai、cHiDeNoise、S-VideoNeo、ToHeart 35mm、NeoRIFE など
- [内蔵GLSLフィルター](ja-Built-in-GLSL-Filters) — Anime4K、FSRCNNX、シャープ、デインターレース、Pixel-Perfect など
- [アップスケーリング](ja-Upscaling) — キャプチャ解像度、4Kモニターでの注意、実践例
- [フレーム補間](ja-Frame-Interpolation) — NeoRIFE、DRBA、ブースト、出力fps
- [アスペクト比補正とクロップ](ja-Aspect-Ratio-and-Crop)
- [カスタムフィルターの追加](ja-Adding-Custom-Filters) — ONNX / mpv互換GLSL / `.slangp`
- [CRT Beam Simulator-Neo](ja-CRT-Beam-Simulator)
- [Retro Crisis GDV-NTSC の導入](ja-Retro-Crisis-GDV-NTSC)

### 速度と安定性
- [ONNXバックエンドと追加パック](ja-ONNX-Backends) — NeoRTX / NeoAMD / NeoARC / TensorRT / DirectML / MVUtensils-Neo / DLSSNR
- [GPU選択と Vulkan](ja-GPU-Selection-and-Vulkan)
- [軽量化・パフォーマンス調整](ja-Performance-Tips)

### ヘルプ
- [トラブルシューティング](ja-Troubleshooting)
- [FAQ](ja-FAQ)
- [既知の制限](ja-Known-Limitations)
- [ソースからビルド](ja-Build-from-Source)
- [クレジットとライセンス](ja-Credits-and-Licenses)

---

## 主な機能

**キャプチャと表示**
- Windows Graphics Capture（WGC）でウィンドウを取り込み、全画面またはウィンドウで拡大表示
- キャプチャ解像度の指定、アスペクト比補正、クロップ（プリセットに保存可能）
- 拡大中も元のウィンドウをそのままマウス操作できる

**フィルター**
- GLSL / ONNX を自由な順番で重ねられるフィルターチェーンとプリセット
- AnimeJaNai、Anime4K、FSRCNNX、cHiDeNoise、S-VideoNeo、ToHeart 35mm、TemporalFix などを標準同梱
- ONNXモデル、mpv互換GLSL、Libretro / RetroArch の `.slangp` を追加可能
- CRT Beam Simulator-Neo を標準内蔵

**フレーム補間**
- NeoRIFE（標準 / S / XS / 1.0）と DRBA。x2・x2.5・x3〜x15
- 「ブースト」で高倍率の補間を大幅に高速化

**バックエンド**
- 標準：DirectML（どのGPUでも動作）
- 追加パック：**NeoRTX**（GeForce RTX 30/40/50）、**NeoAMD**（Radeon RX 9000）、**NeoARC**（Intel Arc A/B）、TensorRT
- 追加フィルター：MVUtensils-Neo（時間軸ノイズ除去）、DLSSNR（RTX 50向け・実験的）

**その他**
- FPS上限、重複削減、描画安定化、VSync、負荷検知
- Mini / Basic / Full の3段階GUI、9か国語に対応、ポータブル設定

> **HDRについて：** Neo は SDR映像の処理・出力を前提としています。HDRの映像は「HDR白飛び防止」でSDRに変換して扱います。

---

## リンク

- [GitHubリポジトリ](https://github.com/animeojisan/cHiDeScaler-Neo)
- [Releases（最新版のダウンロード）](https://github.com/animeojisan/cHiDeScaler-Neo/releases)
- [Issues](https://github.com/animeojisan/cHiDeScaler-Neo/issues) / [Discussions](https://github.com/animeojisan/cHiDeScaler-Neo/discussions)
- [作者のブログ（HD DVDでゴーゴー）](https://hddvddegogo.livedoor.blog/)

このWikiは v1.0.0 時点の内容です。小規模な更新ではそのまま使えるように書いていますが、お使いの版で項目や挙動が違う場合はリリースノートも確認してください。
