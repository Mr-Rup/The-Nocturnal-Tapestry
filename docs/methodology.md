# Methodology and Analytical Choices

This note records every major modelling decision in **Stellar Drift Protocol**, along with the reason it was made and the exact specification executed in notebooks `02` through `06`. Readers looking for numerical outcomes should see [results_and_conclusions.md](results_and_conclusions.md); readers looking for file paths and dataset schemas should see [pipeline_reference.md](pipeline_reference.md).

## Study Design and Spatial Footprints

The project tracks nighttime illumination across seven Indian landscapes from January 2014 to December 2024 (`132` monthly steps per site, `924` region-month observations in total). Satellite datasets are pulled in `01_Data_Downloading.ipynb` through Google Earth Engine:

- **Nighttime radiance:** Daily `NOAA/VIIRS/001/VNP46A1` (`DNB_At_Sensor_Radiance_500m`, 2014 to early 2025), sampled at each site's fixed centre coordinate at `500 m` resolution.
- **Built-up cover:** Monthly `builtup_fraction` from `GOOGLE/DYNAMICWORLD/V1` (proportion of pixels classified as built-up, `label == 6`, `10 m` resolution), averaged over a `20 km` radius buffer (approx. `1,254.6 km²`).
- **Vegetation condition:** Monthly `mean_ndvi` from `MODIS/061/MOD13Q1` (`250 m` resolution, scaled by `0.0001`), averaged over the same `20 km` radius buffer.

Radiances therefore measure a `500 m` centre pixel while land-cover covariates describe the surrounding `20 km` context. That footprint difference is kept explicit when interpreting pooled regressions rather than treated as an identical pixel match.

## Astronomical Filtering and Monthly Aggregation

Raw `VNP46A1` daily readings mix anthropogenic lighting with moonlight, atmospheric glare, and off-nadir pixel stretching. In `02_Data_Cleaning_and_EDA.ipynb`, observations are retained only when all four optical and geometric conditions hold:

- `lunar_zenith >= 90°` (Moon below the horizon)
- `glint_angle >= 30°` (reduced specular reflection)
- `sensor_zenith <= 40°` (bounded viewing distortion)
- `moon_phase < 40%` (low lunar illumination fraction)

Even after filtering, daily urban series retain sharp upper-tail spikes (for example, Varanasi cleaned daily radiance reaches `106.7 nW cm⁻² sr⁻¹`). In `03_Data_Preparation.ipynb`, daily observations are aggregated to monthly medians:

$$R_{t,i} = \mathrm{Median}(R_{d,i} \mid d \in t)$$

The median suppresses isolated extreme nights without trimming or winsorising genuine multi-year shifts.

## Cloud-Mask Audit and Dual-Panel Design

`VNP46A1` ships a 16-bit quality flag (`QF_Cloud_Mask`), stored in the raw CSVs as `cloud_mask`. Bits 6 and 7 encode cloud confidence (`0` = Confident Clear, `1` = Probably Clear, `2` = Probably Cloudy, `3` = Confident Cloudy); bit 9 flags cirrus and bit 10 flags snow or ice.

Because clouds attenuate upward light, cloudy sites are dimmed relative to clear-sky nights—most severely in Wayanad (`67.6%` of astronomically cleaned nights are flagged Probably or Confident Cloudy), Araku (`49.8%`), and Sohra (`49.0%`). Dropping cloudy nights globally, however, creates long monsoon gaps:

- **Wayanad** loses `42` of `132` months, with up to `6` consecutive missing months.
- **Araku** loses `27` of `132` months, with up to `4` consecutive missing months.
- **Sohra** loses `21` of `132` months, with up to `3` consecutive missing months.

Replacing the main dataset with a heavily interpolated clear-sky series would smooth over real seasonal cycles and distort autoregressive and Granger lags. The pipeline therefore uses a dual-panel design:

- **Baseline panel (`merged_panel_data.csv`):** Astronomically cleaned daily nights aggregated to `132` complete, un-interpolated months per site. Used for primary STL, PELT, VAR/Granger, and SARIMAX estimation.
- **Clear-sky robustness panel (`merged_panel_data_clearsky.csv`):** Strict `Confident Clear` (`cloud_conf == 0`) daily nights left-joined onto the same `924`-row grid so cloud-blocked monsoon months remain explicitly `NaN`. Used un-interpolated in the clear-sky OLS check, and linearly interpolated strictly for the STL/PELT trend comparison.

## Covariate Selection and Missing-Data Handling

- **Static OpenStreetMap fields excluded:** Notebook `01` originally retrieved road length/density and hospitality counts from OpenStreetMap. Those columns are single point-in-time snapshots repeated identically across all `132` months (and the Kutch Overpass hospitality query failed after three retries). Because they carry no temporal variation and enter no time-series or panel model, Notebook `03` drops them so both analysis panels contain only modelled dynamic columns (`year`, `month`, `radiance`, `region`, `builtup_fraction`, `mean_ndvi`).
- **No zero-imputation for `builtup_fraction`:** Dynamic World imagery begins on **27 June 2015**. Pre-launch months and later cloud- or snow-obscured months produce `363` genuine `NaN` entries out of `924` rows (notably `97` in Hanle and `82` in Spiti). Filling those gaps with `0` falsely encodes zero built-up cover during 2014–2015 and biases regressions. Missing values are left as `NaN` throughout the panels, and OLS drops incomplete rows (`n = 561` baseline complete cases; `n = 493` clear-sky complete cases).

