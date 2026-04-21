# example.md

A worked example of how a real project, the **Lowphi** imprint for the Avant-Garde generative-art series at `lowphi.art`, is structured using markdown-pyramid.

Use this as a reference when setting up your own project. The specific content below is illustrative and will evolve as Lowphi is actually built. **What matters is the shape of the files, not the details in them.**

## The folder tree

```
notes/
├── INDEX.md
├── design/
│   ├── README.md
│   ├── palette.md
│   ├── typography.md
│   └── grid.md
├── features/
│   ├── README.md
│   ├── gallery.md
│   ├── shop.md
│   ├── journal.md
│   └── about.md
├── stack/
│   ├── README.md
│   ├── hosting.md
│   ├── domain.md
│   └── pod-vendor.md
└── decisions/
    ├── README.md
    ├── why-printful.md
    ├── why-dot-art.md
    └── why-imprint-split.md
```

Four areas, each with a short `README.md` and a handful of topic pages. Plenty of room to grow. Once things start getting retired or superseded, an `archive/` sibling appears at the root, see [structure.md](structure.md).

## `INDEX.md`

````markdown
# Lowphi

Lowphi is the imprint for the Avant-Garde generative-art series. This folder holds the notes for building the site at `lowphi.art`.

## Current focus
Shipping the first batch of 100 Avant-Garde pieces from the Orbit hero move, plus the shop page for print-on-demand orders.

## Areas

- **[design/](design/README.md)**: visual system, derived from the Avant-Garde grammar (φ, 137.5° rotation, 5-colour palette).
- **[features/](features/README.md)**: gallery, shop, journal, about.
- **[stack/](stack/README.md)**: hosting, domain, POD vendor, payments.
- **[decisions/](decisions/README.md)**: why Printful, why `.art`, why the imprint-and-project split.
````

One page. Names the project, states the current focus, points at each area. No decisions, no topic pages, those live one layer down.

## `features/README.md`

````markdown
# Features

What the `lowphi.art` site does, page by page and feature by feature.

## Status
- **Gallery**: in build.
- **Shop**: spec'd, not implemented.
- **Journal**: entries published here, cross-posted to `maloudongelmans.com/journal` when that's live.
- **About**: single page, draft.

## Topic pages
- [gallery.md](gallery.md): browsing and viewing the 365 pieces.
- [shop.md](shop.md): print-on-demand checkout via Stripe.
- [journal.md](journal.md): how entries get written and cross-posted.
- [about.md](about.md): the artist, Avant-Garde, and the project's origin.
````

Each area's `README.md` follows the same shape: status + topic page list. Claude can answer most questions about features just from this page, without opening any topic pages.

## `features/gallery.md`

````markdown
# Gallery

The page at `lowphi.art/gallery` shows all published Avant-Garde pieces.

## What it is
A grid view of every published piece, sorted newest-first. Each tile shows the thumbnail, the piece number (1–365), and the hero move (Orbit, Intersection, Stack, Diagonal, Irradiation, Eclipse). Click a tile to open the full piece viewer.

## How it works
- Pieces are rendered as static HTML files per piece, generated from the Avant-Garde engine.
- Thumbnails are pre-rendered 400×400 PNGs stored alongside the full HTML.
- Grid uses CSS Grid: 4 columns on desktop, 2 on mobile.
- No JavaScript on the grid page itself: fully static and cacheable.

## Relevant paths
- `site/gallery/index.html`: the grid page.
- `site/gallery/pieces/<NNN>.html`: individual pieces.
- `site/gallery/thumbs/<NNN>.png`: thumbnails.

## Open threads
- Lazy-loading thumbnails below the fold: decision not yet made. Browser-native `loading="lazy"` should be enough, but hasn't been tested at 365 tiles.
- Filters by hero move: cut from v1 to stay simple. Reintroduce if traffic warrants.
````

Topic pages are the detail layer. What the thing is, how it works, the paths that implement it, and what's still open. This is the file Claude opens when the question is specifically about the gallery, not before.

## What the other areas look like

Without showing them in full:

- **`design/`**: the palette (5 colours from the Avant-Garde grammar, saturation damped by 1/φ), the type spec (BDO Grotesk, a brutalist display face), and the grid (proportions from φ).
- **`stack/`**: Docker Compose on a VPS (common across the author's other projects too), Traefik for routing, `.art` DNS, Stripe as the processor, Printful or Gelato for POD fulfilment.
- **`decisions/`**: one-page rationales. `why-printful.md` records the benchmark that picked Printful over Gelato. `why-imprint-split.md` explains the Avant-Garde (art) vs Lowphi (imprint) naming relationship. `why-dot-art.md` is the quick note on why `.art` beat `.studio` and `.com`.

Each of these areas has its own `README.md` plus however many topic pages the area actually contains.

## Why this fits the pattern

- **`INDEX.md` stays small.** No matter how many pieces ship, how many decisions get made, or how many features get added, the top layer stays one page.
- **Most questions get answered at the area-`README.md` layer.** "What's the status of the gallery?": `features/README.md` has it. "What's the palette?", `design/README.md` has it. No need to load topic pages for these.
- **Topic pages load only when specifically asked.** "How exactly does the gallery handle 365 thumbnails?": that's when `features/gallery.md` opens. Not before.

That's the pyramid doing its job: narrow attention, cheap sessions, and edits that stay where they belong.
