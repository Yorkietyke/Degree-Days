# UK Degree Days & Gas Estimator — User Manual

## 1. Overview

The **UK Degree Days & Gas Estimator** (`index.html`) is a 100% self-contained, browser-based Progressive Web App (PWA) for calculating **Heating Degree Days (HDD)** and **Cooling Degree Days (CDD)**, estimating weather-adjusted **gas consumption and bills**, forecasting **upcoming 7–14 day heating costs**, comparing **boiler upgrades vs. heat pumps** (with UK tariff presets and gas standing charge removal), comparing **two UK postcodes**, and tracking **weather-normalised heating efficiency** and **long-term climate trends**.

### Key Capabilities
- **Works 100% Offline Out of the Box:** All CSS and JavaScript are self-contained with zero external script dependencies, an installable PWA Service Worker (`sw.js`), and a built-in UK daily temperature sample cache covering **2021-01-01 to 2026-10-31** (2,130 days).
- **Live UK Weather Polling & 7–14 Day Forecast:** Fetch historical daily weather back to **1950-01-01** for *any* valid UK postcode via [Postcodes.io](https://postcodes.io/) and the [Open-Meteo Historical Weather API](https://open-meteo.com/) (with **Poll To Date** defaulting to today), plus upcoming **7- or 14-day heating forecasts** via the [Open-Meteo Forecast API](https://open-meteo.com/).
- **Flexible Timescale Analysis:** Compare full calendar years, Year-to-Date (YTD) like-for-like periods, UK heating seasons (Oct–Apr), individual months across years, or any custom date range.
- **Gas Bill, UK Tariff Presets & System Comparison:** Model heating gas, cooking/water baseload, unit tariff (`p/kWh`), daily standing charge (`p/day`), switch between UK tariff presets, and compare your current boiler against a higher-efficiency boiler or heat pump (SCOP) — including optional **gas standing charge removal** savings when disconnecting gas.
- **Two-Postcode Comparison (A vs. B):** Compare degree days, mean temperatures, elevation, gas heating differences (`kWh` & `£`), and heat pump electricity differences (`kWh` & `£`) side-by-side for two UK postcodes.
- **Long-Term Climate Trend Line & Extreme-Year Stats:** Overlay a rolling-average trend line on multi-year charts and view coldest/mildest periods, extreme spread, and long-term linear trend (`%` and `DD/decade`).
- **Actual vs. Expected Efficiency Tracker:** Enter actual gas consumption per period to measure weather-normalised performance (`kWh / DD`) and percentage variance against the weather model.
- **Saved Settings, Themes & Exports:** Automatically saves settings and actuals in your browser's `localStorage`, supports Light & Dark mode, and exports Period Breakdown CSV, Comparison CSV, Monthly Matrix CSV, and Chart PNG images.

---

## 2. Getting Started

No installation, build step, or local server is required.

- **Online:** Open the live web app at **[yorkietyke.github.io/Degree-Days](https://yorkietyke.github.io/Degree-Days/)**.
- **Install as Web App (PWA):** In Chrome on Chromebook, desktop, or mobile, click the **Install** icon in the address bar (or menu → **Install UK Degree Days & Gas Estimator**) to add it to your launcher with its custom app icon.
- **Locally:** Download or locate `index.html` and open it directly in any modern desktop or mobile web browser (Chrome, Edge, Firefox, or Safari).

The dashboard loads immediately using the **Built-in Cache** UK sample dataset. Enter any UK postcode and click **Fetch Live Weather Data** to load historical weather and an automatic 7–14 day forecast for your location.

> **Note on Internet Access:** Because all styling and code are self-contained and cached by the Service Worker, the app works **100% offline** with the built-in dataset. An internet connection is only required when fetching live historical weather or forecasts.

---

## 3. Interface & Controls

### 3.1 Header Bar
- **Data Source Badge:** Displays `Built-in Cache` when using the embedded UK sample dataset, or `Live API` after syncing live weather data.
- **Location Subtitle:** Shows the active dataset summary, or — once polled live — the resolved place name, postcode, latitude/longitude, elevation (m), date range, and total number of days loaded.
- **Reset Settings:** Clears saved preferences and actuals from `localStorage` and restores factory defaults.
- **Dark Mode / Light Mode:** Switches between Light and Dark themes (defaults to your system preference and remembers your choice).
- **Export CSV:** Downloads the currently displayed Period Breakdown table (including standing charges, estimated bills, and any entered actuals) as a `.csv` file.

---

### 3.2 Live Data Source & Two-Postcode Comparison Bar
Poll historical daily temperatures for any UK location, or compare two UK postcodes side-by-side:

| Control | Default | Description |
| :--- | :--- | :--- |
| **UK Postcode (Location A)** | *(empty)* | Primary UK postcode (e.g., `SW1A 1AA`; spaces handled automatically and format-validated locally before fetching). Resolved to latitude/longitude via `api.postcodes.io`. |
| **Poll From Date** | `2021-01-01` | Start date of the historical archive request (earliest supported: `1950-01-01`). |
| **Poll To Date** | *(Current date)* | Automatically defaults to today's local date (`YYYY-MM-DD`). |
| **Fetch Live Weather Data** | — | Queries Postcodes.io and Open-Meteo Archive (`Europe/London` timezone) for Location A (and Location B if entered), automatically fetches the 7–14 day forecast, and refreshes all charts and tables. |
| **Reset Cache** | — | Restores the built-in UK sample dataset for Location A. |
| **Compare Postcode (Location B)** | *(empty)* | Optional second UK postcode. Click **Compare Postcodes (A vs B)** to compare degree days, gas heating (`kWh` & `£`), and heat pump electricity (`kWh` & `£`) side-by-side for the same home thermal profile. Click **Clear B** to return to single-location mode. |

---

### 3.3 Timescale Controls

| View Mode | Description |
| :--- | :--- |
| **Full Years** | Compares every complete calendar year in the dataset (years with at least 365 days). |
| **YTD Comparison (Same Days as Latest Year)** | Compares every available year from `01-01` through the `MM-DD` of the latest date in the dataset, providing a fair like-for-like year-to-date comparison. |
| **Heating Season (Oct–Apr)** | Groups data into winter heating seasons running from **1 October** of year *N* through **30 April** of year *N+1* (labelled e.g. `2021/22`, `2022/23`). |
| **Single Month Across Years** | Reveals a **Month** dropdown (`January`–`December`) to compare the same calendar month across every year in the dataset. |
| **Custom Date Range** | Reveals **Start Date** and **End Date** pickers (constrained to the loaded dataset bounds) to inspect a single arbitrary period and plot daily temperatures. |

---

### 3.4 Degree Day Parameters

| Control | Range / Options | Default | Description |
| :--- | :--- | :--- | :--- |
| **Base Temperature** | Slider: `10`–`22 °C`<br>Input: `5`–`30 °C`<br>Step: `0.5 °C` | `15.5 °C` | Outdoor threshold temperature at which heating (or cooling) is needed. `15.5 °C` is the UK standard. |
| **Type** | `Heating (HDD)`<br>`Cooling (CDD)` | `Heating (HDD)` | Switch between Heating Degree Days and Cooling Degree Days. |
| **Daily Formula** | `24h Mean`<br>`(Max + Min) / 2` | `24h Mean` | Selects whether daily temperature $T$ uses the 24-hour mean (`temperature_2m_mean`) or the midpoint of `tmin` and `tmax`. |

---

### 3.5 Gas Baseline Model

| Control | Default | Description |
| :--- | :--- | :--- |
| **Base Year** | `2022` | Reference full year used to establish your property's heating intensity (`kWh / DD`) and baseline comparison line. |
| **Gas Price (p/kWh)** | `6.95` | Unit gas rate in pence per kWh. |
| **Base Heating (kWh/yr)** | `12000` | Annual space-heating gas consumption in the Base Year. Scales proportionally with degree days. |
| **Cooking/Water (kWh/yr)** | `2000` | Weather-independent annual baseload gas consumption. Pro-rated linearly by period length (`days / 365`). |
| **Standing Charge (p/day)** | `31.65` | Daily UK gas standing charge in pence/day, pro-rated by period days and added to estimated bills. |

---

### 3.6 Heating System Comparison (Boiler Upgrade vs. Heat Pump & UK Tariff Presets)
Estimates annual base-year heating energy and running cost when moving from your current boiler to either a **Heat Pump (SCOP)** or a **New Boiler (%)**:

| Control | Default | Description |
| :--- | :--- | :--- |
| **UK Tariff Preset** | `Ofgem Standard` | Quick presets that populate Gas Price, Electricity Price, and Gas Standing Charge: **Ofgem Standard** (`6.95p / 23.15p / 31.65p`), **Heat Pump / Cosy Blended** (`6.95p / 17.50p / 31.65p`), **Off-Peak / E7 Blended** (`6.95p / 19.00p / 31.65p`), and **Low Fixed / Agile Blended** (`6.20p / 16.00p / 29.50p`). Automatically switches to **Custom** when you edit prices manually. |
| **Current Boiler Eff. (%)** | `88` | Estimated seasonal efficiency of your current gas boiler (`50–100%`), used to derive useful heat output. |
| **Compare Target** | `Heat Pump (SCOP)` | Choose between `Heat Pump (SCOP)` and `New Boiler (%)`. |
| **Heat Pump SCOP / New Boiler Eff.** | `3.5` / `94` | Seasonal Coefficient of Performance (for heat pumps) or efficiency `%` (for a replacement boiler). |
| **Electricity Price (p/kWh)** | `23.15` | Unit electricity tariff used when comparing against a heat pump. |
| **Include gas standing charge saving** | *Checked* | Shown in Heat Pump mode. Adds the annual saving from disconnecting your gas meter (`Standing Charge × 365 / 100`, e.g., `£116/yr` at `31.65p/day`) into the headline annual savings summary. |

---

## 4. Understanding the Outputs

### 4.1 Two-Postcode Comparison Panel (When Location B Is Loaded)
Appears automatically when a second postcode is compared, applying your home's calibrated heating intensity (`kWh / DD`) from Location A to Location B's matched weather dates:
- **4 Comparison KPI Cards:** Degree Days difference (`B vs A`) & mean temperature difference, **Gas Heating Diff** (`kWh` & `£`), **Heat Pump Diff** (`kWh elec` & `£` at your SCOP and electricity price), and side-by-side **Heating Cost (`A → B`)** for both Gas and Heat Pump.
- **Side-by-Side Period Table:** Shows matched periods for Location A vs. Location B with DD difference, Gas difference (`kWh & £`), and Heat Pump difference (`kWh & £`).
- **Export Comparison CSV:** Downloads `degree_days_compare_<A>_vs_<B>_<baseTemp>C.csv`.

### 4.2 KPI Summary Cards
- **Multi-Period Modes:** Displays **Base** (DD, total kWh & bill), **Peak** (DD, total kWh & bill), **Latest** (heating kWh & % vs. base), and **Net Extra vs Base** (cumulative kWh & £ across non-base periods).
- **Custom Date Range Mode:** Displays **Selected Days** (total & active DD days), **Total HDD/CDD** (with mean °C), **Est. Heating Gas**, and **Est. Total Bill** (including standing charge).

### 4.3 Upcoming 7–14 Day Heating Forecast (Open-Meteo)
Projects expected heating demand and running costs for the next **7 Days** or **14 Days** for your Location A postcode (auto-fetched when you sync live weather, or on demand via **Fetch Forecast**):
- **4 Forecast KPI Cards:** **Next 7/14 Days HDD/CDD** (with average temperature), **Projected Gas Bill** (heating + baseload kWh + standing charge), **Projected Heat Pump** (`kWh` electricity & `£` at your active SCOP and electricity rate), and **Coldest Forecast Day** (or Warmest in CDD mode).
- **Daily Breakdown Table:** Lists each upcoming date with `Min / Mean / Max (°C)`, Degree Days, Est. Gas (`kWh`), Est. Gas Cost (`£`), and Heat Pump (`kWh / £`). Updates live whenever you change Base Temp, tariffs, or SCOP.

### 4.4 Interactive Chart, Trend Line, Climate Stats & PNG Export
- **Multi-Period Bar Chart:** Toggle between **Degree Days**, **Est. Gas (kWh)**, and **Heat Pump (kWh)**. To keep long multi-year spans clean and readable without overlapping text, year labels below columns and totals above columns are omitted — **hover over any column** to see the full tooltip with period, degree days, estimated gas, and heat pump figures.
- **Paired Comparison Bars:** When Location B is loaded, paired side-by-side bars compare Location A (blue) vs. Location B (amber) with hover tooltips for both.
- **Rolling Average Trend Line (`Trend Line` checkbox):** In single-location multi-period views (4+ periods), overlays an amber rolling-average trend curve (`5-period` window, or `10-period` for 15+ periods).
- **Climate Extreme & Trend Stats Strip:** Displayed below the bar chart whenever 2+ periods are shown, highlighting **Coldest Period** (or Hottest in CDD mode), **Mildest Period**, **Extreme Spread** (`DD` & `%`), and **Long-Term Trend** (linear regression `%` change, `DD/period`, and `DD/decade` when 4+ periods are loaded).
- **Custom Date Range Line Chart:** Plots daily temperature against a dashed Base Temperature line (and overlays Location B's daily temperature when comparing two postcodes).
- **Save PNG:** Downloads the current chart rendered on a solid theme background as `degree_days_chart_<timescale>_<baseTemp>C.png`.

### 4.5 Period Breakdown & Actuals Tracker
Shows each period's days, mean temperature, degree days, estimated heating gas, total gas, **Est. Bill (£)** (unit cost + standing charge), and variance vs. base.
- **Actual Gas (kWh):** Enter your actual metered gas usage for any period (saved automatically in `localStorage`).
- **Actual vs Model:** Instantly shows your percentage variance vs. the weather-adjusted model and your actual weather-normalised efficiency (`kWh / DD`, excluding baseload). Negative percentages (green) indicate better-than-expected efficiency.

### 4.6 Monthly Degree Days Matrix & Matrix CSV Export
Displays a 12-month (`Jan`–`Dec`) × all-available-years grid with a **Total** row (partial years marked `*`). Click **Export Matrix CSV** to download `degree_days_matrix_<ddType>_<baseTemp>C.csv`.

---

## 5. Calculation Methodology & Formulas

- **Daily Temperature ($T_d$):** $T_{\text{mean}}$ (`24h Mean`) or $(T_{\min} + T_{\max}) / 2$ (`Midpoint`).
- **Daily Degree Days:** $\text{HDD}_d = \max(0, T_{\text{base}} - T_d)$ or $\text{CDD}_d = \max(0, T_d - T_{\text{base}})$.
- **Heating Intensity:** $\text{Intensity} = \text{Base Heating} / \text{DD}_{\text{base year}}$.
- **Estimated Heating & Baseload Gas:** $\text{Heating} = \text{DD}_{\text{period}} \times \text{Intensity}$; $\text{Baseload} = \text{Cooking/Water} \times (\text{Days}/365)$.
- **Estimated Bill (£):** $\text{Bill} = (\text{Total Gas} \times \text{Gas Price} + \text{Days} \times \text{Standing Charge}) / 100$.
- **Boiler vs. Heat Pump:** $\text{Useful Heat} = \text{Base Heating} \times (\text{Boiler Eff.} / 100)$; Heat Pump Electricity $= \text{Useful Heat} / \text{SCOP}$; optional annual gas standing charge saving $= (\text{Standing Charge} \times 365) / 100$; New Boiler Gas $= \text{Useful Heat} / (\text{New Eff.} / 100)$.
- **Two-Postcode Comparison:** Uses the building's calibrated $\text{Intensity}$ from Location A across matched dates in Location B: $\Delta\text{Gas} = (\text{DD}_B - \text{DD}_A) \times \text{Intensity}$, $\Delta\text{Heat Pump Elec} = \Delta\text{Gas} \times (\text{Boiler Eff.} / 100) / \text{SCOP}$.
- **Long-Term Trend:** Ordinary least-squares (OLS) linear regression across displayed periods for overall `%` change and `DD/decade`, paired with a 5- or 10-period centred rolling average on the chart.
- **Weather-Normalised Actual Intensity:** $\max(0, \text{Actual Gas} - \text{Baseload}) / \text{DD}_{\text{period}}$.

---

## 6. Exporting Data

- **Period Breakdown CSV (`Export CSV`):** Downloads `degree_days_<timescale>_<baseTemp>C.csv` with 15 columns: `Period`, `Days`, `MeanTempC`, `DegreeDays`, `HeatingKwh`, `BaseloadKwh`, `TotalGasKwh`, `StandingChargeGBP`, `EstBillGBP`, `ExtraVsBaseKwh`, `ExtraVsBasePct`, `ExtraCostGBP`, `ActualGasKwh`, `ActualVsModelPct`, `ActualKwhPerDD`.
- **Two-Postcode Comparison CSV (`Export Comparison CSV`):** Downloads `degree_days_compare_<A>_vs_<B>_<baseTemp>C.csv` with matched days, temperatures, degree days, gas heating, heat pump electricity, and cost differences.
- **Monthly Matrix CSV (`Export Matrix CSV`):** Downloads `degree_days_matrix_<ddType>_<baseTemp>C.csv`.
- **Chart Image (`Save PNG`):** Downloads `degree_days_chart_<timescale>_<baseTemp>C.png`.
- All CSV exports automatically neutralise leading spreadsheet formula characters (`=`, `+`, `-`, `@`, tab, CR) on non-numeric text fields.

---

## 7. Built-in Dataset, Privacy, APIs & Security

- **Built-in Cache:** UK sample dataset covering `2021-01-01` to `2026-10-31` (2,130 daily records of `[tmean, tmin, tmax]`).
- **Local Privacy:** Settings and entered actuals are stored only in your own browser's `localStorage` and are never transmitted to any server.
- **Live APIs Used:** `api.postcodes.io` (UK postcode geocoding), `archive-api.open-meteo.com` (historical daily weather), and `api.open-meteo.com` (7–14 day weather forecast), all in `Europe/London` timezone with 15-second request timeouts and UK postcode format pre-validation.
- **Security:** Enforces a strict Content Security Policy (CSP) with zero third-party JavaScript dependencies, HTML escaping on all dynamic labels, prototype-safe storage handling, CSV formula neutralisation, and a scope-isolated offline Service Worker (`sw.js`).
