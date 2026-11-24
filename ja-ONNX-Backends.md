# ONNXバックエンドと追加パック

[English](ONNX-Backends) | [日本語](ja-Home)

バックエンドは、AIフィルターやフレーム補間の計算を担当します。初めて使う場合は、本体に付属する **DirectML** でプリセットを試してください。処理が重い場合は、下の表でお使いのGPUに合う追加パックを選べます。

## 対応GPUと速度の目安

|バックエンド|公開パックの対応条件|DirectML比の目安¹|
|-|-|-|
|**NeoRTX**|NVIDIA CUDAの `sm_80`・`sm_86`・`sm_89`・`sm_120`。GeForceではRTX 30・40・50シリーズが対象。RTX 20シリーズはDirectMLまたは下記のTensorRTを選択|約3倍|
|**NeoAMD**|AMD RDNA 4の `gfx1200`・`gfx1201`。RX 9060 XT（`gfx1200`）で実測。公開パックには `gfx1201` 用コードも収録|約1.5～2倍|
|**NeoARC**|WindowsでIntel製かつGPU名に「Arc」を含むアダプターを選択。自動選択では候補のArcが1台であることが条件。複数ある場合は使用するGPUを明示する|約5倍|

¹ [本体README](https://github.com/animeojisan/cHiDeScaler-Neo#readme)に掲載された概要値です。3社を同じモデル・解像度で測ったランキングではありません。補間倍率、モデル、入力解像度、専用処理が使えるかによって差は変わります。

## 配置とモデル対応

本体のexeを基準に、使いたい**配布用パックの中身**を次のフォルダに展開してNeoを再起動します。

|配置先|GUIに候補が出ないときに確認するファイル|
|-|-|
|`backends/neortx/`|直下に `backend.json` と `neo_rtx_backend.dll`|
|`backends/neoamd/`|直下に `backend.json` と `neo_amd_backend.dll`|
|`backends/neoarc/`|配下に `runtime/openvino_c.dll`。NeoARCはこのファイルと選択GPUで判定|

NeoRTXはCUDA、NeoAMDはRDNA 4向けの専用処理を使います。どちらも対応するRIFE・DRBA・TemporalFixに専用経路があり、一般のONNXには本体のDirectML経路を利用します。NeoAMDは選択したGPUで利用できるHIP環境が必要です。パックはROCm 10系を先に確認し、利用できなければ7.2系を試します。NeoARCはIntel GPU向けのOpenVINOランタイムを同梱しています。

## 実測例の読み方

* **NeoRTX / RTX 5070 Ti** — NeoRIFE v1.6、1920×1080、連続する合成入力48組。x5／x15の順に、XSは **3.230／4.320 ms**、Sは **4.665／5.830 ms**、標準は **6.455／7.915 ms**。バックエンドが1組を処理する時間で、4試行の中央値を集計しています。
* **NeoAMD / RX 9060 XT** — NeoRIFE v1.6、1280×720、毎回異なる入力対を使った中央値。XSは **4.26 ms**（DirectML 15.78 ms）、Sは **5.52 ms**（19.22 ms）、標準は **6.69 ms**（28.13 ms）。同じGPU・同じモデルで比べた例です。
* **NeoARC** — 実再生の測定例では、720pのLite50、24fps入力・x10で、1組の計算は約 **13 ms**、表示は **210～225fps**（目標240fps）でした。この記録にはGPU型番の明記がなく、Arc全機種の性能を示す値ではありません。

自分の環境では、同じGPU・動画・プリセット・補間倍率でDirectMLと切り替えて比較してください。「統計」の表示fpsにはキャプチャやVSyncの待ち時間も影響します。

## DirectML

DirectMLは通常版Neoの標準ONNXバックエンドです。Windows上で幅広いGPU互換性を持たせるための標準経路です。

基本的にはまずDirectMLで動作確認してください。

## TensorRT

TensorRTは対応NVIDIA GeForce RTX GPU向けのオプションバックエンドです。

現在のNeoの設計対象：

* RTX 20シリーズ
* RTX 30シリーズ
* RTX 40シリーズ
* RTX 50シリーズ

通常配布版を小さくシンプルに保つため、TensorRTは別途追加するバックエンドパックとして扱います。

## TensorRTバックエンドパックの導入

TensorRTパックを展開し、パックの中身を `cHiDeScaler-Neo.exe` と同じ階層にある `backends/tensorrt/` フォルダに入れます。配置後、`backends/tensorrt/backend.json` があることを確認してください。

## エンジン生成

TensorRTエンジンは、使用するGPU、モデル、解像度、プロファイルの組み合わせに対してユーザーPC上で生成されます。そのため初回実行は時間がかかる場合があります。

あるGPUで生成したエンジンを別世代GPUへそのままコピーして使えるとは考えないでください。

## フォールバック

TensorRTで利用できないモデルは、使用中のNeoバージョンやモデル互換性に応じてDirectML経路を利用する場合があります。

## GeForce RTXでの選び方

互換性と手軽さを優先する場合は **DirectML**。

**GeForce RTX 30・40・50シリーズで速度を優先するなら、NeoRTXが第一候補です。** 専用処理に対応したモデルでは、TensorRTより高速に処理できます。RTX 20シリーズではDirectMLを使い、さらに高速化したい場合は同じプリセットでTensorRTと比較してください。

## DirectMLとTensorRTの実測比較（RTX 5070 Ti）

|フィルター|入力|DirectML|TensorRT|高速化|
|-|-:|-:|-:|-:|
|AnimeJaNai HD V3.1 Performance|854×480|約3.83 ms|約2.33 ms|**約1.64倍**|
|AnimeJaNai SD V1 beta34 Compact|640×480|約10.58 ms|約4.70 ms|**約2.25倍**|
|RIFE v4.22 Lite|1280×720|約28.21 ms|約12.36 ms|**約2.28倍**|



