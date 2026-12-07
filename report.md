# Boulder's Marijuana Tax Revenue, 2017–2024

Houston Brummett · INFO 4617 Web Data Science, CU Boulder · Final project, Fall 2026

## 1. Question and audience

Recreational marijuana sales began in Colorado in 2014, and the City of Boulder taxes them three ways: the city's base 3.86% sales and use tax, an additional 3.5% sales tax on recreational marijuana, and a 5% excise tax on transfers from cultivation facilities. The state also returns part of its own marijuana tax to the city as a share-back payment. A decade on, how much does all of this bring Boulder, and how much does the city's budget depend on it?

This project asks:

> **How did the City of Boulder's marijuana tax revenue change from 2018 to 2024, and did its share of the city's total sales and use tax rise or fall over those years?**

The audience is the people who set and report on these taxes. Boulder City Council and the Finance Department decide the marijuana tax rates, and before changing one they need to know how much revenue is at stake and whether it is growing or shrinking. A local newspaper such as the *Boulder Daily Camera* could use the same numbers to report what legal marijuana actually brings the city. Both face the same obstacle: the city publishes its revenue as one report per year, each a PDF of 14–16 pages, and the marijuana numbers sit in charts on one page of each. Nobody has to compile a series to read one year, but to see a trend you do. This project compiles it.

My expectation going in (from the proposal) was that marijuana revenue grew through 2020 and 2021 and then fell, while total sales and use tax kept rising, so marijuana's share of the total shrank after 2021.

## 2. Data

The data comes from the Finance Department's year-end revenue reports, published in the [Revenue Reports folder](https://documents.bouldercolorado.gov/WebLink/Browse.aspx?id=194345&dbid=0&repo=LF8PROD2) of the city's public records portal, which runs Laserfiche WebLink. I used seven reports: the annual reports for 2018, 2019 and 2020, and the December reports for 2021 through 2024, which cover the full year.

Each report covers its own year and the year before, and its marijuana charts go back further, so the seven reports together give an eight-year series, 2017 to 2024. Most years are printed in two to four reports, which turns out to matter (Section 5.4).

From each report I took four things:

| What | Where in the report | Years it gives |
|---|---|---|
| Medical, recreational and total marijuana tax | "Historical Trends" chart (page 8 or 9) | The report year and the three before it |
| Medical base, recreational base, recreational additional + excise, state share-back | "Distribution" pie chart (same page) | The report year |
| Total sales and use tax, including audit revenue | Table 1 (page 1 or 2) | The report year and the year before |
| Recreational marijuana excise tax | Other Tax Revenues table | The report year and the year before |

The city's "recreational" figure includes all three recreational taxes: the 3.86% base tax, the additional 3.5% and the 5% excise. It leaves out the state share-back. In this report, **"marijuana revenue" means the city's own total from the trend chart**, medical plus recreational, without the share-back. I report the share-back separately because the reports print it only for their own year, so it exists for 2018–2024 but not 2017.

The result is one table, `data/processed/revenue_long.csv`, with 135 rows. Each row is one number as printed in one report, recording the report, page, extraction tool, source (chart, pie or table), year, measure and dollar amount. The data dictionary and a sample are in [`data/README.md`](data/README.md).

## 3. Methods

### 3.1 Collection

The folder page in the portal is built by JavaScript, so its HTML doesn't contain the list of reports (Chapter 8). The page gets that list from a JSON service, `FolderListingService.aspx/GetFolderListing2`, and [`notebooks/01_collection.ipynb`](notebooks/01_collection.ipynb) requests the same JSON for the four year folders (2021–2024) to find each December report's document ID. It then downloads each PDF once from `ElectronicFile.aspx?docid=<id>`. The 2018–2020 reports came from my Chapter 9 exercise and sit at the top of the folder with known IDs.

The collection was built to be polite:

- Every request sends a User-Agent that names the project and gives my university email address.
- There are 30 seconds between requests. In Chapter 9, on October 6, 2026, the server stopped answering after 13 to 17 requests in a row, so I kept well under that.
- Each file is saved and never downloaded again. My run made eight requests (four folder listings and four downloads); a fresh run would make at most eleven.
- Certificates are checked with the bundle from Chapter 9; verification is never turned off.
- A download log (`data/raw/download-log.csv`) records each file's ID, date, status and size.

### 3.2 Extraction

