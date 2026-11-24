# FAQ

[English](FAQ) | [日本語](ja-Home)

## CPU内蔵のGPU（iGPU）でも動作しますか？
はい。例）Core i3-9100のiGPUですと1080/24pキャプチャに`Anime4K_Restore_CNN_S`ひとつならコマ落ち無しで動作します。

## NVIDIA GPUが必須ですか？
いいえ。標準のDirectML経路はより幅広いWindows GPUでの利用を想定しています。GeForce RTX 30・40・50シリーズで対応モデルを高速化したい場合は、追加の[NeoRTXパック](ja-ONNX-Backends)が第一候補です。

## ONNX / GLSLを追加できますか？
互換ONNXモデルとmpv互換GLSLシェーダーを追加できます。

## 外部Libretro `.slangp` プリセットを追加できますか？
はい。Neoは `slangp/` 以下の外部プリセットを読み込めます。Retro Crisis GDV-NTSCが代表例です。詳しくは [Retro Crisis GDV-NTSC の導入方法](ja-Retro-Crisis-GDV-NTSC) を参照してください。

## HDRに対応していますか？
現在はSDR映像の処理・出力を前提としています。

## CRT Beam Simulator-Neo は標準搭載ですか？
はい。**Neo標準内蔵フィルターです。** 外部から別途ダウンロードする必要はありません。

## BeamはCRT GeomやCRTマスクの代わりですか？
いいえ。Beamは時間方向の別の効果で、CRT外観シェーダーと組み合わせられます。

## Neoはポータブルですか？
はい。配布フォルダー構成を維持してください。
