# Pipeline and Repository Reference

A practical map of notebooks, generated datasets, and exported figures in **Stellar Drift Protocol**. All notebooks from `02` through `06` are already executed in-place with saved cell outputs and run completely offline; only `01_Data_Downloading.ipynb` requires internet access and Google Earth Engine authentication.

## Notebooks

| Notebook | Role | Key Inputs | Generated Outputs | Execution Mode |
| :--- | :--- | :--- | :--- | :--- |
| `01_Data_Downloading.ipynb` | Downloads daily VIIRS `VNP46A1` radiance, MODIS `MOD13Q1` NDVI, Dynamic World `builtup_fraction`, and static OSM snapshots | `data/regions_metadata.json` | `data/raw/RadianceData_*_Daily.csv`, `data/raw/OSM_Infrastructure_Panel_updated(NDVI+BuiltUp).csv`, `data/raw/OSM_Static_Infrastructure_Panel.csv` | Online (GEE + Overpass) — preserved untouched |
| `02_Data_Cleaning_and_EDA.ipynb` | Applies four astronomical/viewing filters, decodes `QF_Cloud_Mask` bits, exports strict clear-sky daily subsets, plots comparisons | `data/raw/RadianceData_*_Daily.csv`, `data/regions_metadata.json` | `data/processed/CleanedRadianceData_*_Daily.csv`, `data/processed/ClearSkyRadianceData_*_Daily.csv`, `plots/radiance_comparison/*.png` | Offline (executed, `0` errors) |
| `03_Data_Preparation.ipynb` | Justifies median aggregation, drops unused static OSM columns, builds baseline and clear-sky monthly panels without zero-filling | `data/processed/*.csv`, `data/raw/metadata.csv`, `data/raw/OSM_Infrastructure_Panel_updated(NDVI+BuiltUp).csv` | `data/features/merged_panel_data.csv`, `data/features/merged_panel_data_clearsky.csv` | Offline (executed, `0` errors) |
| `04_Trend_Seasonality_ChangePoint.ipynb` | Runs additive STL (`period=12`), BIC-scaled PELT with 4-penalty sensitivity grid, relative % trend summaries, clear-sky comparison | `data/features/merged_panel_data.csv`, `data/features/merged_panel_data_clearsky.csv` | `plots/stl_decomp/*.png`, `plots/changepoint/*.png` | Offline (executed, `0` errors) |
| `05_Econometrics_VAR_Granger.ipynb` | Fits complete-case Pooled OLS (`HC3`), Clear-Sky & Region FE robustness table, ADF-checked stationary VAR/Granger tests | `data/features/merged_panel_data.csv`, `data/features/merged_panel_data_clearsky.csv` | Saved regression summaries, diagnostic tables, and scatter plots inside notebook | Offline (executed, `0` errors) |
| `06_SARIMA_Forecasting.ipynb` | Fits per-region AIC-tuned `SARIMAX(p,d,q)(P,1,Q,12)` with `exog = mean_ndvi`, seasonal NDVI climatology for 2025, corrected post-burn Ljung–Box tests | `data/features/merged_panel_data.csv` | `plots/acf_pacf/*.png`, `plots/forecast_diag/*.png` | Offline (executed, `0` errors) |

## Generated Datasets

| File | Shape | Columns | Missing Values & Notes |
| :--- | :---: | :--- | :--- |
| `data/raw/RadianceData_{region}_Daily.csv` | ~`3,950 × 9` per site | `cloud_mask`, `date`, `glint_angle`, `lunar_azimuth`, `lunar_zenith`, `moon_phase`, `radiance`, `region`, `sensor_zenith` | Unmodified raw `VNP46A1` pulls (2014 to early 2025) |
| `data/processed/CleanedRadianceData_{region}_Daily.csv` | `699–875 × 9` per site | Same `9` columns (ISO `date`) | Astronomically/geometrically filtered baseline daily data |
| `data/processed/ClearSkyRadianceData_{region}_Daily.csv` | `203–636 × 9` per site | Same `9` columns (ISO `date`) | Strict `Confident Clear` (`cloud_conf == 0`) subset |
| `data/features/merged_panel_data.csv` | `924 × 6` | `year`, `month`, `radiance`, `region`, `builtup_fraction`, `mean_ndvi` | Balanced `132` months/site; `0` nulls in `radiance`/`mean_ndvi`; `363` genuine `NaN` in `builtup_fraction` |
| `data/features/merged_panel_data_clearsky.csv` | `924 × 6` | Same `6` columns | `114` missing monsoon-month `NaN` in `radiance`; `363` genuine `NaN` in `builtup_fraction` |

## Exported Figures (`plots/`, 35 Files at 300 DPI)

Every figure is exported at `300 DPI` with print-legible axis labels (`>= 10–11 pt`) and explicit radiance units (`nW cm⁻² sr⁻¹`):

- `plots/radiance_comparison/comparison_{region}.png` — raw vs astronomically cleaned daily radiance (`7` files)
- `plots/stl_decomp/stl_decomp_{region}.png` — four-panel STL decomposition: original, trend, seasonal, residual (`7` files)
- `plots/changepoint/changepoint_{region}.png` — STL trend with BIC-scaled PELT break lines and `YYYY-MM` labels (`7` files)
- `plots/acf_pacf/acf_pacf_{region}.png` — ACF and PACF up to 24 lags on stationary series (`7` files)
- `plots/forecast_diag/forecast_diag_{region}.png` — 12-month 2025 trajectory (NDVI climatology, 95% CI) beside post-burn residual distribution (`7` files)

## Re-Running the Offline Pipeline

All notebooks `02` through `06` already contain their executed outputs. If you ever want to reproduce them from the existing raw data in `data/raw/`, execute in order from the `notebooks/` folder:

```bash
cd notebooks
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 02_Data_Cleaning_and_EDA.ipynb
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 03_Data_Preparation.ipynb
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 04_Trend_Seasonality_ChangePoint.ipynb
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 05_Econometrics_VAR_Granger.ipynb
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 06_SARIMA_Forecasting.ipynb
```
