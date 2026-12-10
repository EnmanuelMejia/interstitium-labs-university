# Licensing — what covers what

This repository is published by Interstitium Labs for the benefit of the
world. Two licenses apply, plus an explicit list of things that are **not
licensed at all**. If a file falls under an exclusion below, the exclusion
wins over both grants.

## Code — MIT

The source code in this repository is licensed under the **MIT License**
(see [`LICENSE`](LICENSE)):

- the root HTML pages,
- `js/` (app, adaptive, hero, noah and palette JavaScript),
- `css/` (including `css/il.css`),
- `worker.js`,
- `scripts/`,
- `course_generative_packing.py` and the other source-code files in this
  repository, except anything excluded below.

## Educational content — CC BY 4.0

The original learning content in this repository is licensed under the
**Creative Commons Attribution 4.0 International** license (see
[`LICENSE-CONTENT`](LICENSE-CONTENT)):

- `data/` — `data/catalog.json`, the `data/catalog/` shards,
  `data/noah-knowledge.md`, `data/sources.json` and
  `data/dedupe-matrix.json`,
- the original written documentation in this repository (including
  CONTRACT, DEPLOY and README material), except anything excluded below.

### Attribution

> **"Interstitium Labs" by Enmanuel D. Mejia, licensed under CC BY 4.0 (content) / MIT (code) — https://interstitiumlabs.dev**

Reusers should link CC BY 4.0 to https://creativecommons.org/licenses/by/4.0/
and indicate any changes they made, without suggesting endorsement. Code
copies must keep the MIT copyright and permission notice.

## What is NOT licensed

### Brand and character art — expressly excluded from both licenses

The following are **NOT licensed under either license** — not under the MIT
License and not under CC BY 4.0 — and all rights in them are reserved:

- `assets/noah-avatar.png`
- `assets/sigil-hero-static.png`
- `assets/sigil.svg`
- `assets/il-brand-mark.svg`
- `assets/apple-touch-icon.png`
- **any file matching `*sigil*`**, wherever it appears in this repository,
- all brand marks, and all character art and brand art (including Noah AI
  and Genesis AI character/avatar art).

Their presence in this repository grants no right to copy, redistribute,
adapt or use them.

The names **Interstitium Labs** and **Interstitium Advisory**, all associated
logos, wordmarks, brand marks and brand art, and the **Noah AI and Genesis AI**
character art, likenesses, voices and character identity are **not licensed
under either license**. All rights are reserved in them. A fork or adaptation
may reuse the licensed code and content; it may not use these brands or
characters as if it were Interstitium Labs, or in a way that suggests
endorsement. No trademark rights are granted by either license.

Personal data, client material, the private Noah/Genesis platform code, and
anything on the hosted service that is not published code or original
learning content are likewise not licensed.

## Third-party material and vendor marks

Third-party material is not covered by the grants above and remains under
its own license. In particular, Google Fonts is referenced at runtime
(`css/`, `_headers`) but no font files ship in this repository — that is a
runtime load, not a redistribution, and the fonts remain under their own
terms. Third-party names and marks (including Cloudflare and any
certification or technology vendor named in the content) belong to their
respective owners, are used for nominative identification only, imply no
affiliation or endorsement, and are not licensed here.

If you believe something in this repository is yours and should not be
here, open an issue — it will be removed promptly.
