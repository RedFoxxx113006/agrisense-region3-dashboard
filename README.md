# AgriSense — Central Luzon (Region III) Palay & Climate Dashboard (2000–2025)
*Academic Project Repository — Business Analytics (Region III)*

## Overview
**AgriSense** is a 5-page **Google Looker Studio** decision-support dashboard analyzing **2000–2025** palay harvested area and climate patterns across **Central Luzon (Region III)**. It helps local farmers, Irrigators' Associations (IAs), the Department of Agriculture (DA), and the National Irrigation Administration (NIA) connect historical harvest performance with seasonal and climate risks.

- **Live Looker Studio Dashboard:** [Open AgriSense Dashboard (Starts on Slide 1)](https://datastudio.google.com/embed/reporting/42e094a0-a789-4891-baaf-20744dffaaae/page/b7QDG)
- **Underlying Dataset (Google Sheets):** [View AgriSense Data & Tables](https://docs.google.com/spreadsheets/d/1cC_HXJoGwaF7Y_7UucOXLc-N3RjaOit4suZqbfZQkxY/edit?usp=sharing)
- **Geographic Scope:** Region III — Central Luzon (Aurora, Bataan, Bulacan, Nueva Ecija, Pampanga, Tarlac, Zambales)
- **Time Coverage:** 2000–2025 (Quarterly)

## Data Sources & Schema Design
- **Harvested Area Data (`PALAY (1).xlsx` — PSA):** Sourced from the Philippine Statistics Authority (**PSA**) dataset (`Area harvested`, in hectares, `ha`, reference code `2E4EAHC0`) across **Irrigated Palay**, **Rainfed Palay**, and overall **Palay** by province and quarter (`Quarter 1`–`Quarter 4`).
- **Climate Data (`POWER_Point_Monthly_20000101_20251231_015d32N_120d80E_UTC (2).csv` — NASA POWER):** Sourced from **NASA POWER** (`2000-01-01` to `2025-12-31`, coordinates `15.3162°N, 120.7976°E`, MERRA-2 elevation `107.63 m`, with `-999` for missing values) covering `IMERG_PRECTOT` (precipitation, `mm/day`), `RH2M` (relative humidity at 2m, `%`), `T2M` (temperature at 2m, `°C`), `T2M_MAX` (`°C`), and `T2M_MIN` (`°C`), aligned to quarterly periods alongside the harvest data.
- **Two-Table Structure:**
  - **Quarterly Temporal (`Quarterly_Temporal_Summary`):** Tracks **Total Palay Area (ha)** and **Quarterly Rainfall (mm)** across time (`2000–2025`) for chronological and seasonal trend analysis.
  - **Quarterly Table:** Tracks **Mean Temperature (`°C`)** and **Relative Humidity (`%`)** as prevailing quarterly atmospheric conditions.
  - Both align through shared page filters (**Province**, **Ecosystem**, **Quarter**, and **Year**) without mixing incompatible metric aggregations.

## Dashboard Walkthrough (Slides 1–5)
1. **Slide 1 — Overview (`AGRISENSE / 01`):** Regional baseline (`17,119,767.23 ha` total harvested area, `632.42 mm` average quarterly rainfall, `26.74°C` mean temperature, `80.62%` relative humidity), provincial trend, and irrigated vs. rainfed split.
2. **Slide 2 — Provincial Harvested Area & Ecosystems (`AGRISENSE / 02`):** Seven-province comparison (led by **Nueva Ecija** at `7,528,058.20 ha`) and ecosystem comparison (**Irrigated Palay** vs. **Rainfed Palay**).
3. **Slide 3 — Climate Shock & Humidity (`AGRISENSE / 03`):** Dual-axis view of **Quarterly Rainfall** (`0–1K mm`, left axis) and **Relative Humidity** (`0–100%`, right axis), paired with drought status context and water-scheduling guidance.
4. **Slide 4 — Seasonal Asymmetry & Shocks (`AGRISENSE / 04`):** Highlights the **Q4** harvest peak (`8,305,432.95 ha`) vs. the **Q3** monsoon trough (`1,250,061.50 ha`)—a **6.64** peak-to-trough ratio—to guide buffer stocks and post-harvest planning.
5. **Slide 5 — Advisory & Decision Support (`AGRISENSE / 05`):** Actionable recommendations for **Local Farmers & DA**, including Q3 rainfed drainage/buffer stock actions in **Aurora & Zambales** (`39.6%` projected contraction), **NIA** rotational water coordination in **Nueva Ecija** (`89.38%` irrigated coverage), province-level logistics notes, and filtered summary export.

## Repository Contents
- `README.md` — Project summary, live links, source file details, data architecture, and slide-by-slide overview.
- **Data Source Link:** [AgriSense Master Google Sheet](https://docs.google.com/spreadsheets/d/1cC_HXJoGwaF7Y_7UucOXLc-N3RjaOit4suZqbfZQkxY/edit?usp=sharing)
