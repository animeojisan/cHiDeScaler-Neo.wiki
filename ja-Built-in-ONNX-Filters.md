# 内蔵ONNXフィルター

[English](Built-in-ONNX-Filters) | [日本語](ja-Home)

このページは標準同梱されているONNXモデルを用途別にまとめたものです。

ONNXは主にAIアップスケーリング、映像復元、時間軸安定化、フレーム補間に使用します。GLSLより高負荷になりやすく、処理速度は入力解像度、GPU、選択したバックエンド、モデル構造によって大きく変わります。

---

## AIアップスケーリング・映像復元

| モデル | 倍率 | 向いている素材 / 特徴 |
|---|---:|---|
| **AnimeJaNai HD V3.1 Performance** | x2 | HDアニメ向け。AnimeJaNai V3系列は、HDアニメの拡大時に発生しているスケーリング由来のぼけや劣化を補正しながら2倍化することを目的としています。V3は旧世代より、過剰シャープ、リンギング、エイリアシング、線色・線幅、意図的な被写界深度ぼけの保持が改善されています。Neo搭載のPerformance版はV3.1の高速モデルです。 |
| **AnimeJaNai HD V3.1 Sharp1 Performance** | x2 | 上記V3.1 PerformanceのSharp系。標準版より輪郭・線を強めに出したい場合向け。素材によっては強く見えるため標準版と比較して選んでください。 |
| **AnimeJaNai SD V1 beta34 Compact** | x2 | SDアニメ向け。AnimeJaNai公式では、SDモデルはSD映像を「HDで制作されたように見せる」ことを目標にした系列と説明されています。十分な性能があれば、その後にHDモデルを重ねる使い方も想定されています。 |
| **AnimeJaNai V2L1 x2** | x2 | AnimeJaNaiの旧V2系軽量モデル。V2系列はV1より元絵への忠実度を重視し、過剰シャープや線の黒化、ディテール消失を抑える方向で開発されました。Neoでは一部のSDアニメ向けチェーンに使用しています。 |
| **cHiDeNoise Compact V1** | x1 | 地上/BSデジタル放送のMPEG2ノイズ除去に特化したモデル。UltraCompactよりノイズ除去・復元力を重視する代わりに負荷が高めです。 |
| **cHiDeNoise UltraCompact V1.1** | x1 | cHiDeNoiseの軽量版。Compactよりリアルタイム性を優先。細かな復元・ノイズ除去精度はCompactより控えめですが、負荷が軽減され扱いやすいモデルです。 |
| **S-VideoNeo** | x1 | コンポジット接続で録った映像を、S端子で録ったように修復するモデル。輪郭の虹色のにじみ、ドット妨害、クロスカラーなどコンポジット特有のノイズを除去し、色や線などの元の情報はなるべくそのまま残します。640x480や854x480など **縦480の映像** に効果的。副作用が少ないのでアップスケールの前処理にぴったりです。 |
| **ToHeart 35mm Compact V1.1** | x2 | 90年代のフィルム制作アニメを中心に、35mmフィルムらしい情報量を残しながら復元・2倍化する目的のモデル。作者説明では、軽いクロスカラーノイズ、ハロー、リンギング、インターレース解除ミス等への対応を意識し、元情報を極力残す方向で制作されています。ToHeart以外の90年代フィルム制作アニメ、状態の良いDVD等にも向きます。 |
| **LosOdy X360 Compact V2** | x2 | Neoに搭載されているXBOX 360 / PS3世代の720p系素材向け復元・アップスケールモデル。Compact版は品質側のモデルです。 |
| **LosOdy X360 UltraCompact V1** | x2 | LosOdy360の軽量版。720pのX360 / PS3系素材で、Compactより負荷を抑えたい場合向けです。 |
| **umzi mahou RTMoSR** | x2 | Neoでは **HD Anime** 用プリセットに採用している非常に軽量なRTMoSR系2倍モデル。高負荷なCompact系モデルを使わずに軽くHDアニメを補正・拡大したい場合の選択肢です。 |

### cHiDeNoise の効果

地デジ・BS放送のMPEG2圧縮ノイズに特化したノイズ除去です。質の悪いエンコーダーでブロック状に崩れたフレームを修復します。実写・アニメの両方に対応し、1920x1080や1440x1080の放送解像度で効果的です。cHiDeScaler-Neo の名前の「cHiDe」はこのcHiDeNoiseが由来です。

![cHiDeNoise](images/compare-chidenoise.jpg)

崩れていた輪郭や色がきれいに整い、空のブロック崩れや輪郭周りのモスキートノイズも消えています。ただし負荷はかなり高めで、RTX 5070 Ti・NeoRTXでも1080pの1コマに約23msかかります（24fpsなら間に合いますが、60fpsの映像は追いつきません）。GPUに余裕がないときは UltraCompact を試してください。

### S-VideoNeo の効果

![S-VideoNeo](images/compare-svideoneo.jpg)