## Trend Decomposition and Structural Breaks

In `04_Trend_Seasonality_ChangePoint.ipynb`, each site's monthly series is decomposed with additive LOESS STL (`period = 12`):

$$Y_t = T_t + S_t + R_t$$

Two deliberate adjustments govern interpretation:

- **Relative change instead of fixed slope cutoffs:** Radiance levels differ by roughly fifty-fold between dark rural landscapes (`0.3` to `1.5 nW cm⁻² sr⁻¹`) and Varanasi (`14` to `25 nW cm⁻² sr⁻¹`). A fixed absolute slope threshold mislabels large proportional rises in dim sites (such as Wayanad) as flat. Notebook `04` therefore reports STL start-to-end values alongside percentage change `(T_end - T_start) / T_start × 100%`.
- **Penalty-dependent PELT change points:** Structural breaks on the trend component $T_t$ are detected using `ruptures.Pelt(model='l2')`. Because applying a piecewise-constant $L_2$ cost to an already smooth STL curve splits gradual curvature into staircase steps when the penalty is light, the earlier `0.5 × Var(T)` penalty over-split quiet series (producing `8` breaks in Hanle and `14` in Spiti). The primary penalty is now BIC-scaled: `ln(n) × Var(T)` (`≈ 4.88 × Var(T)` for `n = 132`). Break counts are explicitly reported across a four-penalty sensitivity grid (`0.5 × Var`, `2.0 × Var`, `ln(n) × Var`, and `2 · ln(n) × Var`) so readers can see which shifts persist under heavier penalisation.

## Panel Econometrics and Granger Causality

In `05_Econometrics_VAR_Granger.ipynb`, explanatory links and temporal precedence are tested separately:

- **Complete-case Pooled OLS with HC3 standard errors:** Fitted strictly on observed Dynamic World rows (`n = 561`, no zero-filling):

$$\mathrm{Radiance}_{it} = \beta_0 + \beta_1\,\mathrm{NDVI}_{it} + \beta_2\,\mathrm{BuiltUp}_{it} + \varepsilon_{it}$$

  VIF checks predictor independence, and the Breusch–Pagan test checks residual variance constancy. Because Breusch–Pagan rejects homoskedasticity ($p = 0.0041$), inference uses `HC3` heteroskedasticity-robust standard errors.
- **Robustness comparisons:** Alongside the baseline pooled model, the notebook estimates an un-interpolated clear-sky pooled model (`n = 493`, HC3) and a **Region Fixed Effects** model (`n = 561`, HC3) to verify whether the pooled built-up slope captures cross-regional differences or within-region monthly changes.
- **Stationary VAR and Granger causality:** Using the complete `132`-month baseline panel (`radiance` and `mean_ndvi`), each series is first tested with Augmented Dickey–Fuller (ADF). Any non-stationary series ($p > 0.05$) is first-differenced (and series lengths aligned) before selecting the VAR lag order via AIC (`maxlags = 5`) and running the `ssr_ftest` Granger test (`mean_ndvi → radiance`). This avoids spurious causality caused by shared trends or unit roots.

## SARIMAX Specification and Residual Checks

In `06_SARIMA_Forecasting.ipynb`, `statsmodels.tsa.statespace.SARIMAX` fits a **regression with SARIMA errors**, where both regular and seasonal differencing apply to the regression residual $(R_t - \boldsymbol{\theta}^\top X_t)$ rather than leaving $X_t$ in raw levels:

$$\Phi(B)\,\Phi_s(B^s)\,(1 - B)^d\,(1 - B^s)^D \left(R_t - \boldsymbol{\theta}^\top X_t\right) = \Theta(B)\,\Theta_s(B^s)\,\varepsilon_t$$

- **Exogenous variable:** Full-decade models (2014–2024) use `mean_ndvi` alone because it is completely observed across all `132` months. Excluding `builtup_fraction` here avoids injecting artificial zeros prior to mid-2015.
- **2025 exogenous trajectory:** Rather than carrying December 2024 NDVI flat through 2025 (which removes vegetation seasonality), the illustrative 12-month forecast feeds each site's historical 2014–2024 **calendar-month median NDVI climatology** for January–December 2025. This assumes typical seasonal vegetation behaviour during the forecast horizon.
- **Order selection:** Raw series stationarity is checked with ADF to set $d \in \{0, 1\}$. Seasonal differencing is held fixed at $D = 1, s = 12$ so AIC values remain strictly comparable across candidates $p, q \in \{0, 1, 2\}$ and $P, Q \in \{0, 1\}$. Among converged fits, the lowest-AIC order is selected per region.
- **Corrected Ljung–Box test:** The first `12 · D + d` initialisation residuals are discarded before testing residual autocorrelation at lags `10` and `12`. Degrees of freedom are adjusted for the fitted ARMA parameters via `model_df = p + q + P + Q` (`df = lag - k`), replacing the unadjusted `df = 10` check used earlier.
- **Scope note:** No out-of-sample holdout backtest (RMSE/MAE/MAPE) is included because the study's objective is structural diagnosis and seasonal characterisation rather than benchmarking predictive accuracy.
