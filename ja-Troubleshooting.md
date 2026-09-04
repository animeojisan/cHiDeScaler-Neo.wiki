# トラブルシューティング

[English](Troubleshooting) | [日本語](ja-Home)

## Neoが起動しない
配布物全体を再展開し、セキュリティソフトによる隔離とNeoログを確認してください。

## FPSが極端に低い
[軽量化・パフォーマンス調整](ja-Performance-Tips) を参照し、キャプチャ解像度を下げてフィルターを1個ずつ確認してください。

## CRT Beam Simulator-Neo が見つからない
CRT Beam Simulator-Neo は**外部追加ではなくNeo標準内蔵フィルター**です。Neo配布物を丸ごと再展開し、使用しているリリースを確認してください。

## Retro Crisisは一覧に出るが読み込めない
[Retro Crisis GDV-NTSC の導入方法](ja-Retro-Crisis-GDV-NTSC) を確認してください。特に、

```text
slangp/shaders_slang/
slangp/retro crisis/
```

の配置と、`slang-shaders-master` → `shaders_slang` のリネームを確認してください。

## 更新後にプリセットが壊れた
プリセットが参照するモデル、シェーダー、外部データが不足していないか確認してください。
