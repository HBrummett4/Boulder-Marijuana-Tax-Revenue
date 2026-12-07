# Data

## raw/

The year-end revenue reports, exactly as downloaded from the City of Boulder's records portal. Never edited.

| File | Document ID | Downloaded | Bytes |
|---|---|---|---|
| revenue-2018.pdf | 194398 | 2026-10-19 | 617,609 |
| revenue-2019.pdf | 194399 | 2026-10-19 | 629,675 |
| revenue-2020.pdf | 194400 | 2026-10-19 | 1,322,800 |
| revenue-2021-12.pdf | 194358 | 2026-11-01 | 913,457 |
| revenue-2022-12.pdf | 194371 | 2026-11-01 | 635,976 |
| revenue-2023-12.pdf | 194384 | 2026-11-01 | 1,797,079 |
| revenue-2024-12.pdf | 194397 | 2026-11-01 | 723,920 |

The 2018–2020 reports were downloaded on October 19, 2026, during the Chapter 9 exercise (saved then as boulder-revenue-2018.pdf, -2019.pdf, and -2020.pdf), and copied here under new names, so they don't appear in download-log.csv.

`01_collection.ipynb` writes `raw/download-log.csv` with the ID, date, and size of every file it downloads.

## processed/

Tables extracted from the PDFs by `02_extraction.ipynb`.

### Cleaning

The numbers come from chart labels and table rows, so "cleaning" here means turning labels into checked values:

1. **Read words with positions.** pdfplumber for pages with a text layer (2020–2024); Tesseract OCR for the image charts (2018–2019), at 300 and 400 dpi with three page-segmentation modes, combined, with duplicates removed.
2. **Assign labels.** Each dollar label in a trend chart goes to the nearest year label; y-axis labels (left of x = 120) are dropped. In each year the largest label is the total, the smallest medical, the middle recreational. Pie slices are named by the nearest caption ("Share-Back", "Excise") and by matching the trend chart's medical figure.
3. **Convert.** `$1,234,567` becomes the integer 1234567.
4. **Validate.** A trend-chart year is kept only if total = medical + recreational within $10; a pie only if its recreational slices add up to the trend chart's recreational figure; Table 1 only if its headers are the report year and the year before. Anything that fails is printed and left out, not guessed. One value failed (2015 in the 2018 report, outside the series).
5. **Keep every printing.** A year printed in more than one report gets a row for each printing; `03_analysis.ipynb` uses the latest and lists the differences in `output/tables/restatements.csv`.

### Data dictionary

`revenue_long.csv` has 135 rows, one per number read from a report:

| Column | Type | Meaning |
|---|---|---|
| report_year | integer | The report the number was printed in (2018–2024) |
| report_file | text | Its file in `raw/` |
| page | integer | The page it's on (1-based) |
| tool | text | `pdfplumber` (text layer) or `tesseract` (OCR) |
| source | text | `trend chart`, `distribution pie`, `Table 1`, or `Other Tax Revenues` |
| year | integer | The year the number describes |
| measure | text | See below |
| amount | integer | US dollars |

| measure | Source | Meaning |
|---|---|---|
| `medical` | trend chart | Medical marijuana tax (3.86% base sales and use tax) |
| `recreational` | trend chart | Recreational marijuana tax: 3.86% base + 3.5% additional + 5% excise |
| `total` | trend chart | medical + recreational; excludes the state share-back |
| `medical_base` | pie | Medical, 3.86% base tax (report year only) |
| `rec_base` | pie | Recreational, 3.86% base tax |
| `rec_additional_excise` | pie | Recreational, 3.5% additional tax + 5% excise tax |
| `state_share_back` | pie | Colorado's share-back payment to the city |
| `sales_use_tax_total` | Table 1 | Total sales and use tax, including audit revenue |
| `rec_excise_tax` | Other Tax Revenues | Recreational marijuana 5% excise tax |

### Sample

The 11 rows the December 2024 report contributes for its own year and the year before (its trend chart also gives 2021–2023):

| report_year | report_file | page | tool | source | year | measure | amount |
|---|---|---|---|---|---|---|---|
| 2024 | revenue-2024-12.pdf | 9 | pdfplumber | trend chart | 2024 | medical | 52937 |
| 2024 | revenue-2024-12.pdf | 9 | pdfplumber | trend chart | 2024 | recreational | 2603695 |
| 2024 | revenue-2024-12.pdf | 9 | pdfplumber | trend chart | 2024 | total | 2656633 |
| 2024 | revenue-2024-12.pdf | 9 | pdfplumber | distribution pie | 2024 | medical_base | 52937 |
| 2024 | revenue-2024-12.pdf | 9 | pdfplumber | distribution pie | 2024 | rec_base | 1262688 |
| 2024 | revenue-2024-12.pdf | 9 | pdfplumber | distribution pie | 2024 | rec_additional_excise | 1341007 |
| 2024 | revenue-2024-12.pdf | 9 | pdfplumber | distribution pie | 2024 | state_share_back | 529220 |
| 2024 | revenue-2024-12.pdf | 2 | pdfplumber | Table 1 | 2023 | sales_use_tax_total | 175517129 |
| 2024 | revenue-2024-12.pdf | 2 | pdfplumber | Table 1 | 2024 | sales_use_tax_total | 173908431 |
| 2024 | revenue-2024-12.pdf | 2 | pdfplumber | Other Tax Revenues | 2023 | rec_excise_tax | 263911 |
| 2024 | revenue-2024-12.pdf | 2 | pdfplumber | Other Tax Revenues | 2024 | rec_excise_tax | 156990 |

## What's not here, and why

- **Personal information.** The reports hold citywide totals only. The 2018 report's cover names a staff member with an email address and phone number; the extraction keeps only dollar figures, so none of that is in `processed/`.
- **OCR page images.** Rendered in memory and never saved; the PDFs recreate them.

## Known issues

- The 2018 and 2019 charts are images, read by OCR. Every value passed the checks above, but an OCR misread that happened to keep a year's sum would not be caught.
- A year can be printed in more than one report, and later printings can be restatements (see `output/tables/restatements.csv`).
- The 2020 report's Other Tax Revenues table isn't readable as text; 2020's excise figure comes from the 2021 report.
- The state share-back is printed only for each report's own year, so it is missing for 2017.
