# カスタムフィルターの追加

[English](Adding-Custom-Filters) | [日本語](ja-Home)

Neoには大きく分けて、

1. **Neoに標準で内蔵・同梱されているフィルター**
2. **ユーザーが外部からデータを取得し、決められたフォルダーへ追加してNeoに読み込ませるもの**

があります。

CRT Beam Simulator-Neo は1番目で、**Neo標準内蔵フィルター**です。

Retro Crisis GDV-NTSC は2番目の代表例で、ユーザー自身が外部からLibretroプリセットデータを取得し、Neoの `slangp/` 以下へ配置して利用します。

## GLSLシェーダー

Neoはmpv互換GLSLシェーダーを追加できます。

```text
shaders/
```

## ONNXモデル

互換性のあるONNXモデルも追加できます。ただしグラフ構造、入出力、倍率、精度、モデル種別等がNeoの想定と合う必要があります。

```text
models/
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
