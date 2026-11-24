# cHiDeScaler-Neo Wiki

[English](Home) | [日本語](ja-Home)

**cHiDeScaler-Neo** は、Windows上のアプリケーションウィンドウをリアルタイムにキャプチャし、AIアップスケーリング、フレーム補間を含む GLSL / ONNX 映像処理を適用するポータブルアプリケーションです。

## ドキュメント

### はじめに
- [導入と基本操作](ja-Getting-Started)
- [画面と操作項目](ja-Interface-and-Controls)
- [フィルターとプリセット](ja-Filters-and-Presets)

### 映像処理
- [アップスケーリング](ja-Upscaling)
- [フレーム補間](ja-Frame-Interpolation)
- [アスペクト比補正とクロップ](ja-Aspect-Ratio-and-Crop)
- [CRT Beam Simulator-Neo](ja-CRT-Beam-Simulator)
- [Retro Crisis GDV-NTSC の導入](ja-Retro-Crisis-GDV-NTSC)
- [カスタムフィルターの追加](ja-Adding-Custom-Filters)

### バックエンドとパフォーマンス
- [ONNXバックエンドと追加パック](ja-ONNX-Backends)
- [GPU選択と Vulkan](ja-GPU-Selection-and-Vulkan)
- [軽量化・パフォーマンス調整](ja-Performance-Tips)

### ヘルプ
- [トラブルシューティング](ja-Troubleshooting)
- [FAQ](ja-FAQ)
- [既知の制限](ja-Known-Limitations)
- [ソースからビルド](ja-Build-from-Source)
- [クレジットとライセンス](ja-Credits-and-Licenses)

## 主な機能

- Windows Graphics Capture（WGC）
- GLSL / ONNX フィルターチェーンとプリセット
- ONNXモデル / mpv互換GLSLシェーダーの追加
- NeoRTX / NeoAMD / NeoARC オプションバックエンド
- DirectML ONNXバックエンド
- GeForce RTX 20 / 30 / 40 / 50シリーズ向けオプションTensorRTバックエンド
- RIFE / DRBA フレーム補間（最大x15、x2.5にも対応）
- FPS上限 / 重複フレーム削減
- 描画安定化 / VSync / キャプチャ解像度設定
- 使用GPUの選択
- アスペクト比補正 / クロップ
- 多言語GUI / ポータブル設定
- CRT Beam Simulator-Neo を標準内蔵

> **HDRについて:** cHiDeScaler-Neo は現在、SDR映像の処理・出力を前提としています。通常の処理モードとしてHDRには対応していません。

## プロジェクト

- [GitHubリポジトリ](https://github.com/animeojisan/cHiDeScaler-Neo)
- [Releases](https://github.com/animeojisan/cHiDeScaler-Neo/releases)
- [Issues](https://github.com/animeojisan/cHiDeScaler-Neo/issues)

このWikiは、小規模なバージョンアップ後もできるだけそのまま利用できる内容にしています。使用中のバージョンで操作項目や挙動が異なる場合は、リリースノートも確認してください。
