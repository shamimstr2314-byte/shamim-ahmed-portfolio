# Shamim Ahmed — Portfolio & Digital Headquarters

Redesigned personal portfolio and founder headquarters for **Shamim Ahmed**, crafted using the [unslop](https://github.com/heydamir/unslop) design workflow with interactive SVG motion-graphics charts built strictly from verified portfolio data.

## Highlights

- **Warm architectural palette:** Dark oiled walnut (`#161513`), uncoated cream (`#efe9de`), and brushed brass (`#c8a96e`), plus a light warm-paper toggle (`#f7f4ee`).
- **Strict 4px grid & typography:** Sentence-case UI, tabular monospace coordinates, single easing curve (`cubic-bezier(0.22, 1, 0.36, 1)`), and full `prefers-reduced-motion` support.
- **Interactive motion-graphics charts (100% real data):**
  - **Ecosystem Constellation:** Animated orbital SVG diagram connecting 7 live ventures with pause/resume, hover/keyboard readouts, and monograph drawers.
  - **Project Roadmap Execution Bars:** Status filters (`All`, `Live`, `In progress`, `Planned`) and expandable 4-milestone checklists preserved across replays.
  - **Archive Composition Ring Chart:** Animated SVG donut toggling between **All** (30 items) and **Lab** (8 entries).
  - **Six-Stage Horizon Trajectory Curve:** Smooth SVG Bézier path drawn on load with interactive stage scrubbing.
  - **Quote Library by Theme:** Ranked horizontal bar chart that filters and scrolls directly to matching quotes.
- **Live-site fixes applied:**
  - Solid opaque **Index** navigation overlay and **Search (`⌘K`)** modal (zero background bleed-through).
  - Reconciled counts (`7` published brands, `6` roadmap projects at `53%` average completion, `9` literary works, `8` Vision Lab entries, `18` quotes, `6` journal essays).
  - Removed dead `#` social links and broken `BlossomVault` 404 link; unified contact email (`shamimstr2314@gmail.com`).
  - Inline SVG monogram favicon (zero `/favicon.ico` 404 errors).
  - Zero horizontal overflow on mobile (`390px`+) and desktop (`1440px`+).

## Local Preview

Open `index.html` directly in any browser, or run a static server:

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

## Credit

Design workflow powered by **unslop** by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
