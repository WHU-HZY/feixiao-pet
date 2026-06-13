# Feixiao Codex Pet

Unofficial Codex pet package for Feixiao.

![Feixiao pet contact sheet](qa/contact-sheet.png)

## Install

```bash
PET_DIR="${CODEX_HOME:-$HOME/.codex}/pets/feixiao"
mkdir -p "$PET_DIR"
curl -L -o "$PET_DIR/pet.json" \
  https://raw.githubusercontent.com/WHU-HZY/feixiao-pet/main/pet.json
curl -L -o "$PET_DIR/spritesheet.webp" \
  https://raw.githubusercontent.com/WHU-HZY/feixiao-pet/main/spritesheet.webp
```

Restart Codex if the pet list does not refresh immediately.

## Files

- `pet.json`: Codex pet manifest.
- `spritesheet.webp`: 1536x1872 RGBA sprite atlas.
- `qa/contact-sheet.png`: labeled atlas preview.
- `qa/previews/*.gif`: per-state animation previews.
- `qa/validation.json`: atlas validation result.
- `qa/review.json`: frame-level review result.

## Validation

Current package validation:

- size: `1536x1872`
- mode: `RGBA`
- transparent RGB residue pixels: `0`
- errors: `0`
- warnings: `0`

## Notice

This is a fan-made, unofficial Codex pet package. It is not affiliated with or endorsed by HoYoverse or the owners of Feixiao / Honkai: Star Rail. See `ASSET-NOTICE.md`.
