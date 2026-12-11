# UK Degree Days & Gas Estimator

A self-contained, single-file browser web application for calculating **Heating Degree Days (HDD)** and **Cooling Degree Days (CDD)**, estimating weather-adjusted **gas bills (kWh & £)**, comparing **boilers vs. heat pumps**, and tracking **weather-normalised heating efficiency** for any UK postcode.

**[Launch Live Web App →](https://yorkietyke.github.io/Degree-Days/)**

## Features

- **100% Self-Contained & Offline-Ready:** Zero external scripts or stylesheets, strict Content Security Policy (CSP), and a built-in 2,130-day UK sample temperature cache (`2021-01-01` to `2026-10-31`).
- **Live UK Weather Polling:** Fetch historical daily weather back to `1950-01-01` for any valid UK postcode via [Postcodes.io](https://postcodes.io/) and the [Open-Meteo Historical Weather API](https://open-meteo.com/) with an auto-updating end date.
- **Flexible Timescale Views:**
  - Full Years (complete years with ≥ 365 days)
  - YTD Comparison (like-for-like against the latest year's date cutoff)
  - Heating Season (Oct–Apr)
  - Single Month Across Years
  - Custom Date Range (with daily temperature line chart)
- **Gas Bill & Standing Charge Model:** Adjust base temperature (`5–30 °C`, default `15.5 °C`), HDD/CDD mode, daily formula (`24h Mean` or `(Max + Min) / 2`), base year, annual heating & cooking/water kWh, unit price (`p/kWh`), and daily standing charge (`p/day`).
- **7–14 Day Heating Forecast:** Fetch upcoming 7- or 14-day daily temperature forecasts from the [Open-Meteo Forecast API](https://open-meteo.com/) for your UK postcode to project expected degree days, gas kWh & cost, heat pump kWh & cost, and coldest upcoming day.
- **Two-Postcode Comparison (A vs. B):** Enter two UK postcodes to compare degree days, mean temperature, elevation, **gas heating difference (kWh & £)**, and **heat pump electricity difference (kWh & £)** side-by-side with paired charts and CSV export.
- **Boiler vs. Heat Pump & UK Tariff Presets:** Compare your current boiler efficiency against a boiler upgrade or heat pump (SCOP) with quick UK tariff presets (Ofgem Standard, Heat Pump / Cosy, Off-Peak / E7, Low Fixed), optional **gas standing charge removal** savings when disconnecting gas, and chart views for **Degree Days**, **Est. Gas (kWh)**, and **Heat Pump (kWh)**.
- **Long-Term Climate Trend Line & Extreme-Year Stats:** Overlay a rolling-average trend line on multi-year charts and inspect coldest/mildest periods, extreme spread, and long-term linear trend (`%` and `DD/decade`).
- **Actual vs. Model Efficiency Tracker:** Enter actual gas meter readings per period to see weather-normalised efficiency (`kWh / DD`) and percentage variance against expected usage.
- **Installable PWA, Saved Settings, Light/Dark Theme & Exports:** Installable on Chromebook/desktop/mobile with custom icons and offline Service Worker, persists settings locally in `localStorage`, supports Light & Dark themes, and exports Period, Comparison, and Monthly Matrix CSVs plus Chart PNG images.

## Quick Start

- **Use Online:** Open the live web app directly at **[yorkietyke.github.io/Degree-Days](https://yorkietyke.github.io/Degree-Days/)**.
- **Use Locally:** Download or clone this repository and open [`index.html`](index.html) in any modern web browser — no build step, dependencies, or local server required.

## Repository Contents

| File | Description |
| :--- | :--- |
| [`index.html`](index.html) | Self-contained UK Degree Days & Gas Estimator web app (GitHub Pages entry point) |
| [`USER_MANUAL.md`](USER_MANUAL.md) | Full user manual and calculation reference (Markdown) |
| [`USER_MANUAL.pdf`](USER_MANUAL.pdf) | Printable user manual (PDF) |
| [`LICENSE`](LICENSE) | MIT License |

## Documentation

For detailed instructions on all controls, formulas, calibration, exports, and troubleshooting, see the **[User Manual (Markdown)](USER_MANUAL.md)** or **[User Manual (PDF)](USER_MANUAL.pdf)**.

## Data Sources

- **UK Postcode Geocoding:** [Postcodes.io](https://postcodes.io/) (`api.postcodes.io`)
- **Historical Daily Weather:** [Open-Meteo Historical Weather API](https://open-meteo.com/) (`archive-api.open-meteo.com`, `Europe/London` timezone)
- **7–14 Day Weather Forecast:** [Open-Meteo Forecast API](https://open-meteo.com/) (`api.open-meteo.com`, `Europe/London` timezone)

## License

Released under the [MIT License](LICENSE).
