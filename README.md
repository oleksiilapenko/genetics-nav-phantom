# Genetics nav — phantom build

Standalone copy of the genetics family-history self-assessment prototype carrying
the CMYS-2308 **phantom connectors** work: distant relatives (great-grandchild,
great-niece/nephew) can be added even when their unaffected middle-generation
relative was never entered, by anchoring one generation up and synthesising the
missing link as a derived phantom node.

This repo exists so the phantom version can run on localhost independently of the
current live build (`genetics-nav-model`, deployed to GitHub Pages).

## Run locally

Dependency-free static site. Either:

```sh
python3 serve.py
```

then open http://localhost:8080, or use any static server:

```sh
python3 -m http.server 8080
```

## Notes

- State persists to `localStorage` under `cts-genetics-nav-phantom-v1` — a
  distinct key from the model repo, so the two builds never clobber each other's
  data even if served from the same origin.
- Reset state: `localStorage.removeItem('cts-genetics-nav-phantom-v1')` then reload.
- Files: `index.html`, `app.js`, `styles.css`. No build step.
