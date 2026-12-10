# TA-125 Stock Analysis

An academic exploratory data analysis project examining stock returns, dividend yields, company fundamentals and sector differences in a historical TA-125 dataset, with a contextual construction-data case study.

**Original authors:** Chen Magnezi, Ziv Nagad and Doron Shalmiav · Group 41 · June 2024 academic submission.

## Explore the analysis

| Version | Notebook |
| --- | --- |
| English | [TA-125 analysis — English](notebooks/ta125_analysis_EN.ipynb) |
| עברית | [ניתוח ת״א־125 — עברית](notebooks/ta125_analysis_HE.ipynb) |

Both notebooks contain the same calculations, executed results and validation checks. Explanatory text and chart headings are localized. Original Hebrew company names remain unchanged; English outlier charts use security identifiers.

## Research questions

- How are annual stock returns associated with dividend yields, return on equity and market capitalization?
- Which sectors contain annual-return outliers, and how do sector summaries differ across trailing horizons?
- What do construction data and capital-structure measures describe, and where do the available data limit interpretation?

## Data

- **Stock snapshot:** 125 companies, 36 original variables; 124 observed annual returns. The original submission attributes the export to the First International Bank. The exact snapshot date and redistribution terms are undocumented.
- **Construction extract:** 1,057 locality rows, annual columns for 2015–2023 and a separate January–March 2024 column; attributed in the original submission to the Israel Central Bureau of Statistics.
- The datasets are preserved byte-for-byte under descriptive filenames in `data/`. No new external data were added. See [data provenance and definitions](data/README.md) for known gaps, units and missing-value conventions.

The submission year does not establish the stock observation date. The construction unit cannot be independently certified from the supplied extract alone.

## Methods

Python, Pandas, NumPy, Matplotlib and Seaborn support numeric normalization, missing-value audits, pairwise Pearson and Spearman correlations, dividend-yield sensitivity analysis, 1.5 × IQR outlier detection, equal-weight sector means and medians, corrected construction totals, and exploratory capital-structure comparisons.

Missing values remain missing in the main analysis. Zero-filled dividend estimates are explicitly labeled sensitivity scenarios. Percentages remain in percentage points, and sample sizes accompany comparisons.

## Selected findings

- Of 124 companies with an annual return, 40 have negative and 84 have nonnegative returns.
- The annual-return IQR fences are approximately −55.711% and 77.539%. Ten companies exceed the upper fence; five belong to Technology under the supplied classification. Both lower outliers also belong to Technology.
- Under the original missing-dividend-as-zero assumption, mean dividend yield is 2.158% in the negative-return group and 3.675% in the nonnegative group. The notebooks also show observed-only estimates; missing yield does not establish nonpayment.
- Corrected supplied construction totals are 73,359 for 2021, 77,846 for 2022 and 73,222 for 2023. January–March 2024 totals 14,756 and is displayed separately. The 2023 total is about 5.94% below 2022.
- Equal-weight Real Estate and Construction mean returns are approximately −9.454% for three months, +0.828% for six months and +16.721% for one year. These are overlapping trailing horizons, not a time series or official sector-index returns.

These findings describe the supplied historical snapshot. They do not establish causality, forecast returns or identify safe investments.

## Corrections from the original submission

The revision fixes comma-separated construction values being converted to zero, includes annual returns in correlation analysis, corrects the dividend-group interpretation, separates full years from partial 2024 data, preserves missing financial values, and aligns cohort descriptions with their filters. The standard deviation across unequal return horizons is removed. The supplied standard-deviation column is explored only as an unverified source-reported measure.

See [revision notes](CHANGELOG.md). The complete original repository snapshot, including its notebook, README, CSVs and images, is preserved unchanged in [the original-submission archive](archive/original-submission.zip).

## Repository structure

```text
notebooks/
  ta125_analysis_EN.ipynb
  ta125_analysis_HE.ipynb
data/
  ta125_stocks.csv
  building_permits.csv
  README.md
archive/
  original-submission.zip
README.md
CHANGELOG.md
requirements.txt
```

Original root-level submission files, if still visible in the repository, are legacy compatibility copies; use `notebooks/` for the corrected analysis. Original artwork and the glossary screenshot are retained in the archive; the revised notebooks use a text glossary and analytical charts.

## Run locally

Use Python 3.12. The requirements pin the versions used to execute and validate this revision.

```bash
git clone https://github.com/zivnagad/project1.git
cd project1
python -m venv .venv
```

Activate the environment using `.venv\Scripts\activate` on Windows or `source .venv/bin/activate` on macOS/Linux, then:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open either notebook and choose **Restart Kernel and Run All**. The notebooks read local files and require no network calls once dependencies are installed. Each notebook ends with historical-snapshot validation checks.

## Limitations and future work

Source dates, some units, return conventions and the reported standard-deviation methodology need verification. Missingness, outliers, snapshot selection/survivorship, small sector groups and overlapping return horizons limit interpretation. Permit data are not linked to individual listed companies. A stronger follow-up would use dated, consistently defined price histories and matched quarterly construction observations.

Original source URLs and redistribution permissions were not recorded in the submission. No new data license is asserted by this revision.
