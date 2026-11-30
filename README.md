# Boulder Marijuana Tax Revenue, 2017–2024

Houston Brummett

Final Project for INFO 4617 Web Data Science, CU Boulder, Fall 2026.

This project asks how the City of Boulder's marijuana tax revenue changed from 2018 to 2024, and whether its share of the city's total sales and use tax rose or fell over those years. The answer comes from the Finance Department's year-end revenue reports, published as PDFs in the city's public records portal, which present one year at a time; this project builds them into one series. City Council and the Finance Department set Boulder's marijuana taxes, and a multi-year series shows how much of the budget depends on one industry. The full plan is in [proposal.md](proposal.md).

## Data

Seven year-end revenue reports, 2018 through December 2024, from the [Revenue Reports folder](https://documents.bouldercolorado.gov/WebLink/Browse.aspx?id=194345&dbid=0&repo=LF8PROD2) of the City of Boulder's records portal. Each report covers its year and the year before, so the series runs from 2017 to 2024.

| Report | Document ID |
|---|---|
| Revenue Report 2018 | 194398 |
| Revenue Report 2019 | 194399 |
| Revenue Report 2020 | 194400 |
| Revenue Report 2021.12 | 194358 |
| Revenue Report 2022.12 | 194371 |
| Revenue Report 2023.12 | 194384 |
| Revenue Report 2024.12 | 194397 |

The PDFs are in [`data/raw/`](data/raw/), and [`data/README.md`](data/README.md) records when each was downloaded and its size. The figures are citywide totals with no taxpayer names; staff contact details printed on report covers are left out of the dataset.

## Methods

- **Collection** ([`notebooks/01_collection.ipynb`](notebooks/01_collection.ipynb)): requests the portal's JSON folder listing, as the folder page does (Chapter 8), to find each report's ID, then downloads each report once, with an identifying User-Agent and 30 seconds between requests.
- **Extraction** ([`notebooks/02_extraction.ipynb`](notebooks/02_extraction.ipynb)): reads three things from each report. (1) The historical trend chart: medical, recreational, and total marijuana revenue for the report's year and the three years before. (2) The distribution pie: the report year's revenue split into medical base tax, recreational base tax, recreational additional + excise tax, and the state share-back. (3) Table 1: total sales and use tax for the report year and the year before. The notebook finds the marijuana page by its chart title. The 2020–2024 charts draw their labels as text, which pdfplumber reads with their positions on the page. The 2018 and 2019 charts are images, read with Tesseract OCR (Chapter 9) at two resolutions and three page-segmentation modes, combined, since one pass misses some labels. Each dollar label is assigned to the nearest year label. A year is kept only if its total equals medical + recreational within \$10, and the pie only if its recreational slices add up to the trend chart's figure. The result is one long table, [`data/processed/revenue_long.csv`](data/processed/revenue_long.csv), with one row per number and the report, page, and tool it came from.
- **Analysis** ([`notebooks/03_analysis.ipynb`](notebooks/03_analysis.ipynb)): uses each year's latest printing, as Chapter 9's case study does, and computes marijuana revenue by year and type, its change from the year before, and its share of total sales and use tax. It also compares every year printed in more than one report to find restatements. Tables are saved in [`output/tables/`](output/tables/) and figures in [`output/figures/`](output/figures/).
- **Definitions.** "Marijuana revenue" is the city's trend-chart total: medical and recreational, where recreational is the 3.86% base tax, the additional 3.5% tax, and the 5% excise tax. It excludes the state share-back, which the reports print only for their own year (2018–2024). Total sales and use tax is Table 1's "Total Sales and Use Tax," which includes audit revenue. The excise tax isn't part of that total, so the share is slightly overstated (excise was \$156,990 in 2024).

## Findings (preliminary)

![Stacked bar chart of Boulder marijuana tax revenue by year, 2017–2024](output/figures/fig1_marijuana_revenue_by_year.png)

**Figure 1.** Boulder's marijuana tax revenue, almost all of it recreational, held between \$4.9 and \$5.7 million from 2017 to 2021, then fell each year to \$2.66 million in 2024.

![Line chart of marijuana revenue as a share of Boulder's total sales and use tax, 2017–2024](output/figures/fig2_marijuana_share_of_sales_use_tax.png)

**Figure 2.** Marijuana tax revenue fell from 4.2% of Boulder's total sales and use tax in 2020 to 1.5% in 2024, as marijuana revenue shrank while the total grew.

| Year | Marijuana revenue | Change | Total sales and use tax | Marijuana share |
|---|---:|---:|---:|---:|
| 2017 | \$4,876,928 | — | \$134,538,892 | 3.62% |
| 2018 | \$5,057,825 | +3.7% | \$140,609,751 | 3.60% |
| 2019 | \$4,959,118 | −2.0% | \$141,954,650 | 3.49% |
| 2020 | \$5,655,388 | +14.0% | \$135,195,413 | 4.18% |
| 2021 | \$5,638,279 | −0.3% | \$152,302,653 | 3.70% |
| 2022 | \$4,556,466 | −19.2% | \$169,112,615 | 2.69% |
| 2023 | \$3,288,918 | −27.8% | \$175,517,129 | 1.87% |
| 2024 | \$2,656,633 | −19.2% | \$173,908,431 | 1.53% |

- **Revenue peaked in 2020 and has fallen since.** Marijuana tax revenue was roughly level from 2017 to 2021, peaking at \$5.66 million in 2020. It then fell three years in a row, to \$2.66 million in 2024: 53% below the peak and 47% below 2018.
- **Its share of sales and use tax fell.** It went from 3.6% in 2018 (and 4.2% in 2020) to 1.5% in 2024, while total sales and use tax grew 24%, from \$140.6 million to \$173.9 million.
- **Recreational is almost all of it.** Medical marijuana tax fell 87%, from \$394,371 in 2018 to \$52,937 in 2024. The state share-back adds \$0.5–0.9 million a year on top of these figures.
- **Against my expectation.** The proposal expected growth through 2020 and 2021, then a decline while the total kept rising. That's mostly what happened, except that 2021 was flat (−0.3%), so the peak was 2020.
- **Restatements.** The city revised 2022 from \$4,417,048 to \$4,556,466 (+\$139,418), correcting an error the 2023 and 2024 reports footnote. Smaller revisions changed the 2017 and 2018 medical/recreational split and 2018's total sales and use tax (−\$38,959). None changes the direction of the findings. The full list is in [`output/tables/restatements.csv`](output/tables/restatements.csv).

Still to do: a second version of the share that separates out the excise tax (for 2021–2024, where the reports print it), and the final report.

## How to reproduce

1. Create the environment and start Jupyter from Anaconda Prompt, in this folder:

   ```
   conda env create -f environment.yml
   conda activate boulder-revenue
   jupyter notebook
   ```

   Start Jupyter from the activated prompt, so Tesseract can find its DLLs and language files.
2. Run `notebooks/01_collection.ipynb` (put your email address in `HEADERS` first). `boulder-ca-bundle.pem`, the certificate bundle from Chapter 9 of *Web Data Science*, is already in `data/`. Files already in `data/raw/` are not downloaded again, so with this repo's copies the notebook makes only the four folder-listing requests.
3. Run `notebooks/02_extraction.ipynb`, then `notebooks/03_analysis.ipynb`. They read only the saved PDFs and make no web requests.

## Collection rules

- Every request sends a User-Agent with a contact address.
- 30 seconds between requests, and each file is downloaded once; later runs read the saved copy.
- At most 11 requests on a fresh run (4 folder listings and 7 downloads). My run made 8, since the 2018–2020 reports were already saved. Chapter 9 reports that the portal stopped answering after 13 to 17 requests in a row on October 6, 2026.
- Certificates are checked with the bundle; verification is never turned off.
- robots.txt and terms: checked November 29, 2026. `https://documents.bouldercolorado.gov/robots.txt` doesn't exist, and neither the records portal nor bouldercolorado.gov publishes terms of use covering automated access. With no rules published, the collection follows the limits above.

## Personal information

The figures are citywide totals with no taxpayer names. Report covers can name city staff with contact details; those are left out of the dataset.

## AI assistance

Claude helped draft the proposal, this README, the starter collection notebook, and the extraction and analysis notebooks.
