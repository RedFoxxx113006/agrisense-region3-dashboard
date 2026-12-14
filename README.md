# AgriSense — Central Luzon (Region III) Palay & Climate Dashboard (2000–2025)
*Academic Project Repository — Business Analytics (Region III)*

## Overview
**AgriSense** is a 5-page **Google Looker Studio** decision-support dashboard analyzing **2000–2025** palay harvested area and climate patterns across **Central Luzon (Region III)**. It helps local farmers, Irrigators' Associations (IAs), the Department of Agriculture (DA), and the National Irrigation Administration (NIA) connect historical harvest performance with seasonal and climate risks.

- **Live Looker Studio Dashboard:** [Open AgriSense Dashboard (Starts on Slide 1)](https://datastudio.google.com/embed/reporting/42e094a0-a789-4891-baaf-20744dffaaae/page/b7QDG)
- **Underlying Dataset (Google Sheets):** [View AgriSense Data & Tables](https://docs.google.com/spreadsheets/d/1cC_HXJoGwaF7Y_7UucOXLc-N3RjaOit4suZqbfZQkxY/edit?usp=sharing)
- **Geographic Scope:** Region III — Central Luzon (Nueva Ecija, Tarlac, Pampanga, Bulacan, Zambales, Bataan, Aurora)
- **Time Coverage:** 2000–2025 (Quarterly)

## Data Sources & Schema Design
- **Agricultural Data:** Philippine Statistics Authority (**PSA**) quarterly palay harvested area (in hectares, `ha`) across irrigated and rainfed ecosystems.
- **Climate Data:** Philippine Atmospheric, Geophysical and Astronomical Services Administration (**PAGASA**) climate data covering quarterly rainfall (`mm`), mean temperature (`°C`), relative humidity (`%`), and drought/watch indicators.
- **Two-Table Structure:**
  - **Quarterly Temporal (`Quarterly_Temporal_Summary`):** Tracks **Total Palay Area (ha)** and **Quarterly Rainfall (mm)** across time (`2000–2025`) for chronological and seasonal trend analysis.
  - **Quarterly Table:** Tracks **Mean Temperature (°C)** and **Relative Humidity (%)** as prevailing quarterly atmospheric conditions.
  - Both align through shared page filters (**Province**, **Ecosystem**, **Quarter**, and **Year**) without mixing incompatible metric aggregations.

## Dashboard Walkthrough (Slides 1–5)
1. **Slide 1 — Overview (`AGRISENSE / 01`):** Regional baseline (`17,119,767.23 ha` total harvested area, `632.42 mm` average quarterly rainfall, `26.74°C` mean temperature, `80.62%` relative humidity), provincial trend, and irrigated vs. rainfed split.
2. **Slide 2 — Provincial Harvested Area & Ecosystems (`AGRISENSE / 02`):** Seven-province comparison (led by **Nueva Ecija** at `7,528,058.20 ha`) and ecosystem comparison (**Irrigated Palay** vs. **Rainfed Palay**).
3. **Slide 3 — Climate Shock & Humidity (`AGRISENSE / 03`):** Dual-axis view of **Quarterly Rainfall** (`0–1K mm`, left axis) and **Relative Humidity** (`0–100%`, right axis), paired with drought status context and water-scheduling guidance.
4. **Slide 4 — Seasonal Asymmetry & Shocks (`AGRISENSE / 04`):** Highlights the **Q4** harvest peak (`8,305,432.95 ha`) vs. the **Q3** monsoon trough (`1,250,061.50 ha`)—a **6.64** peak-to-trough ratio—to guide buffer stocks and post-harvest planning.
5. **Slide 5 — Advisory & Decision Support (`AGRISENSE / 05`):** Actionable recommendations for **Local Farmers & DA**, including Q3 rainfed drainage/buffer stock actions in **Aurora & Zambales** (`39.6%` projected contraction), **NIA** rotational water coordination in **Nueva Ecija** (`89.38%` irrigated coverage), province-level logistics notes, and filtered summary export.

## Repository Contents
- `README.md` — Project summary, live links, data architecture, and slide-by-slide overview.
- **Data Source Link:** [AgriSense Master Google Sheet](https://docs.google.com/spreadsheets/d/1cC_HXJoGwaF7Y_7UucOXLc-N3RjaOit4suZqbfZQkxY/edit?usp=sharing)
