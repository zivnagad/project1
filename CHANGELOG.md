# Revision notes

## 2026-12-10 — Corrected bilingual portfolio edition

- Preserved the complete original GitHub ZIP, including all 11 original files, without changing its contents.
- Added equivalent Hebrew and English notebooks with local data paths, full source-column mapping and readable analytical charts.
- Kept missing profits, ROE and dividends missing; reported observed-only yields and a separately labeled zero-fill sensitivity scenario.
- Added annual returns to Pearson and Spearman comparisons and reported pairwise sample sizes.
- Retained IQR outliers, preserved company names and reported sector denominators.
- Corrected comma-separated construction-number parsing and kept partial 2024 data separate from annual totals.
- Corrected the dividend-group direction and positive half-year real-estate mean.
- Removed standard deviation across unequal return horizons and the unsupported safe/unsafe classification.
- Explicitly intersected low source-reported standard deviation and low equity ratio in the relevant sector comparison.
- Added original-author attribution, provenance gaps, definitions, limitations, pinned dependencies and historical-snapshot assertions.

## Preservation

`archive/original-submission.zip` is the exact ZIP downloaded from the original repository before this revision. It contains the original `41_TLV125INDEX_zcd.ipynb`, two CSVs, seven images and the original README. Original notebook remote links are historical and may need network access; the revised notebooks use local data.

## Validation

Both notebooks are executed from fresh kernels. Their analytical code is identical except for the language setting. Input copies and all archived files are checked against the original bytes. No new external datasets are introduced.
