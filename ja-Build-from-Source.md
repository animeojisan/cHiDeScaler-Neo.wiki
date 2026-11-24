# ソースからビルド

[English](Build-from-Source) | [日本語](ja-Home)

## 必要環境

- Windows 10 / 11（64-bit）
- `cargo` を含むRustツールチェーン
- MSVC互換Windowsビルドツール

リポジトリを取得：

```bash
git clone https://github.com/animeojisan/cHiDeScaler-Neo.git
cd cHiDeScaler-Neo
```

Releaseビルド：

```bash
cargo build --release --bin chidescaler-neo
```

ソースツリーには、シェーダー、モデル、プリセット、言語ファイル、バックエンド等の実行時ファイルも含まれます。ビルドしたEXE単体は、完全なポータブル配布物と同じではありません。

## バックエンド

標準DirectMLランタイムは `backends/` 以下にあります。

TensorRTはオプションで、別途 `backends/tensorrt/` パックを使用します。

## 開発時の注意

キャプチャ、描画、GPU選択、バックエンド切替、フレーム補間などを変更した場合、新機能だけでなく「その機能を使わない通常経路」も必ずテストしてください。リアルタイムパイプライン変更は、映像が正常に見えていても遅延や安定性へ影響する場合があります。

## DLSS Neural Rendering用ブリッジの再ビルド

公開ソースZIPを展開し、`BUILD_DLSSNR_BACKEND.bat` と同じ階層に `external/DLSS-main/` を置きます。このフォルダの直下にSDKの `include/` と `lib/` があることを確認してから、バッチを実行してください。ビルドは `backends/dlssnr/` にブリッジDLLと対応する `backend.json` を生成します。実行時に使う `nvngx_dlssnr.dll` の標準配置先は `backends/dlssnr/runtime/` です。
