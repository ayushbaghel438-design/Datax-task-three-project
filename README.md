# Datax-task-three-project
# Task 3: Dashboard Design (Global Superstore)

**Objective:** Design an interactive dashboard for business stakeholders that shows Sales, Profit and Growth, with slicers, time-series analysis, KPI cards, a consistent colour theme and a navigation menu.

**Tool:** Power BI Desktop (main dashboard). Excel and Python (pandas) were used to cross-check the numbers.

**Dataset:** Global Superstore (Kaggle). 51,290 order lines, 27 columns, orders from 2011-01-01 to 2014-12-31. No null values and no duplicate rows.

## Files in this repo
| File / Folder | What it is |
|---|---|
| `GlobalSuperstore_Dashboard.pbix` | Power BI dashboard (4 pages) |
| `Dashboard.pdf` | PDF export of the Power BI dashboard |
| `Dashboard_Summary.pptx` | PPT summary (12 slides) |
| `Interview_Answers.md` | Answers to the 7 interview questions |
| `Global_Superstore_Dashboard.xlsx` | Extra: formula-driven Excel version of the same dashboard |
| `powerbi/DAX_Measures.dax` | Date table and all DAX measures |
| `powerbi/GlobalSuperstore_Theme.json` | Custom Power BI colour theme |
| `screenshots/` | Power BI page screenshots (`excel_version/` has the Excel ones) |
| `dataset/` | Original dataset (zip) |

## Dashboard pages
1. **Overview:** 7 KPI cards, sales and profit by category, sales share by segment, monthly trend
2. **Time Analysis:** yearly sales and profit, seasonality by month, monthly YoY growth
3. **Product & Category:** profit and sales by sub-category, treemap, detail table
4. **Region:** markets, margin by market, top 10 countries, bottom 10 countries by profit, map

## KPIs
- **Total Sales**, **Total Profit**, **Profit Margin %** = Profit / Sales
- **Sales Growth %** = (this year - last year) / last year
- Supporting cards: Orders, Customers, Quantity

## Interactivity
4 slicers (Year, Market, Category, Segment) synced on all pages, cross-filtering between visuals, and a page navigator menu.

## Key results
| Metric | Value |
|---|---|
| Total Sales | $12,642,905 |
| Total Profit | $1,467,457 |
| Profit Margin | 11.6% |
| Sales growth 2012 / 2013 / 2014 | +18.5% / +27.2% / +26.3% |

## Insights
- Sales grew about 90% from 2011 to 2014, profit about 102%.
- December is the top sales month in 2011-2013 (Nov and Dec lead in 2014).
- Technology earns the most profit ($664K). Furniture has the weakest margin (6.9%).
- Tables lose about $64K (margin -8.5%).
- Orders with discount above 30% lose about $794K together.
- APAC is the largest market. EMEA margin is only 5.4%. The 10 worst countries lose about $355K together (Turkey and Nigeria are the biggest).

## How it was built
1. Loaded the tab-separated file in Power Query, set data types (dates with English (India) locale), removed the unused column `记录数`.
2. Created `DateTable` (DAX), marked it as date table, related it to `Order Date`, sorted Month by MonthNo.
3. Created measures from `powerbi/DAX_Measures.dax`.
4. Applied `powerbi/GlobalSuperstore_Theme.json`.
5. Built 4 pages, added slicers (synced), and a page navigator.

## Validation
Totals in the dashboard were checked against pandas (sales, profit, margin, yearly, category and market numbers). They match.

## Note
Currency is USD as in the source data. Growth for 2011 is blank because 2010 is not in the dataset.

Overview

<img width="1259" height="704" alt="image" src="https://github.com/user-attachments/assets/6d69d0f3-8759-4b29-83cf-2f84e8ed0cdd" />



Timeanalysis

<img width="1262" height="702" alt="image" src="https://github.com/user-attachments/assets/d7c09aa0-9286-4a04-83bb-00e844ce398a" />

Product Category

<img width="1267" height="713" alt="image" src="https://github.com/user-attachments/assets/a407a5ae-6a61-4624-9fce-6a58cab7217b" />

Region

<img width="1275" height="716" alt="image" src="https://github.com/user-attachments/assets/30f42771-4db2-42d5-91fe-c4365e1f4595" />
