# ONNXバックエンドと追加パック

[English](ONNX-Backends) | [日本語](ja-Home)

**バックエンド** は、ONNXフィルター（AIアップスケーリングやフレーム補間）の計算を担当する部分です。Neoは標準の **DirectML** に加えて、GPUごとに専用に作り込んだ3つのバックエンドを用意しています。

![NeoRTX / NeoAMD / NeoARC](images/backends-cards.png)

---

## DirectML と専用バックエンドの違い

| | DirectML（標準） | NeoRTX / NeoAMD / NeoARC（追加パック） |
|---|---|---|
| 対応GPU | どのGPUでも動く、Windows標準の仕組み | それぞれのGPU専用 |
| 導入 | 本体に同梱。何もしなくても動作 | Releasesから追加パックをダウンロードして配置 |
| 速度 | 基準 | 対応モデルで数倍速い |
| 対応していないモデル | — | **自動でDirectMLに切り替わる** ので、そのまま使える |

初めて使う場合は、まず本体だけ（DirectML）でプリセットを試してください。重いと感じたら、GPUに合う追加パックを入れます。

---

## どれを入れればいい？

| お使いのGPU | おすすめ | DirectMLと比べた速さの目安¹ |
|---|---|---|
| **GeForce RTX 30 / 40 / 50** | **NeoRTX** | 約3倍 |
| **Radeon RX 9000（RDNA 4）** | **NeoAMD** | 約1.5〜2倍 |
| **Intel Arc A / B** | **NeoARC** | 約5倍² |
| GeForce RTX 20 | DirectML、または TensorRT | TensorRTはモデルにより約1.6〜2.3倍 |
| その他のGPU・iGPU | DirectML | — |

¹ 本体READMEに掲載している概要値です。モデル、入力解像度、補間倍率によって差は変わります。3社を同じ条件で比べたランキングではありません。

² Intel Arc はDirectMLとの相性が悪く、もともと処理がかなり遅いGPUです。NeoARCを使うとArc本来の速さが出るようになるので、倍率が大きくなっています。**ArcがRTXより速いという意味ではありません。**

---

## 導入方法（NeoRTX / NeoAMD / NeoARC 共通）

