# Econometrics Coursework in R

Portfolio of individual coursework in econometrics at the University of Sydney
(School of Economics), written in R / R Markdown. It contains two pieces:

| Folder | Topic | Methods |
|---|---|---|
| `ECMT2130/` | Empirical CAPM on monthly US returns | Log returns and excess returns; OLS beta estimate; classical vs. Newey–West (HAC) standard errors; $t$-test of $\beta = 1.5$ |
| `ECMT3130/` | Forecasting the Reserve Bank of Australia cash rate | Official data via `readrba` / `readabs`; ACF/PACF and ADF-style tests; AR(1)–AR(4) and ARDL$(p,q)$ selection by SIC; rolling one-step-ahead forecasts; HAC-robust unbiasedness and efficiency tests; Diebold–Mariano tests; out-of-sample forecast for May 2026 |

## Files

```
ECMT2130/
  capm_ols_hac.Rmd          # CAPM estimation, robust inference
  data/empirical_capm.csv   # monthly teaching dataset (S&P 500, stock, T-bill)
ECMT3130/
  rba_cash_rate_forecast.Rmd  # full analysis, pulls data from RBA and ABS APIs
```

## Reproducing

- R >= 4.2 and RStudio (or `rmarkdown::render()`).
- ECMT3130 packages: `readrba`, `readabs`, `data.table`, `dplyr`, `lubridate`, `ggplot2`, `sandwich`, `lmtest`.
- ECMT2130 packages: `sandwich`, `lmtest`; run from inside `ECMT2130/` so the
  relative path `data/empirical_capm.csv` resolves.
- ECMT3130 downloads current RBA/ABS series at run time. Statistical agencies
  revise history and extend the series, so the last observations and hence the
  final forecast may differ slightly from the version submitted in May 2026.

## Notes

- Both files are individual work submitted for assessment; they were tidied
  after grading (template boilerplate removed, comments translated to English,
  dead code deleted). The estimation logic and results are unchanged.
- The `empirical_capm.csv` series is a teaching dataset distributed in the
  ECMT2130 tutorial; it is included only so the script runs out of the box.