[`notebooks/02_extraction.ipynb`](notebooks/02_extraction.ipynb) reads the numbers from the PDFs. The marijuana page moves between reports (page 8 in 2019, page 9 in the others), so the notebook finds it by searching each page's text for the trend chart's title.

The main problem is that the numbers are chart labels, not a table. In the 2020–2024 reports the labels are drawn as text, so **pdfplumber** reads every word along with its position on the page. In the 2018 and 2019 reports the charts are images, so the notebook renders the page and reads it with **Tesseract OCR** (Chapter 9). One OCR pass missed some labels, so it reads each page at two resolutions (300 and 400 dpi) with three page-segmentation modes and combines the results, keeping one copy of any word found twice in the same place. Either way, the result is the same thing: a list of words with their x and y positions.

Positions turn labels into data. Each dollar label in the trend chart is assigned to the nearest year label below it, skipping the y-axis scale on the left. Each year then has three labels: the largest is the total, the smallest is medical and the middle one is recreational. Pie slices are identified by which label they sit closest to ("Share-Back", "Excise"), and medical is the slice that equals the trend chart's medical figure. Table 1's total and the excise row are read from the page text with regular expressions; the excise row isn't readable as text in the 2020 report, but 2020's figure is printed in the 2021 report.

### 3.3 Cleaning and validation

Nothing is guessed. Before a number is saved it has to pass a check:

- **Trend chart:** a year is kept only if its total equals medical plus recreational, within \$10 of rounding. One year failed: 2015 in the 2018 report, where OCR found only two of three labels. It was left out, which costs nothing because 2015 is outside the series.
- **Pie:** kept only if its recreational slices add up to the trend chart's recreational figure for that year. All seven passed.
- **Table 1:** the notebook confirms that the table's column headers are the report year and the year before.

All 135 numbers passed. As a further check on the OCR, the OCR-read printings of 2017–2019 were compared with the same years printed as text in the 2020–2022 reports. Where they differ, the medical, recreational and total figures within each printing still add up, which shows the difference is in the reports rather than an OCR misreading (Section 5.4).

When a year is printed more than once, the analysis uses the latest printing, as Chapter 9's case study does, because later reports carry corrections.

### 3.4 Analysis

[`notebooks/03_analysis.ipynb`](notebooks/03_analysis.ipynb) computes four things:

1. Marijuana revenue by type for 2018–2024, from the pie charts.
2. Marijuana revenue by year, 2017–2024, with the change from the year before (Figure 1).
3. Marijuana revenue as a share of total sales and use tax, computed two ways (Figure 2). The excise tax is part of the city's marijuana total but not part of total sales and use tax, so dividing one by the other mixes two kinds of tax. **"All marijuana taxes"** divides the full total by total sales and use tax, which measures marijuana revenue against the city's main tax. **"Excluding excise"** removes the excise tax first, which gives the like-for-like share: marijuana's part of the sales and use tax itself.
4. A restatement check: every year and measure printed in two or more reports, first printing against latest.

## 4. Ethics

The reports are public records the city publishes for anyone to download. On November 29, 2026, I checked `https://documents.bouldercolorado.gov/robots.txt`, and the site has none, so it sets no rules for automated access. Neither the records portal nor the city's website publishes terms of use covering automated access. With no rules published, I set my own limits based on how the server behaved in Chapter 9: an identifying User-Agent, 30 seconds between requests, each file downloaded once, and a total of eight requests.

The data holds no personal information about taxpayers: every figure is a citywide total. The 2018 report's cover names a city staff member with an email address and phone number; contact details like these are left out of the dataset. The original PDFs are in the repository as the public documents they are.

## 5. Findings

### 5.1 Revenue peaked in 2020 and then fell by half

| Year | Medical | Recreational | Total | Change |
|---|---:|---:|---:|---:|
| 2017 | \$664,193 | \$4,212,735 | \$4,876,928 | — |
| 2018 | \$394,371 | \$4,663,454 | \$5,057,825 | +3.7% |
| 2019 | \$298,892 | \$4,660,226 | \$4,959,118 | −2.0% |
| 2020 | \$302,165 | \$5,353,223 | \$5,655,388 | +14.0% |
| 2021 | \$208,408 | \$5,429,871 | \$5,638,279 | −0.3% |
| 2022 | \$183,814 | \$4,372,652 | \$4,556,466 | −19.2% |
| 2023 | \$80,876 | \$3,208,042 | \$3,288,918 | −27.8% |
| 2024 | \$52,937 | \$2,603,695 | \$2,656,633 | −19.2% |

