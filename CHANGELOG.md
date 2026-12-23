# Changelog

Version numbers match the published claude.ai artifact versions.

| Version | Date | Changes |
|---|---|---|
| v43 | 2026-12-23 | Light mode is now the default on the landing page, atlas and primer (dark is remembered if chosen) |
| v41 | 2026-12-21 | Copyright: now © 2026 Mohan Boggara, all rights reserved (was MIT code, CC BY-NC 4.0 content). Footers and the landing page's About card say so; licence links removed. Data sources and caveats moved to DATA-NOTES.md. Map credits unchanged |
| v40 | 2026-11-23 | New home: https://cheme-cooks.ekaneka.org/ (Cloudflare Pages); GitHub Pages copy kept in parallel for now. Official (canonical) and share-preview addresses moved to the new domain. No links to GitHub on any page: licence links now go to opensource.org and creativecommons.org |
| v39 | 2026-11-11 | Anonymous visit counting with GoatCounter (chemecooks.goatcounter.com) on the landing page, atlas and primer; action counts for dishes opened, cook mode, Cards/Plan/Pantry views, ChemE index, Kids lab and What-is-ChemE links; privacy note in all footers |
| v38 | 2026-11-05 | Publishing fixes: removed links to unreleased atlases (Hindu Festivals Atlas from festival tags; Tea and Coffee atlases from drink pages). They now show only when a released atlas URL is set in `meta.js` / `meta-b4.js`. AI-assistance note credits Claude and ChatGPT (landing page, primer, and new on the atlas footer). Share images `og-dosa.png` and `og-cheme.png` are now committed (they were excluded by `*.png` in `.gitignore`, so share previews had no picture) |
| v37 | 2026-11-02 | Fix: pencil sketches were blank on iPhone browsers. The dosa plant and the 13 primer sketches are now pre-rendered images (dark and light, made by mksketches.js) that the theme switch swaps; inline SVG kept as the editable source |
| v36 | 2026-10-30 | Atlas: Masala Dosa's Recipe and ChemE tabs end with a pencil filter-coffee card ("best with filter coffee…") that opens the Filter Coffee page |
| v35 | 2026-10-30 | Dosa sketch: a filter coffee (tumbler and davara) beside the finished dosa; share image updated |
| v34 | 2026-10-27 | Tagline now "Exploring India's food through a chemical engineer's perspective" (headline, page title, share cards, preview image); removed the faint duplicate "ghost" layer of the dosa sketch, which Safari drew as grey boxes with stray text |
| v33 | 2026-10-26 | Share previews: Open Graph and X card tags on the landing page, atlas and primer; preview images og-dosa.png (dosa plant sketch) and og-cheme.png, made by mkog.js |
| v32 | 2026-10-26 | Links to the ChemE primer from across the site: atlas toolbar button (What is ChemE?), concept index (plus per-concept "basics, sketched" links to the matching sketch), every dish's ChemE tab, How it works, Kids lab, ingredient cards, the meal-planner batch-plant view and the tour; landing page Four ways in, dosa lens and footer. In the Claude-hosted copy the links open the live site in a new tab |
| v31 | 2026-10-26 | Dark mode is now the default (light remembered if chosen); new page /cheme/ "What is chemical engineering?" with 12 pencil-sketched concepts tied to kitchen examples and atlas dishes; landing headline now "India's food, mapped and explored through a chemical engineer's eyes"; deep-dive link and nav item on the landing page |
| v30 | 2026-10-26 | Fix: pencil sketch drew blank on phones (Safari); simplified the pencil-grain filter |
| v29 | 2026-10-26 | Landing page: pencil process-flow sketch (masala dosa as a chemical plant) at the top of the ChemE twist section; follows light/dark; swipeable on phones |
| v28 | 2026-10-26 | Light/dark switch on the landing page and in the atlas toolbar (remembered across both); atlas toolbar wraps on phones so every button stays reachable |
| v27 | 2026-10-26 | Landing page (Field notebook style) at the site root with live map, five-lens dish preview, fermentation slider, navigation guide; atlas moved to /atlas/; five-step first-visit tour (replay from How it works); #kids and #labs deep links; charset and mobile viewport for the standalone page |
| v26 | 2026-10-26 | Dark mode: readable text in the ingredient "ChemE bit" box and the planner's "Start ahead" box |
| v25 | 2026-10-26 | Copyright holder set to Mohan Boggara (Personal) in licences and footer |
| v24 | 2026-10-25 | India's external boundary as per Survey of India (states clipped to it; Lakshadweep restored); licences (MIT code, CC BY-NC 4.0 content); README; GitHub Pages build in `docs/` |
| v23 | 2026-10-25 | Quality pass: one rule for drink Nutri-Scores (2017: drinks >80% milk scored as food); fixed a script error on the Health tab of lab dishes; integrity and link checks |
| v22 | 2026-10-25 | Kids lab: 12 predict-try-explain kitchen experiments |
| v21 | 2026-10-25 | 11 new ChemE deep dives and labs (17 total); kitchen temperature setting scales ferment times in the planner |
| v20 | 2026-10-25 | Ingredient & Spice Atlas (62 cards) and pantry mode ("what can I cook?") |
| v19 | 2026-10-25 | Meal plan view with ChemE kitchen scheduler (Gantt, bottleneck, cook-the-meal), servings scaling, multiple timers, shopping list, weekend prep session |
| v18 | 2026-10-25 | 286 dishes: savoury snack types, dish variants with variant search, Northeast Hindu non-veg dishes; non-Hindu pork dishes removed |
