# Results, Robustness Checks, and Conclusions

Every table and figure reported here comes directly from the saved cell outputs of notebooks `02` through `06`. Methodological justifications and equations are documented in [methodology.md](methodology.md).

## Data Cleaning and Cloud-Mask Audit

Astronomical and viewing-angle filtering (`02_Data_Cleaning_and_EDA.ipynb`) retained between `17.67%` and `22.15%` of raw daily `VNP46A1` observations across the seven sites. Variance fell by more than `90%` everywhere except Varanasi, where cleaned variance rose slightly (`-20.31%` reduction) because dense, variable urban lighting remained after removing atmospheric extremes.

Decoding `QF_Cloud_Mask` bits 6–7 quantifies how often clouds overlap with astronomically clean nights and how much monsoon coverage is lost under strict `Confident Clear` (`cloud_conf == 0`) filtering:

| Region | Raw Nights | Clean Nights (%) | Variance Red. (%) | Cloud-Flagged `2\|3` (%) | Cirrus (%) | Snow/Ice (%) | Conf. Clear Months (`2014–24`) | Max Consec. Missing | Mean Rad (All Clean → Clear-Sky) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hanle** | 3,951 | 875 (`22.15%`) | `99.82%` | `20.0%` | `11.3%` | `41.1%` | `130 / 132` | 1 | `0.354 → 0.353` |
| **Varanasi** | 3,951 | 744 (`18.83%`) | `-20.31%` | `34.4%` | `24.3%` | `0.5%` | `122 / 132` | 2 | `18.076 → 22.729` |
| **Araku** | 3,952 | 709 (`17.94%`) | `93.67%` | `49.8%` | `32.0%` | `0.0%` | `105 / 132` | 4 | `1.467 → 1.843` |
| **Sohra** | 3,949 | 787 (`19.93%`) | `90.91%` | `49.0%` | `28.8%` | `0.4%` | `111 / 132` | 3 | `1.694 → 2.519` |
| **Spiti** | 3,951 | 784 (`19.84%`) | `98.17%` | `23.5%` | `6.4%` | `69.9%` | `132 / 132` | 0 | `0.692 → 0.755` |
| **Kutch** | 3,956 | 699 (`17.67%`) | `99.88%` | `25.5%` | `17.6%` | `0.0%` | `120 / 132` | 3 | `0.312 → 0.296` |
| **Wayanad** | 3,952 | 700 (`17.71%`) | `99.62%` | **`67.6%`** | `49.1%` | `0.0%` | **`90 / 132`** | **6** | `0.579 → 0.621` |

*Takeaway:* Cloud attenuation measurably dims the three wettest/cloudiest sites (Varanasi, Araku, Sohra) as well as Wayanad, but high-altitude dry sites (Hanle, Spiti) and arid Kutch show very small mean shifts. Mean radiance columns above are computed over `2014–2024` daily observations in `nW cm⁻² sr⁻¹`.

## STL Trends, PELT Break Sensitivity, and Clear-Sky Check

Values below reflect the LOESS **STL trend component** ($T_t$) in `nW cm⁻² sr⁻¹`, comparing the baseline `132`-month panel against the strict clear-sky robustness panel (`04_Trend_Seasonality_ChangePoint.ipynb`). Missing monsoon months in the clear-sky series are linearly interpolated strictly for this STL/PELT comparison.