![Stacked bar chart of Boulder marijuana tax revenue by year, 2017–2024, recreational and medical](output/figures/fig1_marijuana_revenue_by_year.png)

**Figure 1.** Boulder's marijuana tax revenue, almost all of it recreational, held between \$4.9 and \$5.7 million from 2017 to 2021, then fell each year to \$2.66 million in 2024.

Boulder's marijuana revenue was roughly level for five years, between \$4.88 million and \$5.66 million, peaking in 2020. It then fell three years in a row, by 19.2%, 27.8% and 19.2%. By 2024 it was \$2.66 million: 53.0% below the 2020 peak and 47.5% below 2018. Over the eight years the city collected \$36.7 million from marijuana taxes, not counting the share-back.

The 2020 peak stands out against the rest of the city's taxes. That year total sales and use tax fell 4.8%, while marijuana revenue rose 14.0%.

### 5.2 What the revenue is made of

Recreational marijuana is almost all of it. Medical marijuana tax fell 86.6% from 2018 to 2024, from \$394,371 to \$52,937, declining in every year except 2020 (+1.1%). Recreational fell 44.2% over the same years.

The excise tax behaved differently from the sales taxes. It was \$0.8–1.3 million a year from 2017 to 2021, between 16.7% and 23.9% of marijuana revenue, then fell to \$771,370 in 2022, \$263,911 in 2023 and \$156,990 in 2024, when it was 5.9% of the total. That difference hides something in 2021. The total was flat (−0.3%), but only because the excise tax rose 31.4%. Without excise, marijuana revenue fell 7.3% in 2021, from \$4.63 million to \$4.29 million. So the decline in the sales taxes started a year earlier than the total suggests.

The state share-back adds \$0.53–0.89 million a year on top of the city's own taxes. Counting it, marijuana brought Boulder \$6.55 million in 2020 and \$3.19 million in 2024. The share-back fell more slowly than the city's own taxes, so it grew from 12.6% of all marijuana revenue in 2018 to 16.6% in 2024.

The reports give some of the city's own explanations, which I quote as the city's reasons, not my findings. The 2019 report attributes a drop in excise tax to "the closure of several recreational grow facilities." The 2022 report calls declines in the excise and additional taxes "consistent with statewide trends." The 2023 report attributes that year's 65.8% drop in excise to a large refund of excise tax a cultivation facility had paid Boulder in error, along with "a general slowdown in demand resulting in lower prices and less production."

### 5.3 Marijuana's share of sales and use tax fell

