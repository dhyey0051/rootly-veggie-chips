# Rootly — Veggie Chips

**An interactive, motion-driven concept website for a vegetable-chip brand.**

[**Open the live demo →**](https://rootly-veggie-chips.festivegnome64.chatgpt.site) · [Website source](dist/index.html) · [Design gallery](#design-gallery) · [Run locally](#run-locally)

![Rootly beetroot flavour homepage](docs/images/home.png)

## Overview

Rootly explores how a playful consumer-food brand can tell its product story through interaction, typography and motion rather than static product cards. Visitors select a flavour, explore the packaging and scroll through a three-part journey from raw vegetable to crunchy chips in a jar.

The experience includes five flavour-specific worlds: **beetroot, carrot, sweet potato, spinach and veggie mix**. Each has its own artwork, colour palette and story.

## Experience highlights

| Feature | What it does |
| --- | --- |
| Interactive packaging | Pointer-responsive depth, changing reflections and curved labels on a photographic jar. |
| Expressive typography | Live HTML text with individual letter deformation on hover. |
| Flavour navigation | Ingredient previews, arrows, keyboard controls and touch swipes. |
| Ingredient-to-story transition | A chip-filled foreground wipe reveals the chosen flavour's story. |
| Scroll-linked chapters | Raw vegetables become ribbons and chips as the visitor scrolls. |
| Progressive jar filling | Chips accumulate in the jar with scroll progress and reverse on upward scrolling. |
| Responsive composition | Dedicated desktop and mobile layouts, animated flavour navigation and handwritten accents. |
| Motion accessibility | Reduced-motion settings simplify major transitions. |

## Design gallery

### The origin story

![Beetroot origin chapter](docs/images/story-origin.png)

### Vegetable ribbons

![Mixed vegetable ribbons chapter](docs/images/mixed-story.png)

### Progressive jar filling

![Chips filling a transparent jar](docs/images/jar-filling.png)

### Mobile layout

<img src="docs/images/mobile.png" width="320" alt="Rootly mobile homepage">

## Technology

- **HTML5:** page structure and live text.
- **CSS3:** responsive layout, custom properties, animations and hover effects.
- **Vanilla JavaScript:** flavour state, gestures, scroll progress and animation coordination.
- **Canvas 2D:** jar rendering, chip accumulation, procedural ribbons and transitions. The packaging effect simulates depth; it is not a true 3D mesh.
- **Typography and artwork:** Clash Display (Fontshare), Dancing Script (Google Fonts), fallback fonts, and embedded AI-assisted concept imagery.

No package installation, build step, backend, API keys or user accounts are required to browse the site. Internet access is needed for the externally hosted fonts; fallback fonts are available.

## Run locally

Open the [live demo](https://rootly-veggie-chips.festivegnome64.chatgpt.site), or clone this repository:

```bash
git clone https://github.com/dhyey0051/rootly-veggie-chips.git
cd rootly-veggie-chips
```

Open `dist/index.html` directly in a modern browser. Alternatively, if Python 3 is installed, use a local static server:

```bash
python -m http.server 8000 --directory dist
```

Visit [http://localhost:8000](http://localhost:8000), select a flavour, explore the jar and scroll into its story.

## Repository structure

```text
rootly-veggie-chips/
├── dist/
│   └── index.html            # Website source and embedded visual assets
├── docs/
│   └── images/
│       ├── home.png
│       ├── story-origin.png
│       ├── mixed-story.png
│       ├── jar-filling.png
│       └── mobile.png
└── README.md
```

## Deployment

The approved website is deployed as a public static experience on ChatGPT Sites: [rootly-veggie-chips.festivegnome64.chatgpt.site](https://rootly-veggie-chips.festivegnome64.chatgpt.site).

## Project scope

Rootly is a branding and front-end demonstration. Product names, packaging and narrative copy are creative concept material. The website does not process real orders, payments or customer accounts.
