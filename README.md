<p align="center">
  <img src="Assets/icon.png" width="128" alt="Veduta logo">
</p>

<h1 align="center">Veduta · 淡景</h1>

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

A local-first, open-source macOS wallpaper app for public-domain and museum artwork.

The name comes from *veduta* — the 18th-century genre of highly detailed view paintings. The idea is the same: a faithful, full-resolution picture on your desktop, refreshed whenever you like.

Veduta is inspired by [ArtPaper](https://gikken.co/artpaper/) by Gikken — it grew out of wanting that experience as an open-source, local-first app.

Right now Veduta is two things: a local data pipeline that builds an artwork library on your machine, and a minimal menu-bar app that rotates wallpapers from it. Hosting and sync come later.

## Install

The menu-bar app ships as a signed + notarized DMG via [Homebrew](https://brew.sh):

```sh
brew install --cask giraphant/tap/veduta
```

On first run Veduta streams artwork from the public mirror, so it works with no setup. You can also build a full library locally under `~/Pictures/VedutaLibrary/` — see [How it works](#how-it-works) and the data-pipeline commands below.

## How it works

The pipeline writes a library outside the repo, under `~/Pictures/VedutaLibrary/`:

```text
~/Pictures/VedutaLibrary/
├── catalog.json
├── collections/*.json
└── images/<collection-id>/*.jpg
```

Downloaded artwork and generated library files are never committed.

The app reads this library local-first. When the catalog, a manifest, or an
image isn't present locally, it streams it from the mirror origin (default
`https://garage.ramu.us/`) and caches it into the library, falling back to the
upstream museum source if the mirror is unavailable. Set `VEDUTA_MIRROR_BASE_URL`
to point at a different origin, or `VEDUTA_MIRROR=off` to stay purely local.

## Requirements

- macOS 13+
- Swift 5.9+
- Python 3.11+
- ArtPaper installed at `/Applications/Artpaper.app` (used only for the initial metadata import)
- Optional: the installed ArtPaper 5K pack, for high-resolution Essentials
- Optional: `HARVARD_ART_MUSEUMS_API_KEY`, for importing Harvard Art Museums records

## Commands

```sh
make import-metadata             # import metadata from the local ArtPaper app
make import-installed-essentials # import the real 5K Essentials images (preferred)
make import-cleveland            # import Cleveland Museum of Art highlights
make import-chicago              # import Art Institute of Chicago highlights
make import-met                  # import Metropolitan Museum of Art highlights
make import-nga                  # import National Gallery of Art highlights
make import-harvard              # import Harvard Art Museums highlights; requires HARVARD_ART_MUSEUMS_API_KEY
make import-smithsonian          # import Smithsonian American Art Museum highlights
make import-vam                  # import Victoria and Albert Museum highlights
make import-ycba                 # import Yale Center for British Art highlights
make download-essentials         # fallback; Google previews cap around 1200px
make run-app                     # run the menu-bar app
```

`make download-all` isn't ready yet — collections 7–15 still need a high-resolution source.

## Roadmap

1. **Data pipeline** — metadata and Essentials import work; other collections still need a high-res source.
2. **Menu-bar app** — read the local library, pick a random artwork, set it as wallpaper, basic controls. *(done)*
3. **Better local app** — intervals, collection filters, launch at login work; favorites and artwork details still to come.
4. **Self-hosted mirror** — manifests and images published to a self-hosted S3 origin (Garage), app streams them local-first with upstream fallback and provenance. *(done)*
5. **Public release** — app bundle, icon, signing, notarization, GitHub Releases. *(done)*

## License

Code: [MITNC-1.0](LICENSE) (based on [the-shop/mitnc](https://github.com/the-shop/mitnc)) — source-available MIT-style terms excluding Anthropic, PBC. Artwork is public-domain or museum-provided; see each collection's metadata for provenance.
