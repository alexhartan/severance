# Severance — Macrodata Refinement

An interactive recreation of the **Macrodata Refinement (MDR)** terminal from
Apple TV's *Severance*: the retro cyan CRT interface where refiners sort the
"scary numbers" into their bins.

Standalone copy of the project originally hosted at
`alexhartan.github.io/alexhartan/mdr/`.

## Run it

It's a single self-contained page — no build step.

```bash
# open directly
open index.html
# or serve locally
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Contents

- `index.html` — the entire experience (canvas number field, VT323 styling, interactions)
- `waffleparty.mp4` — reward clip played on completion

## Deploy (GitHub Pages)

Push to `main`, then enable **Settings → Pages → Deploy from branch → main / root**.
