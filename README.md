# Montage Assets (`Vheshan37/montage-assets`)

Remote, data-driven asset catalog for the **Montage** video editor.  
Serves JSON keyframe animations, text style presets, and custom fonts over **jsDelivr CDN** so new creative assets appear in the app without requiring an app update.

---

## CDN Endpoints

- **Catalog Manifest:**  
  `https://cdn.jsdelivr.net/gh/Vheshan37/montage-assets@main/catalog.json`

- **Instant Cache Purge (run in browser after pushing updates to `@main`):**  
  `https://purge.jsdelivr.net/gh/Vheshan37/montage-assets@main/catalog.json`

---

## Repository Structure

```text
montage-assets/
├── catalog.json                  # Master index of all remote assets & versions
├── animations/                   # Keyframe animation JSON bundles (JsonAnimationSpec)
│   └── kinetic_pop_2027.json
├── text_styles/                  # Typography & box style JSON bundles (JsonTextStyleSpec)
│   └── luxury_editorial_2027.json
└── fonts/                        # Optional .ttf / .otf font files loaded dynamically
```

---

## Versioning & Incremental Sync

Montage maintains a local `installed_manifest.json` (`{ "<id>": <version> }`) inside the user's app cache:
- New `id` not present locally → downloaded & cached.
- Existing `id` with `remote.version > local.version` → re-downloaded automatically.
- Same `version` → skipped (zero extra bandwidth, works offline).

> Always increment `"version"` in `catalog.json` (and the bundle JSON) when modifying an existing asset.

---

## Schemas

### 1. Text Animation (`animations/<id>.json`)

Supported `tracks`: `opacity`, `scale`, `offsetX`, `offsetY`, `rotateX`, `rotateZ`, `blurSigma`, `letterSpacing`, `maskWipe`.  
Supported `curve` values: `linear`, `easeIn`, `easeOut`, `easeInOut`, `elasticOut`, `bounceOut`, `backOut`.

```json
{
  "id": "kinetic_pop_2027",
  "name": "Kinetic Pop 2027",
  "version": 1,
  "tracks": {
    "opacity": [
      { "t": 0.0, "value": 0.0, "curve": "linear" },
      { "t": 0.35, "value": 1.0, "curve": "easeOut" }
    ],
    "scale": [
      { "t": 0.0, "value": 0.65, "curve": "linear" },
      { "t": 0.7, "value": 1.08, "curve": "backOut" },
      { "t": 1.0, "value": 1.0, "curve": "easeOut" }
    ]
  }
}
```

### 2. Text Style (`text_styles/<id>.json`)

```json
{
  "id": "luxury_editorial_2027",
  "name": "Luxury Editorial",
  "version": 1,
  "fontSize": 30,
  "colorHex": "#FFF8E7",
  "backgroundColorHex": "#14161D",
  "bgOpacity": 0.85,
  "bgBorderRadius": 12,
  "bgBorderColorHex": "#D4AF37",
  "bgBorderWidth": 1.2,
  "letterSpacing": 1.6,
  "strokeColorHex": "#000000",
  "strokeWidth": 0.0,
  "shadowBlur": 6.0,
  "isBold": false,
  "isItalic": true
}
```

---

## License

All rights reserved. Assets in this repository are for use within Montage.