1. [Releases](https://github.com/animeojisan/cHiDeScaler-Neo/releases) を開き、**Assets** からお使いのGPUに合う `...-Backend-Pack.zip` をダウンロードします。
2. ZIPを右クリック →「すべて展開」します。
3. 展開してできたフォルダを開き、**中身をすべて選択してコピー** します。
4. Neoの `backends` フォルダの中にある、対応するフォルダへ貼り付けます。

| パック | 貼り付け先 | 正しく入ったときに直下にあるもの |
|---|---|---|
| NeoRTX-Backend-Pack | `backends\neortx\` | `backend.json`、`neo_rtx_backend.dll`、`models` フォルダ |
| NeoAMD-Backend-Pack | `backends\neoamd\` | `backend.json`、`neo_amd_backend.dll`、`models` フォルダ |
| NeoArc-Backend-Pack | `backends\neoarc\` | `runtime` フォルダ（中に `openvino_c.dll`） |

> **フォルダごと入れると認識されません。** `backends\neortx\NeoRTX-Backend-Pack\...` のように1階層深くならないよう、中身を直接入れてください。

5. Neoを再起動し、Full表示で **NeoRTX**（または NeoAMD / NeoARC）に **チェック** を入れます。チェックを入れると、すぐに専用バックエンドでの処理に切り替わります。

### 効果を確かめる

「統計」をオンにして、ONNXフィルターの処理時間を比べてください。作者環境（RTX搭載PC）での例です。

| フィルター | DirectML | NeoRTX |
|---|---:|---:|
| TemporalFix | 12.9 ms | **3.3 ms** |
| ToHeart 35mm | 16.4 ms | **3.3 ms** |
| 全体（総処理） | 29 ms・遅延1フレーム | **11 ms・遅延0フレーム** |

フィルター単体で約4〜5倍。浮いた時間で、重いフィルターや高倍率の補間にも挑戦できます。

---

## NeoRTX（GeForce RTX 30 / 40 / 50）

- NVIDIA CUDA の `sm_80`・`sm_86`・`sm_89`・`sm_120` 向けに作られた専用処理です。GeForceでは RTX 30・40・50 シリーズが対象です。
- 対応する RIFE（NeoRIFE）・DRBA・TemporalFix と主なアップスケーリングモデルに専用経路があります。それ以外のONNXは本体の DirectML で処理します。
- 高倍率のブースト、場面転換の検出に対応しています。
- RTX 30・40・50 シリーズで速度を優先するなら第一候補です。対応モデルでは TensorRT より高速です。

**実測例（RTX 5070 Ti・NeoRIFE v1.6・1920×1080）**：1組の処理時間は、x5／x15の順に、XS **3.230／4.320 ms**、S **4.665／5.830 ms**、標準 **6.455／7.915 ms**（4試行の中央値）。

## NeoAMD（Radeon RX 9000 / RDNA 4）

- AMD RDNA 4 の `gfx1200`・`gfx1201` 向けの専用処理です。RX 9060 XT（`gfx1200`）で実測しています。
- 選択したGPUで使えるHIP環境が必要です。パックはまず ROCm 10 系を試し、使えなければ 7.2 系を自動で試します。どちらも使えない場合は DirectML のまま動きます。
- 互換パックと対応GPUが見つかった場合だけ、GUIに **NeoAMD** が表示されます。

**実測例（RX 9060 XT・NeoRIFE v1.6・1280×720）**：XS **4.26 ms**（DirectML 15.78 ms）、S **5.52 ms**（19.22 ms）、標準 **6.69 ms**（28.13 ms）。

## NeoARC（Intel Arc A / B）

- Intel GPU 向けの OpenVINO ランタイムを同梱した専用処理です。
- GPU名に「Arc」を含むIntel製のアダプターで使えます。GPU選択が「自動」の場合は、候補のArcが1台であることが条件です。複数ある場合は使うGPUを明示的に選んでください。
- 未対応のモデルや失敗したときは DirectML に戻ります。

**実測例**：720pのNeoRIFE XS、24fps入力・x10で、1組の計算は約 **13 ms**、表示は **210〜225fps**（目標240fps）。

---

## TensorRT（GeForce RTX 20 / 30 / 40 / 50）

TensorRT は、対応する NVIDIA GeForce RTX GPU 向けのオプションバックエンドです。本体を小さく保つため、別配布のパックになっています。

1. `Neo-TensorRT-Backend-Pack-...-Part1-of-2.zip` と `Part2-of-2.zip` をダウンロードして展開します。
2. パックの中身を `backends\tensorrt\` に入れます。`backends\tensorrt\backend.json` があることを確認してください。
3. Neoを再起動し、Full表示で **TensorRT** にチェックを入れます。

- TensorRTのエンジンは、使うGPU・モデル・解像度の組み合わせごとにユーザーのPC上で作られます。**初回は時間がかかります。**
- 別の世代のGPUで作ったエンジンをコピーして使うことはできません。
- TensorRTで使えないモデルは DirectML で処理されます。
- TensorRT使用中は、クロップの数値をDirectMLで調整してからプリセットに保存してください。

**DirectML と TensorRT の比較（RTX 5070 Ti）**

| フィルター | 入力 | DirectML | TensorRT | 高速化 |
|---|---:|---:|---:|---:|
| AnimeJaNai HD V3.1 Performance | 854×480 | 約3.83 ms | 約2.33 ms | **約1.64倍** |
| AnimeJaNai SD V1 beta34 Compact | 640×480 | 約10.58 ms | 約4.70 ms | **約2.25倍** |
| RIFE v4.22 Lite | 1280×720 | 約28.21 ms | 約12.36 ms | **約2.28倍** |

RTX 30・40・50 シリーズでは、まず NeoRTX を試してください。RTX 20 シリーズでさらに速くしたい場合に、同じプリセットで TensorRT と比べてみてください。

---

## 追加フィルターのパック

バックエンドとは別に、フィルターを追加するオプションパックもあります。

### MVUtensils-Neo（時間軸ノイズ除去）

モーションベクトルを使って前後のフレームを参照し、ノイズを減らす時間軸ノイズ除去（MDegrain系）のフィルターです。

1. `MVUtensils-Backend-Pack.zip` を展開し、中の **`MVUtensils-Neo` フォルダ** を `backends\MVUtensils-Neo\` として配置します。
2. 検査に合格すると、「＋ フィルター追加」の一覧に **MVUtensils-Neo** が表示されます。ほかのフィルターと同じように追加・並べ替え・オン/オフ・プリセット保存ができます。

- 既定値は radius=4、ブロック 16x16、オーバーラップ 8x8、pel=2、8-bit。radius は 1〜25 で、増やすほど遅延・CPU負荷・メモリ使用量が増えます。
- Python のインストール、PATH の変更、レジストリの変更は不要です。

### DLSSNR（RTX 50 向け・実験的）

NVIDIA DLSS Neural Rendering（DLSS 5）を使った実験的な画像処理です。対応する RTX 50 シリーズ向けで、フレーム補間の前に適用されます。

- 別配布のパックが必要です。NVIDIAのDLSSNRランタイムDLLはNeoに同梱していません。
- GUIの **DLSSNR** にチェックを入れて使います。✎ ボタンで強度などを調整でき、調整値は「保存」で記録できます。
- 通常のプリセットには DLSSNR のオン・オフは保存されません。使うときは手動で有効にしてください。
- 通常の DirectML / TensorRT / NeoAMD / GLSL / キャプチャの動作に、NVIDIA DLSS/NGX のファイルは不要です。

---

## うまく動かないとき

| 症状 | 確認すること |
|---|---|
| GUIに NeoRTX / NeoAMD / NeoARC が表示されない | パックの中身が `backends\neortx\` などの **直下** にあるか（フォルダごと入れていないか）。対応GPUか。Neoを再起動したか |
| チェックを入れても速くならない | 「統計」で各フィルターの行を確認。対応していないモデルは DirectML で処理されます |
| NeoAMD が使えない | RDNA 4（RX 9000）か。GPUドライバーが最新か |
| NeoARC が選べない | GPU選択で Arc を明示的に選ぶ（複数GPUのPC） |
| TensorRT が表示されない・使えない | `backends\tensorrt\backend.json` があるか。原因は `cHiDeScaler-Neo.log` に記録されます |

詳しくは [トラブルシューティング](ja-Troubleshooting) も参照してください。
