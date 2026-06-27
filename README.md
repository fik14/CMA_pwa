# Land CMA

An installable, offline-capable comparable market analysis calculator for land. It supports subject-property details, up to five comparable transactions, configurable adjustment bands, time-value adjustments, and JSON/CSV export.

**Project status:** Preserved and maintained only for compatibility or security fixes. Version 2.5.0 was published in October 2025.

## Live app

https://fik14.github.io/CMA_pwa/

## Features

- Subject and comparable-property data entry
- Regional adjustment presets
- Location, access, utilities, zoning, tenure, size, site, and frontage adjustments
- Time-value adjustment modes
- Average, median, standard deviation, and confidence indicators
- Save and restore working data as JSON
- CSV export
- Installable progressive web app with offline fallback

## Important limitation

This is a calculation aid, not a certified valuation system. Adjustment assumptions and outputs should be independently checked before use in professional, financial, or legal decisions.

## Privacy

Calculations and imported files remain in the browser. The app has no backend, accounts, analytics, or external runtime dependencies.

## Local use

Serve the repository with any static HTTP server, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Repository notes

The application is intentionally kept as a compact, dependency-free HTML/CSS/JavaScript project for long-term preservation. No open-source licence is granted.
