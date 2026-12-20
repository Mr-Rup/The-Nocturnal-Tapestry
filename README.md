# Stellar Drift Protocol

**Stolen Stars: Symphony of Night Sky**
*A Time-Series Investigation of Artificial Light at Night Across Seven Indian Landscapes (2014–2024)*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Data: VIIRS VNP46A1](https://img.shields.io/badge/Data-VIIRS%20VNP46A1-green.svg)](https://developers.google.com/earth-engine/datasets/catalog/NOAA_VIIRS_001_VNP46A1)

**Authors:** Abhilasha Das ([GitHub](https://github.com/AbhilashaxData) · [LinkedIn](https://www.linkedin.com/in/abhilasha-das-375a95324)) and Biswarup Majumdar ([GitHub](https://github.com/Mr-Rup) · [LinkedIn](https://www.linkedin.com/in/biswarup-majumdar/))
*St. Xavier's College (Autonomous), Kolkata*

---

## Overview

Artificial light at night (ALAN) leaves a measurable satellite footprint, yet raw daily readings mix human illumination with moonlight, clouds, and viewing geometry. This repository filters eleven years of daily NOAA/VIIRS `VNP46A1` radiance across seven ecologically contrasting Indian sites (`2014–2024`), audits cloud-flag contamination with a parallel clear-sky panel, and examines long-term trends, structural breaks, covariate relationships, and seasonal time-series dynamics.

## Study Sites

| Region | Coordinates | Landscape Context |
| :--- | :---: | :--- |
| **Hanle** | `78.96°E, 32.78°N` | High-altitude Changthang plateau; Indian Astronomical Observatory (~`4,500 m` ridge) and Hanle valley (~`4,200 m`), dark-sky conservation area |
| **Spiti** | `78.07°E, 32.22°N` | Cold-desert Himalayan valley with growing seasonal tourism |
| **Kutch** | `70.03°E, 23.81°N` | Arid salt flats with sparse baseline cover and seasonal events |
| **Sohra** | `91.73°E, 25.27°N` | High-rainfall plateau (Cherrapunji) with persistent cloud cover |
| **Araku** | `82.87°E, 18.33°N` | Eastern Ghats valley undergoing ecotourism and town growth |
| **Wayanad** | `76.13°E, 11.68°N` | Western Ghats landscape with rapid post-2020 tourism expansion |
| **Varanasi** | `82.97°E, 25.31°N` | Dense historic urban centre serving as the high-radiance anchor |

Radiance is sampled at each site's `500 m` centre pixel; land-cover covariates (`builtup_fraction`, `mean_ndvi`) are averaged over a `20 km` radius buffer (~`1,254.6 km²`).

## Documentation

Full details on every analytical choice, sensitivity check, verified table, and limitation live in `docs/`:

- **[docs/methodology.md](docs/methodology.md)** — data footprints, astronomical filtering, `QF_Cloud_Mask` dual-panel design, missing-data handling, PELT penalty choice, HC3/Fixed Effects OLS, stationary Granger testing, and the corrected SARIMAX specification.
- **[docs/results_and_conclusions.md](docs/results_and_conclusions.md)** — verified output tables from notebooks `02`–`06`, clear-sky comparisons, regional synthesis, and explicit boundaries of inference.
- **[docs/pipeline_reference.md](docs/pipeline_reference.md)** — notebook execution map, dataset schemas, 300 DPI figure inventory, and offline reproduction commands.

## Pipeline at a Glance

```text
data/regions_metadata.json
        |
  [01] Data Downloading --------> data/raw/                     (GEE + OSM; online)
        |
  [02] Cleaning & Cloud Audit --> data/processed/               (baseline + clear-sky)
        |                         plots/radiance_comparison/
        |
  [03] Data Preparation --------> data/features/merged_panel_data.csv
        |                         data/features/merged_panel_data_clearsky.csv
        |
  [04] STL & PELT Breaks -------> plots/stl_decomp/, plots/changepoint/
        |
  [05] OLS, FE & Granger -------> notebook output tables & scatter plots
        |
  [06] SARIMAX Modelling -------> plots/acf_pacf/, plots/forecast_diag/
```

Notebooks `02` through `06` are already executed in-place with all updated outputs saved under every cell and run completely offline from `data/raw/`.

## Key Findings at a Glance

- **Filtering and cloud audit:** Astronomical/geometric filters retained `17.7–22.1%` of raw daily nights and cut variance by `>90%` in six sites (Varanasi increased by `20.3%`, reflecting real urban variability). Decoding `QF_Cloud_Mask` shows `67.6%` cloud-flagged nights in Wayanad (`90/132` clear-sky months available, up to `6` consecutive monsoon months missing), motivating a parallel clear-sky robustness check rather than interpolating away wet seasons.
- **Trends and penalty-dependent breaks:** Varanasi's STL trend rose from `14.27` to `24.47 nW cm⁻² sr⁻¹` (`+71.5%`); Wayanad roughly doubled from `0.46` to `1.02` (`+124.0%`, and rose steeper on clear-sky nights: `0.37 → 1.96`). Switching PELT to a BIC-scaled penalty (`ln(n) · Var`) avoids over-splitting quiet series (Hanle drops `8 → 3`, Spiti `14 → 4`), while Wayanad's **`2021-12`** and **`2023-08`** breaks persist under BIC, `2×BIC`, and clear-sky filtering.
- **Complete-case OLS (`HC3`):** Dropping the `363` genuinely missing `builtup_fraction` rows (Dynamic World starts 27 June 2015) strengthens the pooled fit (`n = 561`, `R² = 0.505`, `builtup_fraction = +43.70`, `p = 7.52×10⁻⁷³`; un-interpolated clear-sky `n = 493`, `R² = 0.511`, `+49.95`). Adding Region Fixed Effects lifts `R²` to `0.824` and removes within-region significance, showing the pooled slope primarily reflects cross-regional urbanisation differences.
- **Stationary Granger causality:** After ADF-guided differencing, past `mean_ndvi` Granger-causes radiance in `6` of `7` regions (`p < 0.05`). Wayanad (`p = 0.1112`) is the exception, consistent with non-vegetation drivers dominating its recent growth.
- **SARIMAX with corrected degrees of freedom:** Using regression-with-SARIMA-errors (`exog = mean_ndvi` with seasonal 2014–2024 climatology for 2025), per-region AIC order selection, and post-burn Ljung–Box tests adjusted by `model_df = p + q + P + Q`, `5` of `7` regions yield white-noise residuals at lag `10` (`p > 0.05`), up from `3` of `7` under the earlier fixed `(1,d,1)(1,1,1,12)` model. Varanasi (`p = 0.0116`) and Kutch (`p = 0.0001`) retain some residual autocorrelation.

## Repository Structure

```text
Stellar-Drift-Protocol/
├── data/
│   ├── raw/                     # Unmodified VIIRS VNP46A1, MODIS, Dynamic World, OSM CSVs
│   ├── processed/               # CleanedRadianceData_* & ClearSkyRadianceData_* daily CSVs
│   ├── univariate_data/         # Standalone daily radiance series
│   ├── features/                # merged_panel_data.csv & merged_panel_data_clearsky.csv
│   └── regions_metadata.json    # Region coordinates
├── notebooks/
│   ├── 01_Data_Downloading.ipynb
│   ├── 02_Data_Cleaning_and_EDA.ipynb
│   ├── 03_Data_Preparation.ipynb
│   ├── 04_Trend_Seasonality_ChangePoint.ipynb
│   ├── 05_Econometrics_VAR_Granger.ipynb
│   └── 06_SARIMA_Forecasting.ipynb
├── plots/                       # 35 publication-ready 300 DPI PNGs across 5 subfolders
│   ├── acf_pacf/
│   ├── changepoint/
│   ├── forecast_diag/
│   ├── radiance_comparison/
│   └── stl_decomp/
├── docs/
│   ├── methodology.md           # Analytical choices, equations, and justifications
│   ├── results_and_conclusions.md # Verified results tables, synthesis, and limitations
│   └── pipeline_reference.md    # Notebook map, schemas, and figure catalogue
├── requirements.txt
├── LICENSE
└── README.md
```

## Setup and Usage

Install dependencies on Python `3.10+`:

```bash
pip install -r requirements.txt
```

To review the updated results, open notebooks `02` through `06` directly—all outputs are already saved beneath each cell. To regenerate everything offline from `data/raw/`, see the `nbconvert` commands in [docs/pipeline_reference.md](docs/pipeline_reference.md). Google Earth Engine authentication (`earthengine authenticate`) is only needed if you choose to re-run `01_Data_Downloading.ipynb`.

## Data Sources

| Source | Variable | Spatial Footprint | Role in Current Pipeline |
| :--- | :--- | :---: | :--- |
| [NOAA/VIIRS VNP46A1](https://developers.google.com/earth-engine/datasets/catalog/NOAA_VIIRS_001_VNP46A1) | Daily nighttime radiance & `QF_Cloud_Mask` | `500 m` centre pixel | Primary target series and clear-sky robustness check |
| [Google Dynamic World V1](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_DYNAMICWORLD_V1) | Monthly `builtup_fraction` (`label == 6`, from June 2015) | `20 km` buffer | Complete-case panel OLS and Region FE regressions |
| [MODIS MOD13Q1](https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD13Q1) | Monthly `mean_ndvi` | `20 km` buffer | Panel OLS, Granger causality, and SARIMAX exogenous input |
| [OpenStreetMap](https://www.openstreetmap.org/) | Road density and hospitality counts (static snapshot) | `20 km` buffer | Collected in `01`; excluded from time-series/panel modelling in `03` |

## Citation

```text
Das, A., & Majumdar, B. (2026). Stolen Stars: Symphony of Night Sky.
St. Xavier's College (Autonomous), Kolkata.
https://github.com/Mr-Rup/The-Nocturnal-Tapestry.git
https://github.com/AbhilashaxData/Stellar-Drift-Protocol
```

## License

Licensed under the MIT License. See [LICENSE](LICENSE) for details.
