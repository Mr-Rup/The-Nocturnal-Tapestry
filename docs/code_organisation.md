# Code Organisation and Execution Flow

This document provides a detailed walkthrough of the Stellar Drift Protocol's analytical pipeline. The project is structured as a sequence of six Jupyter notebooks, each building on the outputs of the previous stage. Execute them in numerical order to reproduce the full analysis.

---

## Pipeline Overview

```
regions_metadata.json
        |
        v
  [01] Data Downloading -----> data/raw/
        |
        v
  [02] Cleaning & EDA -------> data/processed/, plots/radiance_comparison/
        |
        v
  [03] Data Preparation -----> data/univariate_data/, data/features/merged_panel_data.csv
        |
        v
  [04] Trend & Changepoint --> plots/stl_decomp/, plots/changepoint/
        |
        v
  [05] Econometrics ---------> Console output (OLS summary, Granger results)
        |
        v
  [06] SARIMA Forecasting ---> plots/acf_pacf/, plots/forecast_diag/
```

---

## Notebook Details

### 01_Data_Downloading.ipynb

**Purpose**: Automates the retrieval of spatio-temporal data across all seven study regions.

**Inputs**:
- `data/regions_metadata.json` — defines region names and geographic coordinates

**Operations**:
- Pulls daily nighttime radiance data from the NOAA/VIIRS Day/Night Band archive via Google Earth Engine
- Extracts static infrastructure variables (road density, hospitality establishment counts) from OpenStreetMap using the OSMnx Python library
- Queries Google Earth Engine for dynamic environmental variables: NDVI from MODIS MOD13Q1 and Built-up Fraction from Dynamic World

**Outputs**:
- Raw daily radiance CSVs saved to `data/raw/` (one per region, e.g., `RadianceData_Hanle_Daily.csv`)
- OSM infrastructure panel saved to `data/raw/OSM_Static_Infrastructure_Panel.csv`
- Combined OSM + GEE panel saved to `data/raw/OSM_Infrastructure_Panel_updated(NDVI+BuiltUp).csv`

**Dependencies**: `earthengine-api`, `osmnx`, `geopandas`, `shapely`, `pandas`, `numpy`

> **Note**: This notebook requires an authenticated Google Earth Engine session and internet access. All subsequent notebooks can run offline.

---

### 02_Data_Cleaning_and_EDA.ipynb

**Purpose**: Applies astronomical and atmospheric quality filters to the raw VIIRS radiance data to remove observational noise.

**Inputs**:
- Raw daily radiance files from `data/raw/`
- `data/regions_metadata.json`

**Operations**:
- Applies four quality filters to each observation:
  - Lunar Zenith Angle > 90° (Moon below horizon)
  - Moon Phase Fraction < 40%
  - Glint Angle > 30° (minimises surface reflection)
  - Sensor Zenith Angle ≤ 40° (reduces geometric distortion)
- Computes retention ratios, variance reduction, and mean reduction for each region
- Generates diagnostic visualisations: raw vs. cleaned radiance time series and observation gap histograms

**Outputs**:
- Cleaned daily radiance CSVs saved to `data/processed/` (e.g., `CleanedRadianceData_Hanle_Daily.csv`)
- Comparison plots saved to `plots/radiance_comparison/`

**Key results**:
- Retention rates ranged from 17.7% (Wayanad) to 22.1% (Hanle)
- Variance reduction exceeded 90% for all regions except Varanasi, where the cleaned variance increased slightly (reflecting genuine urban variability rather than noise)

**Dependencies**: `pandas`, `numpy`, `matplotlib`

---

### 03_Data_Preparation.ipynb

**Purpose**: Merges the cleaned radiance data with exogenous variables into a single analysis-ready panel dataset.

**Inputs**:
- Cleaned daily radiance from `data/processed/`
- OSM and GEE variable panels from `data/raw/`

**Operations**:
- Aggregates daily observations to monthly frequency using the sample median (chosen for robustness to remaining outliers)
- Aligns temporal indices across all data streams
- Merges radiance with NDVI, Built-up Fraction, road density, and hospitality counts
- Generates per-region univariate files for standalone time-series analysis

**Outputs**:
- Per-region univariate files saved to `data/univariate_data/` (e.g., `Hanle_Daily_Univariate.csv`)
- Master panel dataset saved to `data/features/merged_panel_data.csv` (924 region-month observations across 7 regions, 2014 to 2024)

**Dependencies**: `pandas`, `numpy`, `os`

---

### 04_Trend_Seasonality_ChangePoint.ipynb

**Purpose**: Decomposes the radiance time series into structural components and identifies statistically supported breakpoints.

**Inputs**:
- `data/features/merged_panel_data.csv`

**Operations**:
- Performs **Seasonal-Trend decomposition using LOESS (STL)** for each region, separating the monthly radiance series into trend, seasonal, and residual components
- Applies the **PELT (Pruned Exact Linear Time) algorithm** with an L2 cost function to detect structural change points in the extracted trend component
- Generates interpretive commentary for each region based on decomposition and breakpoint results

**Outputs**:
- STL decomposition plots saved to `plots/stl_decomp/` (e.g., `stl_decomp_Hanle.png`)
- Change-point detection plots saved to `plots/changepoint/` (e.g., `changepoint_Hanle.png`)

