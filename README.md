# UK Degree Days & Gas Estimator

A self-contained, single-file browser web application for calculating **Heating Degree Days (HDD)** and **Cooling Degree Days (CDD)** and estimating weather-adjusted **gas consumption (kWh) and cost (£)** for any UK postcode.

**[Launch Live Web App →](https://yorkietyke.github.io/Degree-Days/)**

## Features

- **Offline Built-in Sample Dataset:** Includes 2,130 days of UK daily temperature data (`tmean`, `tmin`, `tmax`) from `2021-01-01` to `2026-10-31` so you can explore the dashboard immediately.
- **Live UK Weather Polling:** Fetch historical daily weather back to `1950-01-01` for any valid UK postcode via [Postcodes.io](https://postcodes.io/) and the [Open-Meteo Historical Weather API](https://open-meteo.com/).
- **Flexible Timescale Views:**
  - Full Years (complete years with ≥ 365 days)
  - YTD Comparison (like-for-like against the latest year's date cutoff)
  - Heating Season (Oct–Apr)
  - Single Month Across Years
  - Custom Date Range (with daily temperature line chart)
- **Configurable Degree Days & Gas Model:** Adjust base temperature (`5–30 °C`, default `15.5 °C`), HDD/CDD mode, daily formula (`24h Mean` or `(Max + Min) / 2`), base year, annual heating and cooking/water baseload kWh, and gas price (`p/kWh`).
- **Interactive Charts, Light/Dark Theme, Monthly Matrix & CSV Export:** Hover tooltips on HTML5 Canvas charts, automatic/manual Light & Dark mode, a live 12-month × multi-year degree-day matrix, and one-click CSV download.

## Quick Start

- **Use Online:** Open the live web app directly at **[yorkietyke.github.io/Degree-Days](https://yorkietyke.github.io/Degree-Days/)**.
- **Use Locally:** Download or clone this repository and open [`index.html`](index.html) in any modern web browser — no build step, dependencies, or local server required.

## Repository Contents

| File | Description |
| :--- | :--- |
| [`index.html`](index.html) | Self-contained UK Degree Days & Gas Estimator web app (GitHub Pages entry point) |
| [`USER_MANUAL.md`](USER_MANUAL.md) | Full user manual and calculation reference (Markdown) |
| [`USER_MANUAL.pdf`](USER_MANUAL.pdf) | Printable 5-page user manual (PDF) |

## Documentation

For detailed instructions on all controls, formulas, calibration, CSV export columns, and troubleshooting, see the **[User Manual (Markdown)](USER_MANUAL.md)** or **[User Manual (PDF)](USER_MANUAL.pdf)**.

## Data Sources

- **UK Postcode Geocoding:** [Postcodes.io](https://postcodes.io/) (`api.postcodes.io`)
- **Historical Daily Weather:** [Open-Meteo Historical Weather API](https://open-meteo.com/) (`archive-api.open-meteo.com`, `Europe/London` timezone)
