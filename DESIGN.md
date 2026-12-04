---
name: Furina-he GitHub Profile
description: Swiss-Bauhaus pixel poster system tailored to Furina-he (NeverGiveUp) — monumental 9-row pixel display typography, hydro-blue orthogonal pixel weaves, framed 28x28 chibi avatar pixel portrait, and 2x2 Bauhaus project poster cards across Light and Dark modes.
colors:
  paper: "#FAF9F5"
  ink: "#0A0A0A"
  hydro-cyan: "#00A3CC"
  hydro-sky: "#7CC4FA"
  cobalt: "#2370E8"
  sodium-orchid: "#F3ACF0"
  emerald: "#2BA676"
  signal-amber: "#F5B700"
typography:
  display:
    fontFamily: '"Inter Tight", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif'
    fontSize: "20px"
    fontWeight: 800
  mono:
    fontFamily: '"JetBrains Mono", "SFMono-Regular", Consolas, monospace'
    fontSize: "11px"
    fontWeight: 600
---

# Design System: Furina-he GitHub Profile

## Overview

**Creative North Star: "Swiss-Bauhaus Hydro Pixel Poster"**

Inspired by [evepupil/evepupil](https://github.com/evepupil/evepupil)'s Swiss-Bauhaus pixel poster architecture and tuned to `Furina-he`'s own identity (`NeverGiveUp`, CloudLink `#00A3CC` Signal Cyan, and blue-haired chibi avatar), the profile pairs `0px` architectural rules (`1px solid`), monumental 9-row pixel display typography (`FURINA-HE`), parenthetical metadata, and four deterministic orthogonal pixel weaves (`plus`, `cross`, `tartan`, `basket`) with calm micro-animations across GitHub Light and Dark themes.

## Key Components

- **Split Poster Hero (`assets/hero-*.svg`)**: Left field carries the 9-row pixel display wordmark `FURINA-HE`, role & language stack, and `$` command bar with a calm 1.4s blinking block cursor; right field sets a framed `28x28` graphic pixel portrait of `Furina-he`'s chibi avatar (with a gentle 5.2s eye blink and `prefers-reduced-motion` guard) over a Hydro Blue `+` pixel weave; bottom strip renders 4 pixel metric counters (with `Public Repos` and total account stars auto-synced).
- **Sharp-Cornered Action Buttons (`assets/btn-*.svg`)**: `0px` radius primary and bordered links for `me.blessc.com`, `cloudlink.blessc.com`, `gitskins.blessc.com`, and `openpet.myfurina.top`.
- **Flush 2x2 Bauhaus Pixel Project Cards (`assets/card-*.svg`)**: Four clickable `49%`-width SVG poster cards (`CloudLink`, `OpenPet`, `GitSkins`, `Virtual`), each topped with a distinct orthogonal pixel weave band, a bespoke `16x16` pixel emblem, and live-synced star counts.
- **Automated Workflows (`.github/workflows/`)**: `sync-stats.yml` refreshes live GitHub stars, public repo count, and latest `CloudLink` release every 6 hours (committing only on actual diff); `snake.yml` updates the Light/Dark contribution snake daily.

## Regenerating Assets

- Offline deterministic rebuild: `python scripts/generate_assets.py`
- Live GitHub API sync: `python scripts/generate_assets.py --live` (automatically uses `GITHUB_TOKEN` / `GH_TOKEN` when present)
