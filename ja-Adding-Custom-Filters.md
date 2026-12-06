# カスタムフィルターの追加

[English](Adding-Custom-Filters) | [日本語](ja-Home)

Neoには大きく分けて、

1. **Neoに標準で内蔵・同梱されているフィルター**
2. **ユーザーが外部からデータを取得し、決められたフォルダーへ追加してNeoに読み込ませるもの**

があります。

CRT Beam Simulator-Neo は1番目で、**Neo標準内蔵フィルター**です。

Retro Crisis GDV-NTSC は2番目の代表例で、ユーザー自身が外部からLibretroプリセットデータを取得し、Neoの `slangp/` 以下へ配置して利用します。

## GLSLシェーダーとONNXモデルを追加する

Neoには、ONNXのAIモデルと **mpv互換のGLSLシェーダー** を追加できます。mpv向けのGLSLの多くがそのまま使えます。

![shadersフォルダとmodelsフォルダ](images/folders-shaders-models.png)

### GLSL：`shaders` フォルダへ

1. 追加したいGLSLを、**フォルダごと** Neoの `shaders` フォルダへコピーします（例：mpv用の `CuNNy` フォルダをそのままコピー）。
2. Neoの「＋ フィルター追加」を開くと、フォルダごと認識されて一覧に表示されます。

### ONNX：`models` フォルダへ

1. Neoの `models` フォルダに、好きな名前のフォルダを作ります。
2. そこへONNXファイルを入れます。フォルダ分けで整理もできます。
3. 「＋ フィルター追加」を開くと、作ったフォルダ名のままONNXが登録されています。

フィルター一覧は開くたびに読み直すので、**Neoの再起動は不要** です。

> ONNXモデルは、グラフ構造、入出力、倍率、精度、モデルの種類などがNeoの想定と合う必要があります。一般的な画像アップスケーリング（1入力・1出力のRGB）のモデルは動作しやすいです。

```text
cHiDeScaler-Neo/
├─ shaders/
│  └─ CuNNy/          ← GLSLはフォルダごとコピー
└─ models/
   └─ MyModels/       ← 好きな名前のフォルダを作ってONNXを入れる
      └─ 2x_example.onnx
```

## 外部Libretro `.slangp` プリセット

Neoには外部Libretroプリセット専用フォルダーがあります。

```text
slangp/
```

Neoはこのフォルダー以下の `.slangp` を再帰的に検索します。

`.slangp` から参照される `.slang`、LUT、include等は依存データとして読み込まれ、フィルター一覧には個別表示されません。

代表例が **Retro Crisis GDV-NTSC** です。

→ [Retro Crisis GDV-NTSC の詳しい導入方法](ja-Retro-Crisis-GDV-NTSC)

基本配置：

```text
cHiDeScaler-Neo/
└─ slangp/
   ├─ shaders_slang/
   └─ retro crisis/
```

`.slangp` は相対パスで他ファイルを参照する場合があるため、**フォルダー名とフォルダー構成が重要**です。

## ライセンス

Neoで技術的に読み込めることと再配布できることは別です。外部モデル、シェーダー、プリセットパック、LUT等をNeo配布物へ含める場合は元ライセンスを確認してください。