| Region | Baseline STL (`2014-01 → 2024-12`) | Base % Change | Clear-Sky STL (`2014-01 → 2024-12`) | CS % Change | Monthly Corr *r* | Breaks `0.5V` → `2V` → `BIC` → `2×BIC` | Primary BIC Break Dates |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Hanle** | `0.42 → 0.33` | `-21.9%` | `0.41 → 0.34` | `-16.3%` | `0.895` | `8 → 6 → 3 → 3` | `2015-09, 2019-11, 2021-12` |
| **Varanasi** | `14.27 → 24.47` | `+71.5%` | `17.98 → 31.16` | `+73.3%` | `0.785` | `6 → 3 → 2 → 2` | `2017-05, 2022-05` |
| **Araku** | `0.98 → 2.89` | `+193.8%` | `1.01 → 4.25` | `+320.9%` | `0.761` | `9 → 4 → 3 → 2` | `2018-08, 2022-05, 2024-01` |
| **Sohra** | `0.84 → 1.62` | `+93.6%` | `1.91 → 2.61` | `+36.7%` | `0.711` | `10 → 7 → 5 → 4` | `2014-06, 2016-12, 2019-11, 2021-12, 2023-08` |
| **Spiti** | `0.64 → 0.52` | `-19.1%` | `0.80 → 0.49` | `-39.3%` | `0.815` | `14 → 6 → 4 → 2` | `2015-09, 2018-03, 2021-12, 2024-06` |
| **Kutch** | `0.36 → 0.28` | `-22.7%` | `0.35 → 0.30` | `-14.4%` | `0.942` | `12 → 6 → 3 → 3` | `2015-09, 2019-11, 2021-07` |
| **Wayanad** | `0.46 → 1.02` | `+124.0%` | `0.37 → 1.96` | `+434.9%` | `0.908` | `6 → 3 → 2 → 2` | **`2021-12, 2023-08`** |

Notable patterns:

- **Penalty sensitivity:** Under the earlier `0.5 × Var` penalty, Hanle split into `8` breaks and Spiti into `14`, confirming over-segmentation on smooth low-variance curves. Moving to BIC (`ln(n) × Var`) collapses those counts to `3` and `4` (and `3` and `2` at `2×BIC`).
- **Wayanad's acceleration is not a cloud artefact:** Baseline STL radiance roughly doubled (`0.46 → 1.02`, `+124.0%`), and the clear-sky trend rose even more steeply (`0.37 → 1.96`). The two breaks **`2021-12`** and **`2023-08`** stay identical under BIC, `2×BIC`, and clear-sky filtering (with clear-sky adding `2024-06`).
- **Varanasi's `14.27 → 24.47` figure:** This specifically represents the extracted STL trend component rather than raw daily observations; on clear-sky nights the STL trend scales higher (`17.98 → 31.16`) with virtually the same proportional rise (`+71.5%` vs `+73.3%`).
- **Hanle remains low and stable:** Its trend sits near `0.33–0.42 nW cm⁻² sr⁻¹` on both baseline and clear-sky series, with BIC breaks bracketing the `2019-11` to `2021-12` trough and recovery period.

## Complete-Case OLS Robustness Table

All regression specifications (`05_Econometrics_VAR_Granger.ipynb`) exclude the `363` missing Dynamic World `builtup_fraction` rows rather than zero-filling them, and report `HC3` heteroskedasticity-robust standard errors.

| Model (all HC3 SEs) | *n* | *R*² | Adj. *R*² | `builtup_fraction` (SE, *p*) | `mean_ndvi` (SE, *p*) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Baseline Complete-Case Pooled OLS** | 561 | `0.5050` | `0.5032` | **`+43.700`** (`2.421`, `p = 7.52×10⁻⁷³`) | `-2.568` (`0.447`, `p < 0.0001`) |
| **Clear-Sky Complete-Case Pooled OLS** | 493 | `0.5105` | `0.5086` | **`+49.950`** (`2.964`, `p = 1.00×10⁻⁶³`) | `-1.975` (`0.543`, `p = 0.0003`) |
| **Baseline Complete-Case + Region FE** | 561 | `0.8242` | `0.8216` | `-3.401` (`5.585`, `p = 0.5426`) | `-0.284` (`1.633`, `p = 0.8621`) |

Diagnostics for the primary baseline model:

