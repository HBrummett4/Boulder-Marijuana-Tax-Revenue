# Boulder Marijuana Tax Revenue, 2017–2024

Houston Brummett

Final Project for INFO 4617 Web Data Science, CU Boulder, Fall 2026.

This project asks how the City of Boulder's marijuana tax revenue changed from 2018 to 2024, and whether its share of the city's total sales and use tax rose or fell over those years. The answer comes from the Finance Department's year-end revenue reports, published as PDFs in the city's public records portal, which present one year at a time; this project builds them into one series. City Council and the Finance Department set Boulder's marijuana taxes, and a multi-year series shows how much of the budget depends on one industry.

- **The written analysis:** [report.md](report.md)
- **The original plan:** [proposal.md](proposal.md)

**Short answer.** Marijuana tax revenue was roughly level at \$4.9–5.7 million a year from 2017 to 2021, peaked at \$5.66 million in 2020, and fell to \$2.66 million in 2024. Its share of the city's total sales and use tax fell from 3.6% in 2018 to 1.5% in 2024 (2.9% to 1.4% leaving out the excise tax), while the total grew 24%.

## Repository layout

```
├── README.md                  this file
├── proposal.md                the project proposal
├── report.md                  the written analysis
├── environment.yml            conda environment
├── data/
│   ├── README.md              data notes, dictionary, and sample
│   ├── boulder-ca-bundle.pem  certificate bundle from Chapter 9
│   ├── raw/                   the seven reports as downloaded, and the download log
│   └── processed/
│       └── revenue_long.csv   every number extracted, with its source
├── notebooks/
│   ├── 01_collection.ipynb    finds and downloads the reports
│   ├── 02_extraction.ipynb    reads the numbers from the PDFs and checks them
│   └── 03_analysis.ipynb      tables, figures, and the restatement check
└── output/
    ├── figures/               fig1 (revenue by year), fig2 (share of sales and use tax)
    └── tables/                revenue by year, by type, and restatements
```

## Data

