# ダウンロード早見表

[English](Download-Guide) | [日本語](ja-Home)

> **Neoは本体（`cHiDeScaler-Neo-vX.Y.Z.zip`）だけで動きます。**
> どのGPUでも、本体をダウンロードして展開するだけで、AIアップスケーリング・ノイズ除去・フレーム補間などの主な機能を使えます（DirectML）。

[Releases](https://github.com/animeojisan/cHiDeScaler-Neo/releases) の **Assets** には多くのZIPが並んでいますが、本体以外はすべて **任意** です。パックは「もっと速くしたい」ときに、GPUに合うものを後から1つ足すだけで構いません。まずは本体だけで試してください。

---

## 1. まず自分のGPUを確認する

タスクマネージャー（`Ctrl`＋`Shift`＋`Esc`）→「パフォーマンス」→「GPU」を開くと、右上にGPU名が表示されます。

---

## 2. GPU別：速くしたいときに足すパック

| お使いのGPU | 必須 | もっと速くしたいとき（任意） | 置き場所 |
|---|---|---|---|
| **GeForce RTX 30 / 40 / 50** | 本体 | `NeoRTX-Backend-Pack.zip` | `backends\neortx\` |
| **Radeon RX 9000**（RX 9060 / 9070 など、RDNA 4） | 本体 | `NeoAMD-Backend-Pack.zip` | `backends\neoamd\` |
| **Intel Arc A / B**（A750 / A770 / B570 / B580 など） | 本体 | `NeoArc-Backend-Pack.zip` | `backends\neoarc\` |
| **GeForce RTX 20** | 本体 | TensorRT（Part1・Part2 の2つ） | `backends\tensorrt\` |
| GeForce GTX、Radeon RX 7000以前、内蔵GPU など | 本体 | なし（DirectMLで動作） | — |

- **本体** ＝ `cHiDeScaler-Neo-vX.Y.Z.zip`。どのGPUでもこれだけで動きます（DirectML）。
- `X.Y.Z` は版番号です。Releasesでいちばん上（最新）のものを選んでください。
- 専用パックで対応していないモデルは、自動でDirectMLに切り替わります。入れて困ることはありません。
- RTX 30 / 40 / 50 では、TensorRTよりNeoRTXのほうが高速です。両方入れる必要はありません。

---

## 3. 任意の追加パック

使いたい人だけ追加してください。GPU別のパックと併用できます。

| パック | 内容 | 対象 | 置き場所 |
|---|---|---|---|
| `MVUtensils-Backend-Pack.zip` | 時間軸ノイズ除去フィルター（MVUtensils-Neo） | すべてのPC | `backends\MVUtensils-Neo\`（フォルダごと） |
| `nvngx_dlssnr.zip` | DLSSNR（DLSS 5）、実験的 | GeForce RTX 50 | `backends\dlssnr\runtime\`（dllのみ） |
| TensorRT（Part1・Part2） | TensorRTバックエンド | GeForce RTX 20 / 30 / 40 / 50 | `backends\tensorrt\` |

---

## 4. ファイルの大きさの目安

版によって多少変わります。

| ファイル | 大きさ |
|---|---:|
| 本体 `cHiDeScaler-Neo-vX.Y.Z.zip` | 約80 MB |
| `NeoRTX-Backend-Pack.zip` | 約250 MB |
| `NeoAMD-Backend-Pack.zip` | 約225 MB |
| `NeoArc-Backend-Pack.zip` | 約80 MB |
| TensorRT Part1 ＋ Part2 | 約3.3 GB（2つ合計） |
| `nvngx_dlssnr.zip` | 約110 MB |
| `MVUtensils-Backend-Pack.zip` | 約10 MB |
| `cHiDeScaler-Neo-vX.Y.Z-source.zip` | ソースコード（使うだけなら不要） |

---

## 5. 置き方のコツ

- **NeoRTX / NeoAMD / NeoARC / TensorRT** は、展開してできたフォルダの **中身** を置き場所へコピーします。フォルダごと入れると1階層深くなり、認識されません。
- **MVUtensils** だけは、中の `MVUtensils-Neo` フォルダを **フォルダごと** `backends` に入れます。
- コピーしたらNeoを再起動し、Full表示でバックエンド（NeoRTX など）にチェックを入れます。

正しく入ったかの確認方法や詳しい説明は [ONNXバックエンドと追加パック](ja-ONNX-Backends) を、うまく動かないときは [トラブルシューティング](ja-Troubleshooting) を参照してください。
