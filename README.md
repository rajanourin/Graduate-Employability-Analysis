# Graduate Employability Analysis Dashboard

An interactive Power BI dashboard that shows how **field of study** and **degree level** affect graduate **employment rates** and **starting salaries**, using the Global Graduate Employability Index (graduation years 2015 to 2025).

Built as a seven-day Power BI mini project, from business requirements and data cleaning to a tested data model, a four-page dashboard and a final analysis report.

## Business problem

Students choosing a course and universities designing programs lack a clear, data-driven view of which fields of study and degree levels lead to the best employment and salary outcomes for graduates. Without this view, decisions are based on assumption rather than evidence.

**Audience:** prospective students choosing a field or degree, and university administrators deciding which programs to promote or improve.

## Dashboard preview

| Overview | Field and Degree |
|---|---|
| ![Overview page](Visuals/screenshots/01_overview.png) | ![Field and Degree page](Visuals/screenshots/02_field_and_degree.png) |

| Country and University | Trends and Growth |
|---|---|
| ![Country and University page](Visuals/screenshots/03_country_and_university.png) | ![Trends and Growth page](Visuals/screenshots/04_trends_and_growth.png) |

The dashboard has four pages. Each page has its own KPI cards, and no chart or set of cards is repeated across pages. Every page has slicers for graduation year, degree level, field of study and region (synced between pages) and a page navigator. The Country and University page adds country and university slicers.

## Key findings

All figures are the values shown on the dashboard.

| KPI | Value | Shown on |
|---|---|---|
| Employment rate, 6 months | 85.7% | Overview |
| Employment rate, 12 months | 90.4% | Overview |
| Average starting salary | $64,687 | Overview |
| Employment growth (6 to 12 months) | 4.7 pp | Overview |
| Average employer reputation | 69.7 | Country and University |

The other pages have their own cards: graduates earning over $100K (473) and average salary for PhD graduates ($81,396) on Field and Degree; universities (46) and countries (21) on Country and University; and salary change over the period (26.9%) and latest-year 12-month employment (89.9%) on Trends and Growth.

- **Field of study creates two employment tiers.** Data Science & AI (95.7%), Healthcare & Medicine (95.6%) and Computer Science (95.6%) have much higher 12-month employment rates than the other four fields (86.1% to 86.7%).
- **Pay and employment do not always move together.** Business & Finance pays $65,221 on average but has the lowest 12-month employment rate (86.1%).
- **Degree level raises pay in every field.** Salary ranges from $37,751 (Social Sciences, Bachelor) to $101,159 (Data Science & AI, PhD). Field matters as much as degree: a Computer Science Bachelor ($54,240) earns more than a Social Sciences Master ($48,382).
- **Location moves salary far more than employment.** Average salary is $86,510 in North America and $27,589 in Latin America, while employment rates are similar from country to country. EPFL ($110,709) and ETH Zurich ($108,315) lead the top 10 universities.
- **Employment grows in the first year.** It rises from 85.7% at 6 months to 90.4% at 12 months, and the 12-month line sits above the 6-month line in every graduation year.
- **High salaries are concentrated.** 473 graduates earn over $100,000, mostly in Data Science & AI, Healthcare & Medicine and Computer Science. PhD graduates average $81,396.
- **Salaries rose over the decade while employment stayed flat.** Starting salary climbed from about $57,000 (2015) to about $72,000 (2025), a rise of 26.9%. Employment rates barely changed.

The full analysis, with basic recommendations, is in [`Reports/Analysis_Report.pdf`](Reports/Analysis_Report.pdf).

## Dataset

| Item | Detail |
|---|---|
| Source file | `global_graduate_employability_index.csv` |
| Records | 3,500 raw, 3,499 after cleaning |
| Columns | 18 raw, 17 after cleaning |
| Coverage | 21 countries, 5 regions, 46 universities, graduation years 2015 to 2025 |
| Categories | 3 degree levels, 7 fields of study, 7 top industries, 29 job roles |
| Currency | US dollars (USD) |

### Cleaning summary

Cleaning was done in Power Query.

- No missing values, duplicate records or category spelling problems were found.
- One record with a negative starting salary (-1,200) was removed.
- The `Year` column was identical to `Graduation_Year` and was dropped.
- Five column names containing brackets or symbols were renamed (for example `Employment_Rate_6_Months`).
- Seven high salaries (Switzerland, PhD) and four low employment rates were kept, because they are plausible values.

## Data model

A star schema with one fact table and four dimension tables.

| Table | Role | Rows |
|---|---|---|
| `Graduates` | Fact table | 3,499 |
| `Dim_Year` | Dimension | 11 |
| `Dim_Field` | Dimension | 7 |
| `Dim_Degree` | Dimension | 3 |
| `Dim_University` | Dimension (also holds Country and Region) | 46 |

Each dimension table is linked to `Graduates` by a one-to-many relationship with single-direction filtering. The key columns in `Graduates` are hidden, so slicers and axes use the dimension tables.

![Model view](PowerBI/screenshots/Model_View.png)

## KPIs