木組みの線にまとわりつく虹色のノイズが消え、屋根や壁の質感はそのまま残っています。レーザーディスクやビデオテープをコンポジット接続で取り込んだ映像の前処理に向いています。

### AnimeJaNai V3.1 Standard / Sharpについて

まず **AnimeJaNai HD V3.1 Performance** を基準にし、もう少し強い線・鮮鋭感が欲しい場合に **Sharp1** を試すと比較しやすいです。

AnimeJaNai公式ではV3系列について、単純に「シャープにする」のではなく、元の線色・太さ、ソフトな影、意図的なぼけをより忠実に残すことを改善点として挙げています。

---

## 時間軸安定化

| モデル | 倍率 | 説明 |
|---|---:|---|
| **TemporalFix S1 v1.1** | 1x | AIアップスケーリング後などに発生するフレーム間の細かな揺れ・ちらつき・線の“うねり”を抑える時間軸補正モデル。解像度は変えません。 |
| **TemporalFix S2 v1** | 1x | 同じTemporalFix系列の別チューニング。Neoの標準プリセットでは `ToHeart 35mm + TemporalFix` 構成にS2を採用しています。素材によりS1/S2を比較してください。 |

上流の `vs_temporalfix` は、AIアップスケール結果を複数フレームにわたって平均・安定化し、**fizzle、wiggly lines、deshimmering、temporal denoising** と呼ばれる時間方向の不安定さを減らす目的のフィルターです。

---

## フレーム補間

**NeoRIFEは、アニメ・実写向けのフレーム補間モデルです。** フレームの間に新しい画像を生成し、カメラの移動や被写体の動きをより滑らかにします。補間時に字幕の文字や画面上のUIの輪郭がちらつきにくいのも特長です。

| モデル | 用途 / 特徴 |
|---|---|
| **NeoRIFE XS** | v1.6の最軽量版。高倍率の補間でもGPU負荷を抑えやすいモデルです。<br>`models/RIFE/NeoRIFE_v1_6_Lite50_fp16.onnx` |
| **NeoRIFE S** | v1.6の軽量版。処理負荷はXSと標準の中間です。<br>`models/RIFE/NeoRIFE_v1_6_Lite75_fp16.onnx` |
| **NeoRIFE** | v1.6の標準版。3種類の中で最も演算量が多く、GPUに余裕のある環境向けです。<br>`models/RIFE/NeoRIFE_v1_6_fp16.onnx` |
| **NeoRIFE 1.0** | 旧版。リミテッドアニメでの学習を強化し、ヌルヌル感は控えめな代わりに字幕が特に安定しています。<br>`models/RIFE/NeoRIFE_fp16.onnx` |
| **distilDRBA v2 Lite** | アニメ向けフレーム補間。DRBA（Distance Ratio Based Adjuster）は、単純に全区間を均等に滑らかにするのではなく、アニメの動きの距離比を使って中間フレームを調整する方式です。2コマ・3コマ打ちのようなアニメ特有の動きを極端に“ヌルヌル”にしたくない場合に向きます。 |

現行のXS・S・標準プリセットはv1.6を使用します。軽いモデルから試す場合はXSを選んでください。

### RIFEとDRBAの違い

- **RIFE**：自然な動画全般で、連続的に滑らかな動きを作りたい場合に向く
- **DRBA**：アニメ特有のコマ打ち・止めをある程度残した補間を狙う

「どちらが上位」という関係ではなく、目的が異なる補間方式です。

---

## バックエンドについて

通常版NeoではONNXを **DirectML** で実行します。GPUに合った追加パック（GeForce RTX 30/40/50 は **NeoRTX**、Radeon RX 9000 は **NeoAMD**、Intel Arc は **NeoARC**）を入れると、対応モデルが数倍速くなります。RTX 20シリーズではDirectMLのほか、対応モデルでTensorRTも使えます。

詳しくは [ONNXバックエンドと追加パック](ja-ONNX-Backends) を参照してください。

---

## 参考・上流プロジェクト

- [AnimeJaNai](https://github.com/the-database/mpv-AnimeJaNai)
- [AnimeJaNai Releases](https://github.com/the-database/mpv-AnimeJaNai/releases)
- [RIFE — Real-Time Intermediate Flow Estimation](https://github.com/hzwer/ECCV2022-RIFE)
- [DRBA — Distance Ratio Based Adjuster for Animeinterp](https://github.com/routineLife1/DRBA)
- [vs_temporalfix](https://github.com/pifroggi/vs_temporalfix)
- [cHiDeNoise / 作者による解説](https://youtu.be/olfhTekTTUo?si=TDCePrXXm7kPn0d0)
- [ToHeart 35mm Compact / 作者による解説](https://hddvddegogo.livedoor.blog/archives/52245801.html)
- [LosOdy X360 / 作者による解説](https://youtu.be/7N3iSl-ExOc?si=T73NatuU-E3vVIQx)

Neo同梱モデルのうち独立した公式解説ページを確認できないものについては、実際のモデル名・Neo標準プリセットでの用途を基準に説明しています。
