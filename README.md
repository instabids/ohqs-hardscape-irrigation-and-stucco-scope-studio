# OHQS Hardscape, Irrigation & Stucco Adaptive Scope Studio (`v1.1.0`)

Offline-first, zero-cookie, zero-fetch, zero-`innerHTML` **Retaining Wall, Sprinkler/Irrigation, Stucco Repair & Exterior Hardscape Adaptive Scope Studio** powered by **Open Home Quote Standard (OHQS) `v1.16.0`**:

- **All `91/91` Published Adaptive Trade Packs (`89` Live 5-Module Packs):** Spotlights Wave 23 (`retaining_wall.installation`, `sprinkler_system.installation`, `sprinkler_system.repair`, `stucco.repair`) plus companion hardscape, concrete, drainage, and landscape trades (`french_drain.installation`, `concrete_leveling.repair`, `artificial_turf.installation`, `lawn_mowing.maintenance`, `fence.installation`, `asphalt_driveway.replacement`) and every published OHQS `v1.16.0` pack.
- **`77/77` Flagship Municipal `.gov` Permit Overlays (`45` U.S. States + DC / `63` Cities, incl. Phoenix, AZ & Tampa, FL):** Automatically hides heavy municipal permit checklists on light/low-permit service packs (`sprinkler_system.repair`, `lawn_mowing.maintenance`) while surfacing dated `.gov` overlays for structural retaining walls (`retaining_wall.installation`) with a 1-tap toggle.
- **4 Pure-Math Outdoor & Masonry Sizing Helpers (Zero Invented Prices):** Retaining wall block & gravel base estimator, sprinkler zone GPM & head-spacing layout, stucco 3-coat bag estimator, and drainage trench gravel & perforated-pipe calculator.
- **1-Tap `Send to Any Contractor` Exports:** Print/PDF (`@media print`), Markdown (`.md`), CSV (`.csv`), and JSON (`.json`) anonymous `Bidder A / Bidder B / Bidder C` comparison packets.

## Live Studio

- **GitHub Pages:** <https://instabids.github.io/ohqs-hardscape-irrigation-and-stucco-scope-studio/>

## Local Verification

```bash
python3 scripts/sync_hardscape_data.py
python3 tests/validate_hardscape_studio.py
```

## License

- Studio source code (`site/index.html`, `scripts/`, `tests/`): **MIT License** ([LICENSE](./LICENSE))
- Bundled OHQS `v1.16.0` trade packs & municipal `.gov` overlays (`site/hardscape-data.js`): **CC BY 4.0** ([DATA-LICENSE.md](./DATA-LICENSE.md))

*Disclaimer: Municipal permit summaries are informational public-record excerpts only and are not legal advice. InstaBids does not check, verify, or require contractor licenses or insurance.*
