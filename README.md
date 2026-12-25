# Financial Dashboard | Tableau

An exploratory financial analytics dashboard built in Tableau using a sample client-balance dataset. It examines outstanding balances across interest-rate groups and tracks the five clients with the highest summed balances.

![Financial dashboard](previews/dashboard.webp)

## Dataset

| Attribute | Value |
| --- | --- |
| Observations | 50 |
| Sample clients | 10 |
| Product categories | 5 |
| Reporting period | January 2022 – February 2026 |
| Interest rate | 5%–9% |
| Outstanding balance range | 1,000–50,000 |

The workbook packages the Excel dataset supplied for the dashboard exercise. Client and product labels are generic and the data follows a regular pattern consistent with example data. No real-world financial conclusions should be drawn from it. Currency is unspecified.

## Analysis

- **Balance distribution by interest rate.** Box plots compare the median, spread and range across five rate groups. Group medians rise from 23,500 to 27,500.
- **Top-five client balances over time.** A line chart uses a client set, date filter and the Tableau calculation `RANK(SUM([Balance Outstanding]))` to explore the annual balance sums for selected clients.
- **Balance versus interest rate.** A scatter plot with a linear trend line explores their association. Pearson correlation across the 50 source records is approximately 0.098, indicating a weak positive linear association in this example.

The yearly line chart sums reported balances. It should not be interpreted as year-end balances or total lending exposure, since outstanding balances are measured at specific dates. The correlation does not establish causation.

## Explore the project

- [Tableau packaged workbook (.twbx)](workbook/Financial_Dashboard.twbx) — download and open in a compatible Tableau Desktop or Tableau Public desktop app (created with Tableau 2025.2). The data source is embedded.
- [Dashboard and worksheet PDF](reports/Financial_Dashboard_and_Worksheets.pdf) — view without Tableau.
- [Balance distribution](previews/balance-by-interest-rate.webp) · [Top five clients](previews/top-five-clients.webp) · [Correlation](previews/correlation.webp)

## Tools and skills

Tableau • Microsoft Excel • Calculated fields • Client ranking and sets • Date filters • Exploratory data analysis • Dashboard design

The original workbook and worksheet exports come from an Internshala-labelled dashboard exercise. The packaged workbook omits embedded spreadsheet author metadata. This repository documents the exercise and makes no claim of access to production client data.
