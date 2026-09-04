# Retro Crisis GDV-NTSC の導入方法

[English](Retro-Crisis-GDV-NTSC) | [日本語](ja-Home)

cHiDeScaler-Neo は、Neoの `slangp/` フォルダーへ配置した**外部Libretro `.slangp` プリセットデータ**を読み込むことができます。

**Retro Crisis GDV-NTSC** は、この外部読み込み機能で利用できる代表的なCRTプリセットパックです。

CRT Beam Simulator-Neo はNeo標準内蔵ですが、Retro Crisis GDV-NTSCは**Neoには同梱されていません**。ユーザー自身で外部からプリセットと依存シェーダーを入手し、決められたフォルダーへ配置するとNeoが読み込みます。

Retro Crisis GDV-NTSC は Guest Advanced NTSC をベースにしたLibretro向けCRTプリセット集です。

## ダウンロードするもの

### 1. Retro Crisis GDV-NTSC

- [最新版リリース](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC/releases/latest)
- [リリース一覧](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC/releases)
- [Retro Crisis GDV-NTSC GitHub](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC)

GitHubの**リリースパッケージ**を使用してください。`.slangp` ファイル1個だけを抜き出すのではなく、パックをフォルダー構成ごと使います。

Retro Crisis公式のリリース説明では、**新版を導入するときは旧パックを削除してから入れる**よう案内されています。

### 2. Libretro slang-shaders

Retro Crisisのプリセットは、LibretroのSlangシェーダー、別のプリセット、include、LUTなどを参照するため、依存ツリー一式が必要です。

- [Libretro slang-shaders GitHub](https://github.com/libretro/slang-shaders)
- [slang-shaders master ZIPを直接ダウンロード](https://github.com/libretro/slang-shaders/archive/refs/heads/master.zip)
- [Libretro Shader Documentation](https://docs.libretro.com/guides/shaders/)

すでにRetroArchを使用していてSlang Shadersが最新なら、RetroArch内の `shaders/shaders_slang` を利用することもできます。

## 導入手順

### 1. Neoの `slangp` フォルダーを確認

外部Libretroプリセットは次の場所で管理します。

```text
cHiDeScaler-Neo/
└─ slangp/
```

Neoはこのフォルダー以下を再帰的に検索し、エントリとなる `.slangp` をフィルター一覧へ登録します。

`.slang` シェーダー、LUT、includeなどは依存データとして読み込まれ、フィルター一覧には個別表示されません。

### 2. Libretro `slang-shaders` を展開

上記リンクからLibretroの `slang-shaders` ZIPをダウンロードして展開します。

GitHubのmaster ZIPを使用すると、通常は次の名前になります。

```text
slang-shaders-master
```

### 3. `slang-shaders-master` をリネーム

**ここが重要です。**

展開した

```text
slang-shaders-master
```

を

```text
shaders_slang
```

へ**リネーム**してください。

その後、フォルダー丸ごと次へ移動します。

```text
cHiDeScaler-Neo/slangp/shaders_slang/
```

最終的には例えば次のようになります。

```text
cHiDeScaler-Neo/
└─ slangp/
   └─ shaders_slang/
      ├─ crt/
      ├─ ntsc/
      ├─ presets/
      ├─ include/
      ├─ misc/
      └─ ...
```

**間違い：**

```text
slangp/slang-shaders-master/
```

**正しい配置：**

```text
slangp/shaders_slang/
```

Retro Crisisのプリセットは `shaders_slang/...` を含むパスで依存ファイルを参照するため、**フォルダー名 `shaders_slang` は重要です。**

#### RetroArchをすでに使っている場合

RetroArch側の

```text
RetroArch/shaders/shaders_slang/
```

を丸ごとコピーして、

```text
cHiDeScaler-Neo/slangp/shaders_slang/
```

として配置しても構いません。

### 4. Retro Crisis GDV-NTSCを展開

Retro Crisisのリリースパッケージを展開し、中にある

```text
retro crisis
```

フォルダーを探します。

この中に1080p / 1440p / 4Kなど、解像度や表示スタイル別のプリセットフォルダーが入っています。

### 5. `retro crisis` を丸ごとコピー

`retro crisis` フォルダーを**中身の構成を崩さず丸ごと**、

```text
cHiDeScaler-Neo/slangp/retro crisis/
```

となるようにコピーします。

`.slangp` だけを抜き出したり、サブフォルダーを1か所へまとめたりしないでください。

最終的な構成例：

```text
cHiDeScaler-Neo/
└─ slangp/
   ├─ shaders_slang/
   │  ├─ crt/
   │  ├─ ntsc/
   │  ├─ presets/
   │  ├─ include/
   │  └─ ...
   │
   └─ retro crisis/
      ├─ 1080p Flat/
      ├─ 1080p Curved/
      ├─ 1440p Flat/
      ├─ 4K Flat/
      └─ ...
```

Retro Crisis側の更新によってサブフォルダー名や収録プリセットが変わる場合があります。**配布パック内のフォルダー構成はそのまま維持**してください。

### 6. Neoを起動してフィルター追加

cHiDeScaler-Neoを起動し、**フィルター追加**を開きます。

Neoは `slangp/` 以下にある `.slangp` を再帰的に検索するため、導入したRetro Crisisのプリセットが **SLANGP** フィルターとして表示されます。

フィルター一覧に表示されるのはエントリとなる `.slangp` です。

そこから参照される `.slang`、別の `.slangp`、LUT、include等は自動的に読み込まれます。

## なぜ `shaders_slang` も必要なのか

Retro Crisisの `.slangp` は、多くの場合1ファイルで全処理を完結していません。

別のシェーダーやプリセットを `shaders_slang/...` のようなパスで参照しています。

Neoはこの参照をNeoのポータブル構成である

```text
cHiDeScaler-Neo/slangp/shaders_slang/
```

へ解決して依存ファイルを探します。

そのため、Libretroからダウンロードした **`slang-shaders-master` を `shaders_slang` へリネームする必要があります。**

## Retro Crisisを更新するとき

1. Neoを終了
2. 古い `slangp/retro crisis/` を削除
3. 新しいRetro Crisisリリースを展開
4. 新しい `retro crisis` フォルダーを `slangp/` へコピー
5. 依存関係の変更で読み込みエラーが出る場合は `slangp/shaders_slang/` も最新版へ更新

## うまく動かない場合

### フィルター追加にRetro Crisisが表示されない

次の配下に `.slangp` があるか確認してください。

```text
cHiDeScaler-Neo/slangp/retro crisis/
```

### 一覧には出るが読み込みに失敗する

まず次の名前・位置を正確に確認してください。

```text
cHiDeScaler-Neo/slangp/shaders_slang/
```

次のままではNGです。

```text
slangp/slang-shaders-master/
```

必ず `shaders_slang` へリネームしてください。

## 最終チェック

```text
cHiDeScaler-Neo/
├─ cHiDeScaler-Neo.exe
└─ slangp/
   ├─ shaders_slang/      ← Libretro slang-shaders一式
   └─ retro crisis/       ← Retro Crisis GDV-NTSC一式
```

このように、**Neo本体には含まれない外部データをユーザーが取得し、`slangp/` の所定位置へ置くことでNeoが読み込める**のが外部SLANGP対応の仕組みです。
