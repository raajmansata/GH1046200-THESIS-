# Multi-Horizon, Uncertainty-Aware Kharif Rice Yield Forecasting

Code and data for the MSc thesis *How Early Can Kharif Rice Yield Be Forecast Reliably? A
Multi-Horizon and Uncertainty-Aware Machine-Learning Study Across Selected Indian Rice-Producing
Districts*.

**Author:** Raaj Mansata · MSc Data Science, AI & Digital Business
**Institution:** Gisma University of Applied Sciences, Berlin
**Supervisor:** Dr. Muhammad Afzal

---

## What this repository contains

| File | Description |
|---|---|
| `GH1046200.ipynb` | Complete analysis pipeline, saved with the outputs of the final run (17 December 2026). Runs end to end in Google Colab. |
| `crop-wise-area-production-yield.zip` | The full national DES/APY district-wise crop file (all crops and seasons). The notebook unzips it automatically and applies the filtering described in Section 3. |
| `nasa_power_monthly_v2.csv` | Monthly NASA POWER weather for the 22 district centroids, January–September, 1997–2022, as downloaded in the final run. |

---

## Study summary

District-level Kharif rice yield is forecast at three pre-harvest horizons — the end of June,
July and August — using only publicly available crop and reanalysis data. Seven models are
compared under expanding-window walk-forward validation with two automated leakage guards.
Uncertainty is quantified with split conformal prediction and compared directly against
quantile regression.

**Headline results**

- No model improves on a naive previous-year baseline in mean absolute error (0.368 t/ha at every horizon).
- Conformal intervals are well calibrated (coverage 0.929–0.935 against a 90% target); quantile-regression intervals cover only 0.559–0.591.
- Weather adds nothing to accuracy on the panel average, but contributes significantly more in rainfed districts than in irrigated ones.

---

## How to reproduce

1. Open `GH1046200.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Upload `crop-wise-area-production-yield.zip` (and, optionally, `nasa_power_monthly_v2.csv`) to the Colab session.
3. Run all cells.

If `nasa_power_monthly_v2.csv` is placed alongside the notebook, the weather download is skipped
and the cached file is used instead; otherwise the notebook downloads it from NASA POWER.

### Requirements

Python 3.10+ with `lightgbm`, `xgboost`, `shap`, `scikit-learn`, `pandas`, `numpy`,
`matplotlib` and `requests`. The first cell of the notebook installs any that are missing.

---

## Data sources

- **Crop data:** Directorate of Economics and Statistics (DES), Ministry of Agriculture and
  Farmers' Welfare, Government of India — district-wise Area, Production and Yield.
- **Weather data:** NASA POWER (https://power.larc.nasa.gov/), which combines the MERRA-2
  reanalysis with satellite-based radiation products. Meteorological variables are on a
  0.5° × 0.625° grid and solar radiation on a 1° × 1° grid.

## Reproducibility notes

- All randomness is controlled by a fixed seed (`RANDOM_SEED = 42`).
- Validation is expanding-window walk-forward; no random train-test splits are used.
- Two leakage guards run automatically before any result is produced: a horizon guard, which
  prevents any feature from a month later than the cutoff entering that horizon's feature set,
  and a climatology guard, which restricts the weather-anomaly baseline to training years only.
- Monthly NASA POWER precipitation is reported as an average daily rate in mm/day and is
  converted to a monthly total in millimetres before any cumulative or anomaly feature is built.

## Scope

The study covers 22 districts across Punjab, Uttar Pradesh, Chhattisgarh, Andhra Pradesh and
Madhya Pradesh. West Bengal and Odisha are outside its scope: in the DES/APY series their
monsoon rice is recorded under the seasonal labels *Winter* and *Autumn* rather than *Kharif*,
so the Kharif filter used here excludes them by construction. This is discussed in Section 5.4
of the thesis.

## Licence

Released for academic assessment and review. The underlying datasets remain subject to the
terms of their respective providers.
