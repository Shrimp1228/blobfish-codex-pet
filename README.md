# Blob

[日本語版はこちら](README-ja.md)

A small pale pink-gray blobfish pet for Codex, with tiny dot eyes and a soft sagging face.

![Blob preview](preview.png)

## Files

- `pet.json` - Codex pet manifest
- `spritesheet.webp` - 8 by 9 animation atlas, 192 by 208 px cells
- `preview.png` - still preview image

## Install

Copy this folder into your Codex pets directory:

```text
~/.codex/pets/blob/
```

The installed folder should contain:

```text
pet.json
spritesheet.webp
```

Then restart or refresh Codex if needed, and select `Blob` from the pet settings.

## Pet Manifest

```json
{
  "id": "blob",
  "displayName": "Blob",
  "description": "A small pale pink-gray blobfish digital pet with tiny dot eyes and a soft sagging face.",
  "spritesheetPath": "spritesheet.webp"
}
```
