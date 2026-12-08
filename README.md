# pixelfx-sfx-assets

48kHz stereo numerical acoustic model asset pack (`.npz`, zero raw audio) for [PixelFX Studio](https://github.com/Rrenovation/pixelfx).

## Contents (`v1.0.0`)

- **998** `.npz` models across `resyn/`, `drums/`, `notes/`, `textures/`, and `recipes/` (~32 MB total)
- `catalog-index.json` — unified 418-design catalog metadata index
- `manifest.assets.json` — version, SHA-256 checksums, mirror and release metadata
- `CREDITS.md` — full CC0 / Public Domain source recording credits

## Usage

### CDN / Lazy Fetch (Browser & Node)
- jsDelivr: `https://cdn.jsdelivr.net/gh/Rrenovation/pixelfx-sfx-assets@v1.0.0/`
- GitHub Pages: `https://rrenovation.github.io/pixelfx-sfx-assets/`

### Offline ZIP Packs (GitHub Releases)
- `pixelfx-sfx-core-v1.0.0.zip` — 536 core models (~13.3 MB)
- `pixelfx-sfx-full-v1.0.0.zip` — all 998 models (~32.1 MB)

In PixelFX Studio:
- CLI: `npm run sfx:sync` (or `npm run sfx:sync -- --pack core`)
- Browser UI: click **SFX 资产** and import the downloaded `.zip` archive directly.

## License & Attribution

Licensed under the MIT License (see [LICENSE](./LICENSE)).  
All derived numerical synthesis models originate from [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) (MIT) analyzed from CC0 / Public Domain recordings — see [CREDITS.md](./CREDITS.md) for complete attribution.
