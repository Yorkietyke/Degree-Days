# UK Degree Days & Gas Estimator — User Manual

## 1. Overview

The **UK Degree Days & Gas Estimator** (`index.html`) is a self-contained, browser-based web application for calculating **Heating Degree Days (HDD)** and **Cooling Degree Days (CDD)** and estimating weather-adjusted **gas consumption and cost** across multiple years, heating seasons, or custom date ranges.

### Key Capabilities
- **Works Offline Out of the Box:** Ships with a built-in UK daily temperature sample cache covering **2021-01-01 to 2026-10-31** (2,130 days).
- **Live UK Weather Polling:** Fetch historical daily weather data back to **1950-01-01** for *any* valid UK postcode using [Postcodes.io](https://postcodes.io/) and the [Open-Meteo Historical Weather API](https://open-meteo.com/).
- **Flexible Timescale Analysis:** Compare full calendar years, Year-to-Date (YTD) like-for-like periods, UK heating seasons (Oct–Apr), individual months across years, or any custom date range.
- **Gas Consumption & Cost Modelling:** Calibrate a baseline year with your own annual heating and cooking/hot-water gas usage plus unit tariff (p/kWh) to estimate weather-driven variance in kWh and £.
- **Interactive Visualisations, Light/Dark Theme & CSV Export:** Dynamic HTML5 Canvas charts with hover tooltips, automatic/manual Light & Dark mode, a full Monthly Degree Days Matrix, and one-click CSV export.

---

## 2. Getting Started

No installation, build step, or local server is required.

- **Online:** Open the live web app at **[yorkietyke.github.io/Degree-Days](https://yorkietyke.github.io/Degree-Days/)**.
- **Locally:** Download or locate `index.html` and open it directly in any modern desktop or mobile web browser (Chrome, Edge, Firefox, or Safari).

The dashboard loads immediately using the **Built-in Cache** UK sample dataset. Enter any UK postcode and click **Fetch Live Weather Data** to load historical weather for your exact location.

> **Note on Internet Access:** An internet connection is only needed to load Tailwind CSS styling and to use the **Fetch Live Weather Data** feature. If you open the file inside a restricted or sandboxed preview pane, live API requests may be blocked; open the file directly in your browser for full live polling support.

---

## 3. Interface & Controls

### 3.1 Header Bar
- **Data Source Badge:** Displays `Built-in Cache` when using the embedded UK sample dataset, or `Live API` after syncing live weather data.
- **Location Subtitle:** Shows the active dataset summary, or — once polled live — the resolved place name, postcode, latitude/longitude, elevation (m), date range, and total number of days loaded.
- **Dark Mode / Light Mode:** Switches between Light and Dark themes (defaults to your system preference and remembers your choice).
- **Export CSV:** Downloads the currently displayed Period Breakdown table as a `.csv` file.

---

### 3.2 Live Data Source Bar
Poll historical daily temperatures for any UK location:

| Control | Default | Description |
| :--- | :--- | :--- |
| **UK Postcode** | *(empty)* | Any valid UK postcode (e.g., `SW1A 1AA`; spaces are handled automatically). Resolved to latitude/longitude via `api.postcodes.io`. |
| **Poll From Date** | `2021-01-01` | Start date of the historical archive request (earliest supported: `1950-01-01`). |
| **Poll To Date** | `2026-11-14` | End date of the historical archive request. |
| **Fetch Live Weather Data** | — | Queries Postcodes.io and Open-Meteo Archive (`Europe/London` timezone) and refreshes all charts and tables. |
| **Reset Cache** | — | Restores the built-in UK sample dataset immediately. |

A status indicator in the top-right corner of this panel reports progress (e.g., resolving postcode, fetching archive, number of days synced, or any error message).

---

### 3.3 Timescale Controls
Choose how the loaded daily weather data is grouped and compared:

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
| **Base Temperature** | Slider: `10`–`22 °C`<br>Input: `5`–`30 °C`<br>Step: `0.5 °C` | `15.5 °C` | The outdoor threshold temperature at which heating (or cooling) is assumed to be needed. `15.5 °C` is the standard UK heating base temperature. |
| **Type** | `Heating (HDD)`<br>`Cooling (CDD)` | `Heating (HDD)` | Switch between Heating Degree Days (cold weather demand) and Cooling Degree Days (warm weather demand). |
| **Daily Formula** | `24h Mean`<br>`(Max + Min) / 2` | `24h Mean` | Selects whether daily temperature $T$ is taken from the 24-hour mean (`temperature_2m_mean`) or the daily midpoint of `tmin` and `tmax`. |

---

### 3.5 Gas Baseline Model
Configure your property's reference gas profile so the tool can translate degree days into estimated kWh and cost:

| Control | Default | Description |
| :--- | :--- | :--- |
| **Base Year** | `2022` | Reference full year used to establish your property's heating intensity (`kWh / DD`) and baseline comparison line. Updates automatically to reflect full years in the loaded dataset. |
| **Gas Price (p/kWh)** | `6.24` | Unit gas rate in pence per kWh, used to convert kWh estimates and variances into GBP (£). |
| **Base Heating (kWh/yr)** | `12000` | Annual space-heating gas consumption in the selected Base Year. Scales proportionally with degree days. |
| **Cooking/Water (kWh/yr)** | `2000` | Weather-independent annual baseload gas consumption (e.g., hot water and cooking). Pro-rated linearly by the number of days in each period (`days / 365`). |

---

## 4. Understanding the Outputs

### 4.1 KPI Summary Cards
Four summary cards appear directly beneath the controls and adapt to the selected View Mode:

- **In Multi-Period Modes** (`Full Years`, `YTD`, `Heating Season`, `Single Month`):
  1. **Base:** Degree days and estimated total gas (kWh) for the reference period.
  2. **Peak:** The highest degree-day period in the comparison and its estimated total gas.
  3. **Latest:** Heating gas variance (kWh and %) of the most recent period compared against the base period.
  4. **Net Extra vs Base:** Cumulative extra (or saved) heating gas (kWh and £) across all non-base periods combined.

- **In Custom Date Range Mode** (or single-period results):
  1. **Selected Days:** Total days in range and count of active heating/cooling days (days with DD > 0).
  2. **Total HDD / CDD:** Cumulative degree days and average temperature (`°C`) over the range.
  3. **Est. Heating Gas:** Estimated weather-dependent heating gas (kWh) and active intensity (`kWh/DD`).
  4. **Est. Total Gas:** Combined heating + baseload gas (kWh) and estimated total cost (£).

---

### 4.2 Interactive Chart
- **Multi-Period Bar Chart:** Plots each period as a bar, highlighting the **Base** period in the primary accent colour and drawing a horizontal dashed baseline across the chart.
  - Use the **Degree Days** / **Est. Gas (kWh)** toggle in the top-right corner of the chart card to switch metrics.
  - Hover over any bar to inspect a tooltip showing the period label, exact degree days, total estimated gas, and kWh difference versus the base period.
- **Custom Date Range Line Chart:** Automatically switches to a daily temperature line chart (`Daily Mean Temp vs. Base`) with a horizontal dashed line at the selected Base Temperature.
  - Hover along the chart to view the date, daily temperature, and daily HDD/CDD for any individual day.

---

### 4.3 Period Breakdown Table
Displays a row for each period in the current View Mode. The header badge shows the calculated **Base Year Intensity** (e.g., `2022 Intensity: 4.123 kWh / HDD`).

| Column | Description |
| :--- | :--- |
| **Period** | Year, YTD window, heating season, month, or custom range. The reference period is marked with a `BASE` badge. |
| **Days** | Number of days included in the period. |
| **Mean °C** | Average daily temperature across the period (using the selected Daily Formula). |
| **HDD / CDD** | Total Heating or Cooling Degree Days. |
| **Heating (kWh)** | Estimated weather-dependent heating gas (`DD × Intensity`). |
| **Total Gas (kWh)** | `Heating (kWh) + Baseload (kWh)`. |
| **vs Base (kWh)** | Heating gas difference relative to the Base period, with estimated cost difference in `£`. |
| **vs Base (%)** | Percentage change in heating demand relative to the Base period. |

---

### 4.4 Monthly Degree Days Matrix
Shows a 12-month (`Jan`–`Dec`) × all-available-years grid of degree days, plus a **Total** row at the bottom.
- Updates live whenever you change the **Base Temperature**, **Type (HDD/CDD)**, **Daily Formula**, or **Polled Dataset**.
- Cells with no data for that month display `—`.
- Partial years (fewer than 365 days in the loaded dataset) are marked with an asterisk (`*`) in the **Total** row.

---

## 5. Calculation Methodology & Formulas

### Daily Temperature ($T_d$)
- **24h Mean:** $T_d = T_{\text{mean}}$
- **Midpoint:** $T_d = \dfrac{T_{\min} + T_{\max}}{2}$

### Daily Degree Days ($\text{DD}_d$)
Given Base Temperature $T_{\text{base}}$:
- **Heating Degree Days (HDD):** $\text{HDD}_d = \max(0,\; T_{\text{base}} - T_d)$
- **Cooling Degree Days (CDD):** $\text{CDD}_d = \max(0,\; T_d - T_{\text{base}})$

Period total:
$$\text{DD}_{\text{period}} = \sum_{d \in \text{period}} \text{DD}_d$$

### Gas Consumption & Cost Model
1. **Heating Intensity** (calculated from the full Base Year):
   $$\text{Intensity} = \frac{\text{Base Heating (kWh/yr)}}{\text{DD}_{\text{base year}}}$$
2. **Estimated Heating Gas** for any period:
   $$\text{Heating}_{\text{period}} = \text{DD}_{\text{period}} \times \text{Intensity}$$
3. **Estimated Baseload Gas** (cooking & hot water, pro-rated by period length):
   $$\text{Baseload}_{\text{period}} = \text{Cooking/Water (kWh/yr)} \times \frac{\text{Days}_{\text{period}}}{365}$$
4. **Estimated Total Gas:**
   $$\text{Total Gas}_{\text{period}} = \text{Heating}_{\text{period}} + \text{Baseload}_{\text{period}}$$
5. **Cost Conversion (£):**
   $$\text{Cost (£)} = \frac{\text{kWh} \times \text{Gas Price (p/kWh)}}{100}$$
6. **Variance vs. Base Period:**
   - $\Delta\text{kWh} = \text{Heating}_{\text{period}} - \text{Heating}_{\text{ref}}$
   - $\Delta\% = \dfrac{\Delta\text{kWh}}{\text{Heating}_{\text{ref}}} \times 100$

---

## 6. Exporting Data (CSV)

Click **Export CSV** in the top-right header to download the current Period Breakdown table.

- **Filename format:** `degree_days_<timescale>_<baseTemp>C.csv` (e.g., `degree_days_full_years_15.5C.csv`).
- **Columns exported:**
  1. `Period`
  2. `Days`
  3. `MeanTempC`
  4. `DegreeDays`
  5. `HeatingKwh`
  6. `BaseloadKwh`
  7. `TotalGasKwh`
  8. `ExtraVsBaseKwh`
  9. `ExtraVsBasePct`
  10. `ExtraCostGBP`

---

## 7. Built-in Dataset & Live API Notes

- **Built-in Cache:** UK sample dataset covering `2021-01-01` to `2026-10-31` (2,130 daily records of `[tmean, tmin, tmax]`).
- **Live APIs Used:**
  - **Geocoding:** `https://api.postcodes.io/postcodes/<postcode>`
  - **Weather Archive:** `https://archive-api.open-meteo.com/v1/archive` requesting `temperature_2m_mean`, `temperature_2m_min`, and `temperature_2m_max` in timezone `Europe/London`.
- **Missing Values:** Any day returned by Open-Meteo with `null` temperature values (for example, dates within the last 1–5 days that are not yet finalised in the archive) is automatically skipped.

---

## 8. Tips & Troubleshooting

- **Calibrating to Your Own Home:**
  1. Check your annual gas statement for a reference year (e.g., `2022`).
  2. Estimate your summer-month gas usage (when heating is off) and annualise it to enter as **Cooking/Water (kWh/yr)**.
  3. Subtract that baseload from your total annual gas usage and enter the remainder as **Base Heating (kWh/yr)**.
  4. Enter your current tariff in **Gas Price (p/kWh)** and adjust **Base Temperature** if your home is well-insulated (often `14.0–15.5 °C`) or kept warmer (`16.5–18.0 °C`).
- **"Live fetch blocked/failed":** Ensure you have an active internet connection and are viewing `index.html` directly in a standard browser (or via GitHub Pages) rather than an embedded sandboxed viewer.
- **"Postcode lookup failed / Invalid UK postcode":** Verify the UK postcode spelling (e.g., `SW1A 1AA`, `M1 1AE`).
- **Partial Year Asterisk (`*`):** In the Monthly Matrix, an asterisk next to a year's total means fewer than 365 days are present for that year. Switch to **YTD Comparison** for a fair comparison against previous years.
