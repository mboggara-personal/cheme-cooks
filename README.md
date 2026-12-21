# ChemE Cooks: an Indian Food Atlas

An interactive atlas of 286 Indian dishes on a map of India, each with a recipe written for the atlas, a Nutri-Score, Ayurvedic notes, a sourced history and, for many, a chemical-engineering deep dive.

**Live site:** https://cheme-cooks.ekaneka.org/ (landing page) · the atlas itself is at https://cheme-cooks.ekaneka.org/atlas/ · served by Cloudflare Pages from this repo's `docs/`; the GitHub Pages address serves the same site for now

## What's inside

- **Map, cards and trails:** dishes pinned to their places, filters by diet (veg, non-veg, fish, egg, Jain, vrat), meal, region, Nutri-Score, dosha, kitchen and festival; themed food trails.
- **Recipes:** servings scaling, cook mode with several timers, variants of each dish.
- **Meal plan:** a week planner with hands-on time budgets, a ChemE kitchen scheduler (backward list scheduling with your hands, burners and oven as constraints), shopping list and weekend prep session.
- **Pantry:** an ingredient and spice atlas (62 cards) and "what can I cook with what I have".
- **ChemE labs:** 17 interactive deep dives (fermentation, pressure cooking, syrups, frying, filtration, extraction, radiation, diffusion, freezing and more).
- **Kids lab:** 12 predict-try-explain kitchen experiments.
- **Thali builder, passport and a guess-the-origin game.**

## Build

The site is a single HTML page assembled from the source files:

```
python3 build.py
```

This writes `docs/index.html` (the landing page), `docs/cheme/index.html` (the "What is chemical engineering?" explainer, from `cheme.html`), `docs/atlas/index.html` (the atlas, served by GitHub Pages) and `cheme-cooks-atlas.html`. The landing page's map and counts come from `node mklanding.js` (re-run it after adding dishes). Share-preview images (`docs/og-*.png`, used by LinkedIn, X and others) come from `node mkog.js`. After editing any pencil sketch in `landing.html` or `cheme.html`, run `node mksketches.js`: it re-renders the sketches to `docs/sketches/*.webp` (some phone browsers cannot draw the SVG pencil effect) and rebuilds. No dependencies beyond Python 3. Progress (passport, plan, pantry) is stored in the visitor's own browser.

## Copyright

© 2026 Mohan Boggara. All rights reserved. See [LICENSE](LICENSE). Map data, libraries and fonts keep their own licences; these, the data sources and the caveats are in [DATA-NOTES.md](DATA-NOTES.md).

The map shows India's external boundaries as per the Survey of India, simplified for display and not to scale.

## Visitor counts

The site counts visits anonymously with [GoatCounter](https://www.goatcounter.com/) (no cookies, no personal data). Actions inside the atlas (dish opened, cook mode, views, labs, Kids lab) are sent as events through `track()` in `tour.js`. To stop counting your own visits in a browser, open the site once with `#toggle-goatcounter` at the end of the address.
