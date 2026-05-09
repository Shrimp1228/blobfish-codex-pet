# Blob

[English README](README.md)

Codex 用の小さなブロブフィッシュのペットです。淡いピンクグレーの体、小さな点の目、やわらかく垂れた顔が特徴です。

![Blob preview](preview.png)

## ファイル

- `pet.json` - Codex ペットのマニフェスト
- `spritesheet.webp` - 8 x 9 のアニメーションアトラス、1セル 192 x 208 px
- `preview.png` - 見本画像

## インストール

このフォルダを Codex の pets ディレクトリにコピーしてください。

```text
~/.codex/pets/blob/
```

インストール先のフォルダには、少なくとも次の2つのファイルが入っていれば大丈夫です。

```text
pet.json
spritesheet.webp
```

必要に応じて Codex を再起動または更新し、ペット設定から `Blob` を選択してください。

## ペットマニフェスト

```json
{
  "id": "blob",
  "displayName": "Blob",
  "description": "A small pale pink-gray blobfish digital pet with tiny dot eyes and a soft sagging face.",
  "spritesheetPath": "spritesheet.webp"
}
```