| KPI | DAX formula |
|---|---|
| Avg Employment Rate 6M | `AVERAGE(Graduates[Employment_Rate_6_Months])` |
| Avg Employment Rate 12M | `AVERAGE(Graduates[Employment_Rate_12_Months])` |
| Avg Starting Salary | `AVERAGE(Graduates[Average_Starting_Salary_USD])` |
| Employment Growth | `[Avg Employment Rate 12M] - [Avg Employment Rate 6M]` |
| Avg Employer Reputation | `AVERAGE(Graduates[Employer_Reputation_Score])` |

The model also has advanced measures that use `CALCULATE`, `FILTER` and `ALL`, plus year-over-year growth and a 3-year rolling average of salary. All averages are unweighted. See [`FRD/KPI_Definitions.pdf`](FRD/KPI_Definitions.pdf) and Appendix A of the analysis report for the full list.

## Repository structure

```
graduate-employability-dashboard/
├── README.md
├── BRD/
│   └── BRD_Submitted.pdf
├── FRD/
│   ├── FRD_Submitted.pdf
│   └── KPI_Definitions.pdf
├── Data/
│   ├── raw/
│   │   └── global_graduate_employability_index.csv
│   ├── assessment/
│   │   ├── Dataset_Assessment.pdf
│   │   └── Data_Quality_Checks.pdf
│   └── cleaned/
│       └── cleaned_dataset.csv
├── PowerBI/
│   ├── pbix/
│   │   └── dashboard.pbix
│   ├── exports/
│   │   └── dashboard_export.pdf
│   ├── testing/
│   │   └── Dashboard_Testing_Checklist.pdf
│   ├── theme/
│   │   └── Graduate_Employability_Theme.json
│   └── screenshots/
│       └── Model_View.png
├── Visuals/
│   ├── Dashboard_Mockup.pptx
│   └── screenshots/
│       ├── 01_overview.png
│       ├── 02_field_and_degree.png
│       ├── 03_country_and_university.png
│       └── 04_trends_and_growth.png
└── Reports/
    └── Analysis_Report.pdf
```

## Documents

| Document | What it contains |
|---|---|
| [`BRD/BRD_Submitted.pdf`](BRD/BRD_Submitted.pdf) | Business requirements: objective, problem, scope, KPIs, timeline, assumptions, dataset overview |
| [`Data/assessment/Dataset_Assessment.pdf`](Data/assessment/Dataset_Assessment.pdf) | Column-wise assessment of the raw data: types, missing values, unique values, category consistency, outliers |
| [`Data/assessment/Data_Quality_Checks.pdf`](Data/assessment/Data_Quality_Checks.pdf) | Duplicate, format and business rule checks, Power Query cleaning log, before and after |
| [`FRD/FRD_Submitted.pdf`](FRD/FRD_Submitted.pdf) | Functional requirements: pages, data, filters, visuals, measures, export needs |
| [`FRD/KPI_Definitions.pdf`](FRD/KPI_Definitions.pdf) | Definition, formula, format and use of each KPI |
| [`Visuals/Dashboard_Mockup.pptx`](Visuals/Dashboard_Mockup.pptx) | Wireframe of the four dashboard pages, matching the final layout |
| [`PowerBI/testing/Dashboard_Testing_Checklist.pdf`](PowerBI/testing/Dashboard_Testing_Checklist.pdf) | 31 functional tests, issues found and corrected, known limitation |
| [`PowerBI/exports/dashboard_export.pdf`](PowerBI/exports/dashboard_export.pdf) | Final dashboard exported to PDF |
| [`Reports/Analysis_Report.pdf`](Reports/Analysis_Report.pdf) | Final report: insights, recommendations, dashboard overview, limitations, model documentation |

## How to open the dashboard

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `PowerBI/pbix/dashboard.pbix`.
3. If Power BI cannot find the data file, go to **Home → Transform data → Data source settings**, choose **Change Source**, and point it to `Data/raw/global_graduate_employability_index.csv` on your computer. The cleaning steps are applied in Power Query when the data loads.
4. To use the same colours on a new report, import `PowerBI/theme/Graduate_Employability_Theme.json` from **View → Themes → Browse for themes**.

If you only want to see the result, open `PowerBI/exports/dashboard_export.pdf`.

## Testing

31 functional tests cover slicers, KPI calculations, layout and readability, and model relationships. All 31 passed. Problems found along the way (a negative salary, a wrong growth formula, a chart with years out of order, shortened labels, repeated cards and charts, and others) were corrected and are listed in the testing checklist.

## Limitations

- Averages are unweighted, because the dataset has no graduate count per record.
- The dashboard shows averages, not medians or ranges, so individual outcomes can differ widely.
- The patterns show associations, not causes.
- Salaries are in nominal US dollars, with no adjustment for inflation or cost of living.
- The data has graduation years only, so month-over-month growth was not possible.
- Skills, skill demand, remote work, industry and job role are in the model but not analysed on the current pages.
- The spacing and sizes of some slicers, KPI cards and charts are uneven on some pages. This does not affect any number or filter.

## Tools

Power BI Desktop (Power Query, DAX), Microsoft Excel, Microsoft PowerPoint, GitHub.

## Author

Raja
