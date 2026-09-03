# カスタムフィルターの追加

[English](Adding-Custom-Filters) | [日本語](ja-Home)

Neoは、アプリ本体を再ビルドしなくてもユーザーが処理フィルターを追加できる設計です。

## GLSLシェーダー

Neoはmpv互換GLSLシェーダーを利用できます。

通常のシェーダーフォルダー：

```text
shaders/
```

CRT、Denoise、Sharpen、Resize、Deinterlaceなど、目的ごとのサブフォルダーで整理できます。

Neoが互換シェーダーとして検出できれば、フィルター選択欄へ表示できます。

### 外部 CRT Beam の例

専用の外部Beamフィルターは次の場所を使用します。

```text
shaders/CRT/CRT Beam Simulator-Neo.glsl
```

詳しくは [外部 CRT Beam Simulator](ja-External-CRT-Beam-Simulator) を参照してください。

## ONNXモデル

互換性のあるONNXモデルはNeoのモデル構成へ追加し、汎用ONNX検出 / 登録経路から利用できます。

ただし、グラフ構造、入出力、倍率、精度、モデル種別などがNeoの想定と合う必要があります。

インターネット上の全ての `.onnx` がそのまま利用できるわけではありません。

## Retro Crisis GDV-NTSC の導入

Neoでは `.slangp` 対応機能を使って **Retro Crisis GDV-NTSC** のLibretro CRTプリセットを利用できます。

1. Retro Crisis GDV-NTSC をダウンロードして展開します。
   - https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC
2. 展開したプリセットパックをNeoの次のフォルダー以下へ配置します。

```text
slangp/
```

配置例：

```text
cHiDeScaler-Neo/
└─ slangp/
   └─ retro crisis/
      ├─ 1080p Flat/
      ├─ 1080p Curved/
      ├─ 1440p Flat/
      └─ 4K Flat/
```

3. さらに、Libretroの **slang-shaders** 一式が依存ファイルとして必要です。次の場所へ配置します。

```text
cHiDeScaler-Neo/slangp/shaders_slang/
```

公式のLibretro `slang-shaders` パックを取得して `shaders_slang` として配置するか、RetroArchの `shaders/shaders_slang` フォルダーをコピーして利用できます。

4. Neoを起動し、**フィルター追加**画面から使用したいRetro Crisisの `.slangp` プリセットを選択します。

Neoのフィルター一覧にはエントリとなる `.slangp` のみ表示されます。そこから参照される `.slang` シェーダー、LUT、その他の依存ファイルは自動的に読み込まれます。

> `.slangp` ファイル1個だけを抜き出してコピーしないでください。Retro Crisisのプリセットは、他のプリセット、シェーダー、LUT等を相対パスで参照するため、ダウンロードしたフォルダー構成を維持してください。

Neoでは外部プリセット内の `shaders_slang` 参照を `slangp/shaders_slang` に読み替えるため、RetroArch本体のフォルダー構成をそのまま作らなくてもポータブル環境で利用できます。

## その他の外部シェーダー / プリセットパック

外部パックによっては、エントリとなるプリセットファイルと依存シェーダーをまとめて使用します。相対パスで依存ファイルを参照している場合があるため、パック内のフォルダー構成は維持してください。

## アップデート時の注意

独自追加したフィルターやプリセットは、Neo更新で上書きされないようバックアップしてください。

## ライセンス

Neoで技術的に読み込めることと、第三者へ再配布できることは別です。外部モデル / シェーダーをNeo配布物に含める場合は、元ライセンスとクレジット条件を確認してください。