Seven year-end revenue reports, 2018 through December 2024, from the [Revenue Reports folder](https://documents.bouldercolorado.gov/WebLink/Browse.aspx?id=194345&dbid=0&repo=LF8PROD2) of the City of Boulder's records portal (Laserfiche WebLink). Each report covers its year and the year before, and its marijuana charts go back four years, so the series runs from 2017 to 2024.

| Report | Document ID |
|---|---|
| Revenue Report 2018 | 194398 |
| Revenue Report 2019 | 194399 |
| Revenue Report 2020 | 194400 |
| Revenue Report 2021.12 | 194358 |
| Revenue Report 2022.12 | 194371 |
| Revenue Report 2023.12 | 194384 |
| Revenue Report 2024.12 | 194397 |

The PDFs are in [`data/raw/`](data/raw/). [`data/README.md`](data/README.md) records when each was downloaded and its size, and has the data dictionary and a sample of the processed data.

## How to set up and run

You need [Anaconda or Miniconda](https://docs.conda.io/). Tesseract (for OCR) is installed by the environment, so nothing else is needed.

1. Create the environment and start Jupyter from Anaconda Prompt, in this folder:

   ```
   conda env create -f environment.yml
   conda activate boulder-revenue
   jupyter notebook
   ```

   Start Jupyter from the activated prompt, so Tesseract can find its DLLs and language files.
2. **Collection (optional).** The reports are already in `data/raw/`, so you can skip to step 3. To collect them yourself, put your own email address in `HEADERS` in `notebooks/01_collection.ipynb` and run it. Files already in `data/raw/` are not downloaded again, so with this repo's copies it makes only the four folder-listing requests.
3. **Extraction.** Run `notebooks/02_extraction.ipynb` (Kernel › Restart & Run All). It reads the PDFs and writes `data/processed/revenue_long.csv`. The OCR of the 2018 and 2019 pages is the slow part.
4. **Analysis.** Run `notebooks/03_analysis.ipynb`. It writes the tables in `output/tables/` and the figures in `output/figures/`.

Steps 3 and 4 read only the saved files and make no web requests. All three notebooks are saved with their output visible.

## Methods

- **Collection** ([`notebooks/01_collection.ipynb`](notebooks/01_collection.ipynb)): the folder page is built by JavaScript, so the notebook requests the same JSON folder listing the page uses (Chapter 8) to find each report's ID, then downloads each report once, following the collection rules below.
- **Extraction** ([`notebooks/02_extraction.ipynb`](notebooks/02_extraction.ipynb)): reads four things from each report. (1) The historical trend chart: medical, recreational, and total marijuana revenue for the report's year and the three years before. (2) The distribution pie: the report year's revenue split into medical base tax, recreational base tax, recreational additional + excise tax, and the state share-back. (3) Table 1: total sales and use tax for the report year and the year before. (4) The Other Tax Revenues table: the 5% recreational marijuana excise tax for the report year and the year before. The notebook finds the marijuana page by its chart title. The 2020–2024 charts draw their labels as text, which pdfplumber reads along with their positions on the page. The 2018 and 2019 charts are images, read with Tesseract OCR (Chapter 9) at two resolutions and three page-segmentation modes, combined, since one pass misses some labels. Each dollar label is assigned to the nearest year label.
- **Cleaning and validation** (same notebook): nothing is guessed. A year from the trend chart is kept only if its total equals medical + recreational within \$10; a pie only if its recreational slices add up to the trend chart's recreational figure; Table 1 only if its column headers are the report year and the year before. One value failed and was left out (2015 in the 2018 report, outside the series). The result is one long table, [`data/processed/revenue_long.csv`](data/processed/revenue_long.csv): 135 rows, one per number, recording the report, page, and tool it came from.
- **Analysis** ([`notebooks/03_analysis.ipynb`](notebooks/03_analysis.ipynb)): uses each year's latest printing, as Chapter 9's case study does, and computes marijuana revenue by year and type, its change from the year before, and its share of total sales and use tax, with and without the excise tax. It also compares every year printed in more than one report to find restatements.
- **Definitions.** "Marijuana revenue" is the city's trend-chart total: medical and recreational, where recreational is the 3.86% base tax, the additional 3.5% tax, and the 5% excise tax. It excludes the state share-back, which the reports print only for their own year (2018–2024). Total sales and use tax is Table 1's "Total Sales and Use Tax," which includes audit revenue. The excise tax isn't part of that total, so the share is computed two ways: all marijuana taxes, and excluding excise (the like-for-like share). Excise was \$0.8–1.3 million a year from 2017 to 2021, so the two differ by up to 0.88 percentage points.

## Findings

![Stacked bar chart of Boulder marijuana tax revenue by year, 2017–2024](output/figures/fig1_marijuana_revenue_by_year.png)

**Figure 1.** Boulder's marijuana tax revenue, almost all of it recreational, held between \$4.9 and \$5.7 million from 2017 to 2021, then fell each year to \$2.66 million in 2024.

![Line chart of marijuana revenue as a share of Boulder's total sales and use tax, with and without the excise tax, 2017–2024](output/figures/fig2_marijuana_share_of_sales_use_tax.png)

**Figure 2.** Measured either way, marijuana's share of Boulder's total sales and use tax peaked in 2020 and fell to about 1.5% by 2024, as marijuana revenue shrank while the city's total grew.

| Year | Marijuana revenue | Change | Total sales and use tax | Share | Share excl. excise |
|---|---:|---:|---:|---:|---:|
| 2017 | \$4,876,928 | — | \$134,538,892 | 3.62% | 2.94% |
| 2018 | \$5,057,825 | +3.7% | \$140,609,751 | 3.60% | 2.94% |
| 2019 | \$4,959,118 | −2.0% | \$141,954,650 | 3.49% | 2.91% |
| 2020 | \$5,655,388 | +14.0% | \$135,195,413 | 4.18% | 3.43% |
| 2021 | \$5,638,279 | −0.3% | \$152,302,653 | 3.70% | 2.82% |
| 2022 | \$4,556,466 | −19.2% | \$169,112,615 | 2.69% | 2.24% |
| 2023 | \$3,288,918 | −27.8% | \$175,517,129 | 1.87% | 1.72% |
| 2024 | \$2,656,633 | −19.2% | \$173,908,431 | 1.53% | 1.44% |

- **Revenue peaked in 2020 and has fallen since.** It was roughly level from 2017 to 2021, peaking at \$5.66 million in 2020, the year total sales and use tax fell 4.8%. It then fell three years in a row, to \$2.66 million in 2024: 53% below the peak and 47% below 2018.
- **Its share of sales and use tax fell.** From 3.6% in 2018 (and 4.2% in 2020) to 1.5% in 2024; excluding excise, from 2.9% (3.4% in 2020) to 1.4%. Total sales and use tax grew 24%, from \$140.6 million to \$173.9 million.
- **Recreational is almost all of it.** Medical marijuana tax fell 87%, from \$394,371 in 2018 to \$52,937 in 2024. The state share-back adds \$0.53–0.89 million a year on top.
- **The sales-tax decline started in 2021.** The 2021 total was flat only because the excise tax rose 31%; without excise, marijuana revenue fell 7.3% that year.
- **Restatements.** The city revised 2022 from \$4,417,048 to \$4,556,466 (+\$139,418), correcting an error the 2023 and 2024 reports footnote. Smaller revisions changed the 2017 and 2018 medical/recreational split and 2018's total sales and use tax (−\$38,959). None changes the findings. The list is in [`output/tables/restatements.csv`](output/tables/restatements.csv).

The data shows what changed, not why: the reports have no prices, sales volumes, or store counts. [report.md](report.md) covers this and the other limitations.

## Collection rules

- Every request sends a User-Agent with a contact address.
- 30 seconds between requests, and each file is downloaded once; later runs read the saved copy.
- At most 11 requests on a fresh run (4 folder listings and 7 downloads). My run made 8, since the 2018–2020 reports were already saved. Chapter 9 reports that the portal stopped answering after 13 to 17 requests in a row on October 6, 2026.
- Certificates are checked with the bundle; verification is never turned off.
- robots.txt and terms: checked November 29, 2026. `https://documents.bouldercolorado.gov/robots.txt` doesn't exist, and neither the records portal nor bouldercolorado.gov publishes terms of use covering automated access. With no rules published, the collection follows the limits above.

## Personal information, and what's left out of the repo

- **No personal data was collected.** The figures are citywide totals with no taxpayer names.
- **Staff contact details are left out.** The 2018 report's cover names a city staff member with an email address and phone number. The extraction keeps only dollar figures from the marijuana page, Table 1, and the Other Tax Revenues table, so no names or contact details are in `data/processed/`.
- **The original PDFs are included**, because they are public records the city publishes for anyone to download, and including them lets the extraction be re-run without contacting the city's server.
- **Not included:** the page images rendered for OCR (they are made in memory and never saved, and the PDFs can recreate them), Jupyter checkpoints and caches (`.gitignore`), and any keys or secrets (the project uses none; `.gitignore` excludes `api_keys.json` and `.env` anyway).

## AI assistance

I used Claude (Anthropic) throughout this project. It helped draft the proposal and this README, wrote the starter collection notebook and the extraction and analysis notebooks, drafted [report.md](report.md) from the notebooks' results, and made the presentation slides. I ran the collection, checked robots.txt and the city's terms, and reviewed and edited the notebooks, the README, and the report.
