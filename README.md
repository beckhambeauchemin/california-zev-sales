# Zero-Emission Vehicle Sales in California

*UC Berkeley STAT 133 · Fall 2026 · R, dplyr, readxl, Quarto*

I used data from the California Energy Commission (CEC) to recreate statistics from its zero-emission vehicle (ZEV) sales dashboard and explore how California's ZEV market has changed. I was especially interested in sales around the end of the federal EV tax credit and whether ZEV sales were becoming less concentrated across different car companies.

This repository contains the original R analysis and the July 17, 2026 CEC dataset used for my class project, with the presentation cleaned up for my portfolio.

## The dashboard I used

I started with the [California Energy Commission's New ZEV Sales dashboard](https://www.energy.ca.gov/data-reports/energy-almanac/zero-emission-vehicle-and-infrastructure-statistics-collection/new-zev). It lets you explore sales by year, county, fuel type, and vehicle make. I used it as a reference to check whether my R calculations matched the reported numbers.

<a href="https://www.energy.ca.gov/data-reports/energy-almanac/zero-emission-vehicle-and-infrastructure-statistics-collection/new-zev"><img src="media/cec-zev-dashboard-dec-2026.png" alt="Screenshot of the California Energy Commission's New ZEV Sales dashboard, showing statewide ZEV sales, a California county map, and sales by fuel type and vehicle model" width="760"></a>

*Source: California Energy Commission, [New ZEV Sales in California](https://www.energy.ca.gov/data-reports/energy-almanac/zero-emission-vehicle-and-infrastructure-statistics-collection/new-zev). Screenshot captured December 27, 2026; dashboard data through September 30, 2026 (last updated October 16, 2026). This is the CEC's dashboard, not a visualization I created.*

**The screenshot shows a newer update than the data I analyzed.** My calculations below use the original July 17, 2026 Excel file included in this repository, so the totals will not be identical to the live dashboard. I kept that file unchanged to preserve my original work.

## What I found

- **The dashboard totals matched my calculations.** The dataset showed **2,702,646 cumulative light-duty ZEV sales** and **151,525 sales in 2026 year-to-date**. I also reproduced the totals by fuel type and Tesla model.
- **Sales fell from Q3 to Q4 of 2025.** BEV sales fell from **110,380 to 70,360**, and PHEV sales fell from **16,595 to 8,587**. This comparison shows the decline, but it does not establish that the expiration of the federal tax credit caused it.
- **Manufacturer concentration has changed over time.** I calculated the Herfindahl-Hirschman (HHI) index across car makes. The market was less concentrated in recent years than in its earliest years, but the index fluctuated rather than following a steady downward trend.

One important limitation is that the CEC estimates new sales from DMV registration data. Also, the Excel file is a **July 2026 snapshot**: 2026 sales are partial-year values, and the live CEC dashboard has been updated since then. I kept the original dataset to make the submitted analysis reproducible rather than silently changing the numbers.

## Explore the project

- **[Read the report (PDF)](project.pdf)** — my analysis and interpretation, including code and outputs.
- **[View the Quarto source](project.qmd)** — the R pipelines used to recreate the statistics and calculate the results.
- **[View the source dataset](data/New_ZEV_Sales_Last_updated_07-17-2026_ada.xlsx)** — the CEC workbook used for the project.

## Reproduce the analysis

The report uses R with `dplyr` and `readxl`, and Quarto with the Typst PDF format. The dataset is included in `data/`, so no API key or private data is needed.

In R, install the packages if necessary:

```r
install.packages(c("dplyr", "readxl"))
```

In a terminal from the repository folder:

```bash
quarto render project.qmd
```

The command regenerates `project.pdf` from the provided workbook. The figures and summary calculations in the report are based on this fixed snapshot, not on a live download.

## Data source and credit

California Energy Commission (2025). *New ZEV Sales in California*. Data snapshot last updated **July 17, 2026**, accessed through the CEC dashboard for STAT 133. [CEC New ZEV Sales dashboard and methodology](https://www.energy.ca.gov/data-reports/energy-almanac/zero-emission-vehicle-and-infrastructure-statistics-collection/new-zev).

I completed this project for **STAT 133: Concepts in Computing with Data** at UC Berkeley in Fall 2026. The calculations and findings are from my class project; the portfolio edits focus on presentation and explaining the limitations more clearly.