- **VIF:** `1.03` for both `mean_ndvi` and `builtup_fraction` (`3.63` on the intercept), ruling out multicollinearity.
- **Breusch–Pagan:** LM = `11.0156`, `p = 0.0041`, motivating `HC3` standard errors.
- **Durbin–Watson:** `0.765`, indicating positive serial correlation across months within each site.
- **Between-region vs within-region interpretation:** Removing zero-filled rows *strengthens* the pooled built-up relationship (`R²` rises from `0.438` previously to `0.505`, and `0.511` on un-interpolated clear-sky months). Adding Region Fixed Effects lifts `R²` to `0.824` and renders both slopes statistically insignificant—showing that the strong pooled `builtup_fraction` coefficient reflects **cross-regional differences** in urbanisation (Varanasi vs rural/protected landscapes), not short-term monthly fluctuations inside a single site.

## Stationary Granger Causality (`mean_ndvi → radiance`)

Each series was tested for unit roots via ADF before fitting the VAR (`maxlags = 5`, AIC lag selection) over the complete `132`-month baseline panel (`05_Econometrics_VAR_Granger.ipynb`).

| Region | ADF Raw *p* (`rad` / `ndvi`) | Transform Applied | Optimal Lag (AIC) | *F*-stat | *p*-value | Significant (*p* < 0.05) |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| **Hanle** | `0.0137 / 0.0308` | Levels (both stationary) | 5 | `3.673` | `0.0040` | **Yes** |
| **Varanasi** | `0.9917 / 0.5458` | `Δrad, Δndvi` | 5 | `15.317` | `<0.0001` | **Yes** |
| **Araku** | `0.9989 / 0.4915` | `Δrad, Δndvi` | 5 | `6.143` | `<0.0001` | **Yes** |
| **Sohra** | `0.4907 / 0.2367` | `Δrad, Δndvi` | 5 | `5.340` | `0.0002` | **Yes** |
| **Spiti** | `0.0004 / 0.5729` | `rad` (levels), `Δndvi` | 5 | `2.636` | `0.0270` | **Yes** |
| **Kutch** | `0.3785 / 0.0029` | `Δrad`, `ndvi` (levels) | 5 | `7.963` | `<0.0001` | **Yes** |
| **Wayanad** | `0.9990 / 0.0855` | `Δrad, Δndvi` | 5 | `1.836` | `0.1112` | **No** |

After proper stationarity differencing, past NDVI still Granger-causes radiance in **6 of 7 regions**. Wayanad remains the sole exception (`p = 0.1112`), consistent with a site where non-vegetation dynamics (such as rapid post-2020 infrastructure and tourism growth) dominate temporal variation.

## SARIMAX Summary and Corrected Ljung–Box Diagnostics

All seven AIC-selected models (`exog = mean_ndvi`, `D = 1, s = 12` fixed) achieved `converged = True` in `06_SARIMA_Forecasting.ipynb`. Ljung–Box is evaluated after discarding the `12 · D + d` initialisation residuals with `model_df = k` (`p + q + P + Q`). The rightmost column shows the previous fixed `(1,d,1)(1,1,1,12)` specification evaluated with the same post-burn correction (`df = 6`).

| Region | ADF Raw *p* | *d* | Selected Order | *k* | AIC | LB Lag-10 (`df / p`) | LB Lag-12 (`df / p`) | White Noise (Lag 10)? | Prior Fixed `(1,d,1)(1,1,1,12)` Post-Burn `df=6` *p* |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hanle** | `0.0137` | 0 | `(1,0,1)×(0,1,1,12)` | 3 | `-208.96` | `7 / 0.7748` | `9 / 0.7470` | **Yes** | `0.5277` |
| **Varanasi** | `0.9917` | 1 | `(1,1,2)×(0,1,1,12)` | 4 | `660.72` | `6 / 0.0116` | `8 / 0.0320` | **No** | `0.0072` |
| **Araku** | `0.9989` | 1 | `(0,1,2)×(0,1,1,12)` | 3 | `191.86` | `7 / 0.3610` | `9 / 0.5286` | **Yes** | `0.3358` |
| **Sohra** | `0.4907` | 1 | `(0,1,2)×(0,1,1,12)` | 3 | `246.56` | `7 / 0.0685` | `9 / 0.1075` | **Yes** | `0.0009` |
| **Spiti** | `0.0004` | 0 | `(1,0,2)×(1,1,1,12)` | 5 | `62.81` | `5 / 0.7324` | `7 / 0.7248` | **Yes** | `0.2307` |
| **Kutch** | `0.3785` | 1 | `(0,1,2)×(0,1,1,12)` | 3 | `-238.31` | `7 / 0.0001` | `9 / 0.0001` | **No** | `0.0009` |
| **Wayanad** | `0.9990` | 1 | `(0,1,2)×(1,1,0,12)` | 3 | `-97.07` | `7 / 0.1895` | `9 / 0.2779` | **Yes** | `0.0383` |