![Line chart of marijuana revenue as a share of Boulder's total sales and use tax, 2017–2024, with and without the excise tax](output/figures/fig2_marijuana_share_of_sales_use_tax.png)

**Figure 2.** Measured either way, marijuana's share of Boulder's total sales and use tax peaked in 2020 and fell to about 1.5% by 2024, as marijuana revenue shrank while the city's total grew.

| Year | Total sales and use tax | Share, all marijuana taxes | Share, excluding excise |
|---|---:|---:|---:|
| 2017 | \$134,538,892 | 3.62% | 2.94% |
| 2018 | \$140,609,751 | 3.60% | 2.94% |
| 2019 | \$141,954,650 | 3.49% | 2.91% |
| 2020 | \$135,195,413 | 4.18% | 3.43% |
| 2021 | \$152,302,653 | 3.70% | 2.82% |
| 2022 | \$169,112,615 | 2.69% | 2.24% |
| 2023 | \$175,517,129 | 1.87% | 1.72% |
| 2024 | \$173,908,431 | 1.53% | 1.44% |

The share fell. Counting all marijuana taxes, it went from 3.60% in 2018 to 1.53% in 2024, after a high of 4.18% in 2020. The like-for-like share, without excise, went from 2.94% to 1.44%, after a high of 3.43%.

Two things moved together. Marijuana revenue fell 47.5% from 2018 to 2024, while total sales and use tax grew 23.7%, from \$140.6 million to \$173.9 million. The 2020 high of the share is partly marijuana's own peak and partly the city total's dip that year.

The two measures differ by up to 0.88 percentage points (in 2021), when the excise tax was large, and by 0.09 points in 2024, when it was small. Using the all-taxes measure alone would have overstated marijuana's share before 2022. It doesn't change the direction: both measures peak in 2020 and fall by more than half.

### 5.4 The published numbers aren't final

Thirty-four year-and-measure pairs are printed in more than one report. Nine of them differ between printings:

- **2022 was revised up by \$139,418.** The December 2022 report printed 2022's total as \$4,417,048. The 2023 and 2024 reports print \$4,556,466, with a footnote saying 2022 was revised to correct an error that understated recreational marijuana. Recreational went up \$142,000 and medical down \$2,581.
- **2017's split was moved.** The 2020 report moved \$41,008 of 2017's revenue from recreational to medical, leaving the total unchanged.
- **2018 changed slightly:** \$4 on the marijuana total, and \$38,959 less in total sales and use tax in the 2019 report than in the 2018 report.

None of these changes the findings. They do show why the latest printing is the one to use, and why anyone reading a single report should know that its most recent year can still change.

### 5.5 Against my expectation

My proposal expected growth through 2020 and 2021, then a decline while the city's total kept rising. That is mostly what happened. The difference is 2021: the total was flat, not growing, and without excise it was already falling. The peak was 2020. The proposal also said I'd be surprised if marijuana revenue fell before 2020; it didn't, apart from a 2.0% dip in 2019.

## 6. Limitations

**This shows what changed, not why.** The reports have no prices, sales volumes or store counts, so the data can't say whether revenue fell because of lower prices, fewer sales, fewer stores in Boulder, or buyers going elsewhere. The explanations in Section 5.2 are the city's, not results of this analysis.

**The figures are as reported, and reports change.** The year-end reports are published before audits are complete, and Section 5.4 shows they get revised. 2024 has been printed only once, so it is the least tested figure in the series.

**The 2023 excise figure includes a one-time refund.** By the city's account, a refund of excise tax paid in error by a cultivation facility lowered 2023, and the error means some earlier year or years were higher than the actual activity. The report doesn't say which years or how much, so I can't correct for it. The like-for-like share leaves excise out and isn't affected.

**The share-back is incomplete.** It's printed only for each report's own year, so it's missing for 2017 and appears only as a first printing. That's why it is left out of the main series.

**OCR covers two reports.** The 2018 and 2019 charts were read by OCR. Every value passed the total = medical + recreational check, and later text printings of the same years agree within the restatements described above. Still, the 2016–2019 first printings rest on OCR, and a misread label that happened to keep the sum would not be caught. The series itself uses latest printings, which for 2017–2019 come from the 2020–2022 reports, read as text.

**Scope.** This is one city over eight years, from one kind of document. It can't say whether Boulder's decline is typical. The city says some of it is "consistent with statewide trends," but comparing it to other cities would need their reports.

## 7. Conclusion

Boulder's marijuana tax revenue was steady at about \$5 million a year from 2017 to 2021, peaked at \$5.66 million in 2020, and then fell by more than half, to \$2.66 million in 2024. Over the same years the city's total sales and use tax grew by almost a quarter, so marijuana's share of it fell from 3.6% in 2018 to 1.5% in 2024. Measured like-for-like, without the excise tax, it went from 2.9% to 1.4%.

For City Council and the Finance Department, this means marijuana taxes matter much less to Boulder's budget than they did five years ago. A change to a marijuana tax rate now moves a smaller amount of money: the city's own marijuana taxes brought in \$2.66 million in 2024, against \$173.9 million in sales and use tax. For a reporter, the series turns seven one-year snapshots into a single trend: a revenue source that held steady through 2021 and has declined every year since, with the decline in the sales taxes beginning in 2021, a year before the total shows it.

The method also matters beyond this question. Reading chart labels by their positions, checking that every year's parts add up to its total, and comparing every printing of every year made it possible to build a series from PDFs with no table in them, and to catch the city's own corrections along the way.

## Files

- [`notebooks/01_collection.ipynb`](notebooks/01_collection.ipynb): finds and downloads the reports
- [`notebooks/02_extraction.ipynb`](notebooks/02_extraction.ipynb): reads the numbers and checks them
- [`notebooks/03_analysis.ipynb`](notebooks/03_analysis.ipynb): tables, figures and the restatement check
- [`data/processed/revenue_long.csv`](data/processed/revenue_long.csv): every extracted number with its source
- [`output/tables/`](output/tables/): revenue by year, revenue by type, restatements

## AI use

I used Claude Opus 5.5 to help organize and format the proposal and README, help write the code used in the starter collection notebook and the extraction and analysis notebooks, and drafted this report from the notebooks' results. I ran the collection, checked robots.txt and the city's terms myself, and reviewed and edited the notebooks and this report. Every number here comes from the notebooks' output.
