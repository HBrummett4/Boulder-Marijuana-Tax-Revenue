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

`revenue_long.csv` has one row per number read from a report:

| Column | Meaning |
|---|---|
| report_year | The report the number was printed in (2018–2024) |
| report_file | Its file in `raw/` |
| page | The page it's on (1-based) |
| tool | `pdfplumber` (text layer) or `tesseract` (OCR) |
| source | `trend chart`, `distribution pie`, or `Table 1` |
| year | The year the number describes |
| measure | `medical`, `recreational`, `total` (trend chart); `medical_base`, `rec_base`, `rec_additional_excise`, `state_share_back` (pie); `sales_use_tax_total` (Table 1) |
| amount | US dollars |

A year printed in more than one report has a row for each printing.

## Known issues

- Some reports draw their marijuana charts as images, which need OCR.
- A year can be printed in two reports; the later printing may be a restatement.