Correcting Ljung–Box degrees of freedom revealed that the earlier fixed `(1,d,1)(1,1,1,12)` model passed white-noise screening in only `3` of `7` regions (Varanasi dropped from the misreported `0.0609` to `0.0072`). Per-region AIC order selection raises white-noise adequacy to **5 of 7 regions** (adding Sohra and Wayanad). Varanasi (`p = 0.0116`) and Kutch (`p = 0.0001`) still retain residual autocorrelation—likely reflecting episodic urban/festival pulses (such as Diwali or Rann Utsav) and variance heterogeneity not captured by linear Gaussian SARIMAX with `mean_ndvi` alone.

## Regional Synthesis and Boundaries of Inference

- **Hanle** holds the lowest, flattest radiance baseline alongside Kutch (`0.33–0.42 nW cm⁻² sr⁻¹` on the STL trend, virtually unchanged on clear-sky nights). This pattern is **consistent with** dark-sky conservation guidelines, though the satellite data alone cannot prove fixture compliance or zoning enforcement because no ground-level fixture, lighting-policy, or visitor datasets were analysed. *(Note for site descriptions: Hanle village and valley sit near `4,200 m`, while the Indian Astronomical Observatory ridge sits near `4,500 m`.)*
- **Wayanad** shows the clearest acceleration among rural/ecotourism landscapes, roughly doubling on the baseline STL trend (`0.46 → 1.02`) and climbing even steeper on clear-sky nights (`0.37 → 1.96`), with BIC breaks at `2021-12` and `2023-08` persisting across heavier penalties and cloud filtering.
- **Araku** exhibits a strong sustained rise (`0.98 → 2.89` baseline; `1.01 → 4.25` clear-sky), while **Sohra** shows noticeable cloud damping (`1.694 → 2.519` mean daily jump once cloudy nights are removed).
- **Spiti** and **Kutch** remain dim overall, with slight negative net STL changes over 2014–2024 and sensitivity to periodic snow/salt-flat reflectivity and seasonal events.
- **Varanasi** anchors the high-radiance urban end (`14.27 → 24.47` baseline STL trend; `17.98 → 31.16` clear-sky), confirming both persistent growth and strong episodic variability.

## Key Limitations

- **Cloud cover and monsoon gaps:** High cloud incidence prevents a complete gap-free clear-sky monthly series in Wayanad (`90/132` months), Araku (`105/132`), and Sohra (`111/132`), so clear-sky filtering is reported as a robustness check alongside the baseline `132`-month series.
- **Spatial footprint mismatch:** VIIRS radiance comes from a single `500 m` centre pixel, whereas Dynamic World built-up fraction and MODIS NDVI aggregate a `20 km` buffer.
- **Cross-sectional dominance in Pooled OLS:** Region Fixed Effects confirm that the positive `builtup_fraction` slope reflects differences across landscapes rather than short-term monthly change within individual sites.
- **Unmodelled local shocks:** Satellite radiance records upward photons without distinguishing streetlights, festivals, agriculture, or traffic. Residual autocorrelation remains in Varanasi and Kutch SARIMAX fits, and the illustrative 2025 forecast relies on historical NDVI climatology.
- **No ground-truth policy or fixture data:** Conclusions regarding protected zones (such as Hanle) remain observational associations rather than causal policy evaluations.