**Key observations**:
- Hanle's trend remained stable around 0.35 to 0.40 nW/cm²/sr, consistent with Dark Sky Reserve protections
- Wayanad's trend nearly doubled after 2020, with PELT identifying structural breaks near 2018, 2021, 2022, and 2024

**Dependencies**: `pandas`, `numpy`, `matplotlib`, `statsmodels` (STL), `ruptures` (PELT)

---

### 05_Econometrics_VAR_Granger.ipynb

**Purpose**: Quantifies explanatory relationships and tests for temporal precedence between infrastructure, vegetation, and nighttime radiance.

**Inputs**:
- `data/features/merged_panel_data.csv`

**Operations**:
- Generates scatter plots with regression lines for visual inspection of variable relationships
- Fits a **Pooled OLS regression** across the full panel:
  - Dependent variable: radiance
  - Predictors: mean NDVI, built-up fraction
- Runs diagnostic tests:
  - **VIF** for multicollinearity (all values below 3)
  - **Breusch-Pagan** for heteroskedasticity (p = 0.0001, indicating non-constant variance)
- Fits **Vector Autoregression (VAR)** models per region with lag selection via AIC
- Performs **Granger causality tests** (NDVI predicting radiance) at the region-selected optimal lag

**Key results**:
- OLS: R² = 0.438; built-up fraction coefficient = 41.39 (p < 0.001); NDVI not significant (p = 0.495)
- Granger causality: NDVI Granger-causes radiance in 6 of 7 regions (p < 0.05). Wayanad is the exception (p = 0.866)

| Region | Granger p-value | Significant? |
|--------|----------------|-------------|
| Hanle | 0.0040 | Yes |
| Varanasi | < 0.0001 | Yes |
| Araku | 0.0002 | Yes |
| Sohra | 0.0036 | Yes |
| Spiti | 0.0461 | Yes |
| Kutch | < 0.0001 | Yes |
| Wayanad | 0.8660 | No |

**Dependencies**: `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels` (OLS, VIF, Breusch-Pagan, VAR, Granger)

---

### 06_SARIMA_Forecasting.ipynb

**Purpose**: Builds seasonal time-series forecasting models for each region's radiance trajectory.

**Inputs**:
- `data/features/merged_panel_data.csv`

**Operations**:
- For each region, executes a rigorous modelling pipeline:
  1. **ADF stationarity test** on the raw series; applies first differencing (d=1) if non-stationary
  2. **ACF and PACF analysis** on the stationary series for AR(p) and MA(q) parameter selection
  3. **SARIMAX model fitting** with seasonal order (P, D, Q, s=12) and exogenous variables where applicable
  4. **Ljung-Box residual test** to assess whether residuals are white noise
- Generates 12-month out-of-sample forecasts with confidence intervals
- Produces residual distribution histograms for diagnostic assessment

**Outputs**:
- ACF/PACF plots saved to `plots/acf_pacf/` (e.g., `acf_pacf_Hanle.png`)
- Forecast and residual diagnostic plots saved to `plots/forecast_diag/` (e.g., `forecast_diag_Hanle.png`)

**Key results**:

| Region | ADF (raw) | d | Ljung-Box p | Residuals |
|--------|----------|---|-------------|-----------|
| Hanle | 0.0137 (stationary) | 0 | 0.8578 | White noise |
| Varanasi | 0.9917 | 1 | 0.0609 | White noise |
| Araku | 0.9989 | 1 | 0.5968 | White noise |
| Sohra | 0.4907 | 1 | 0.0018 | Autocorrelated |
| Spiti | 0.0004 (stationary) | 0 | 0.6093 | White noise |
| Kutch | 0.3785 | 1 | 0.0057 | Autocorrelated |
| Wayanad | 0.9990 | 1 | 0.0378 | Autocorrelated |

**Dependencies**: `pandas`, `numpy`, `matplotlib`, `statsmodels` (SARIMAX, ADF, ACF/PACF, Ljung-Box)

---

## Directory Isolation

To maintain a clean analytical environment:

- Experimental or deprecated scripts are stored in `notebooks/archive/` (git-ignored)
- Legacy documents and drafts are stored in `docs/archive/` (git-ignored)
- The `.gitignore` ensures these directories and Python cache files are excluded from version control

---

## Full Dependency List

| Package | Version | Role |
|---------|---------|------|
| `pandas` | >= 1.5 | Data manipulation and panel construction |
| `numpy` | >= 1.23 | Numerical operations |
| `matplotlib` | >= 3.6 | All plotting and visualisation |
| `seaborn` | >= 0.12 | Statistical scatter/regression plots |
| `statsmodels` | >= 0.14 | STL, SARIMAX, VAR, OLS, Granger, diagnostics |
| `ruptures` | >= 1.1 | PELT change-point detection |
| `osmnx` | >= 1.3 | OpenStreetMap data extraction |
| `geopandas` | >= 0.12 | Geospatial data handling |
| `shapely` | >= 2.0 | Geometric operations |
| `earthengine-api` | >= 0.1 | Google Earth Engine access |
