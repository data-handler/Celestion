# Celestion SL Series — drivers & T numbers

Source for https://celestion.audiomission.co.uk — a reference for the Celestion SL range
(SL6, SL6S, SL600, SL700, SL700SE) and the related Celestion 100.

Static site on GitHub Pages. No build step: `index.html` renders everything from
`data/celestion.json`.

## Adding data

Everything lives in `data/celestion.json`. Only add values you can back up, and say where they came
from. Leave anything unknown as `null`.

### Model

```json
{
  "id": "sl600",
  "name": "SL600",
  "years": "1985–1989",
  "owned": true,
  "spec_sheet": "assets/spec-sheets/sl600.pdf",
  "specs": { "Impedance": "8 Ω nominal", "Sensitivity": "82 dB/1W/1m" },
  "notes": "Anything worth knowing."
}
```

`specs` is free-form: each key/value pair becomes a row on the model card.

### Driver

```json
{
  "t_number": "T1234",
  "type": "Tweeter",
  "size": "25 mm",
  "models": [{ "model": "sl600", "position": "HF" }],
  "dcr": "5.6 Ω",
  "notes": "Revision differences, known failures, replacements.",
  "confirmed": true,
  "source": "Label on own SL600 pair (both speakers)"
}
```

Set `confirmed` to `true` only when the T number has been read from a driver label or an original
Celestion document.

## Assets

- `assets/spec-sheets/` — spec sheet scans (PDF, with a WebP preview).
- `assets/photos/` — driver labels, crossovers, cabinets. Please upload WebP or JPEG, not HEIC, and
  keep each file under about 500 KB.

## Hosting

GitHub Pages from `main`, custom domain from `CNAME` (`celestion.audiomission.co.uk`).
