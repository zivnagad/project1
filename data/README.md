# Data provenance and conventions

These are exact copies of the two CSV files already present in the original repository at commit `3ff2d8614f79799c4033c6a61b3f92429bec806e`.

| Current filename | Original filename | Source stated in original notebook |
| --- | --- | --- |
| `ta125_stocks.csv` | `מניות תל אביב 125.csv` | First International Bank; described as a private export |
| `building_permits.csv` | `עותק של heter_yr_yv_01_2021(1).csv` | Israel Central Bureau of Statistics |

The original notebook was submitted in June 2024. The stock snapshot date, original download URLs and redistribution terms are not documented. This revision does not invent dates, licenses or links. Existing publication does not by itself establish redistribution permission.

## Stock fields used

| Original field | Revised field | Convention |
| --- | --- | --- |
| `מספר נייר` | `security_id` | Security identifier; not a model feature |
| `שם עברי` | `company_name` | Original Hebrew name, never reversed in the data |
| `ענף פעילות` | `sector_he`, `sector` | Original classification with an English display mapping |
| `שווי שוק בשקלים` | `market_cap_ils` | ILS, explicitly stated by the source header |
| `תשואה חודש` … `תשואה 3 שנים` | `return_1m_pct` … `return_3y_pct` | Supplied trailing percentages; price/total-return convention unverified |
| `תשואת דיבידנד` | `dividend_yield_pct` | Primary numeric yield; unavailable values retained as missing |
| `שעור רווח נקי להון העצמי` | `roe_pct` | Primary numeric ROE; unavailable values retained as missing |
| `הון למאזן` | `equity_ratio_pct` | Equity/assets in percent units, not a 0–1 fraction |
| `הון עצמי` | `equity_source_units` | Source units not independently documented |
| `סטיית תקן חודש` | `reported_std_pct` | Source-reported percentage; sampling, lookback and annualization unverified |

The notebooks include the complete mapping of all 36 original columns. Numeric parsing strips commas, whitespace and percent signs. A value `5.37%` becomes `5.37`; blank, standalone `%`, and dash-only values become missing. Monetary fields without verified units retain the `source_units` suffix. Some formatted percentage columns contain zero where the primary numeric column is missing; these zeros are not substituted into the primary analysis.

## Construction extract

The file has 1,057 locality rows, identifier/name/municipal-description columns, 2015–2023 annual columns, and `2024 ינואר עד מרץ` (January–March 2024). Thousands separators must be removed before conversion. Missing values remain missing; totals report available observations. The exact counted unit is not independently verified from this extract, so plots say "sum of supplied locality values" rather than asserting permit or dwelling counts.

The partial 2024 period is separate from full years. No comparable first-quarter 2023 column is supplied. No national-coverage guarantee or company-level connection is assumed.
