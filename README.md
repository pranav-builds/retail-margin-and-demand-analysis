# Retail Sales & Profitability Analytics: Stationery Store

**Turning a handwritten sales book into pricing, stocking and timing decisions for a real small business.**

![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat&logo=googlesheets&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-0A5CFF?style=flat)
![Primary Data](https://img.shields.io/badge/Primary%20Data-Real%20Business-FFB400?style=flat)
![IIT Madras](https://img.shields.io/badge/IIT%20Madras-BS%20Degree-8A1538?style=flat)

> IIT Madras BS Degree · Business Data Management Capstone · Pranav

---

## At a glance

| | |
|---|---|
| **Business** | JD Enterprises, a family-owned stationery shop serving school students in Gumla, Jharkhand |
| **Problem** | Every sale was handwritten, so profit per product, best sellers and busy months had never been measured |
| **Data** | 3,989 sales lines · 8,050 units · ₹295,322 revenue · 109 products · 201 trading days (Jan–Jul 2026), collected directly from the shop |
| **Tools** | Google Sheets: SUMIFS, COUNTIFS, XLOOKUP, QUERY, FILTER, RANK, pivot tables, conditional formatting, dashboard |
| **Outcome** | 7 recommendations; the owner agreed to 5 fully and 2 partly and has already started acting on them |

## Key results

| Finding | Number | Business action |
|---|---|---|
| Best sellers have the thinnest margins | Products under 15% margin = **39.4% of sales** but only **26.5% of profit** | Reprice 6 low-margin items |
| Small price fixes, real money | Repricing 6 items adds **₹3,004** of profit in 7 months (HP-45 alone ₹1,445) | Staged repricing, starting with 2 items |
| A few products carry the business | **38 of 109** products = 80% of sales; **top 10 = 36.1%** of profit | Keep the 44 high-profit products always in stock |
| Slow movers tie up money | 6 slow movers = **0.7%** of sales | Order only on request |
| Demand follows the school calendar | **March + April = 41%** of sales; April→May **−54%** | Buy before the peak, buy less for the vacation |

**Expected impact:** about **₹2,734** more gross profit every 7 months, lifting the shop margin from **17.2% to ~18%**.

---

## What I did

1. **Collected primary data:** transcribed 3,989 handwritten sales entries and the owner's price list into Google Sheets; met the owner in person and by phone.
2. **Cleaned and validated:** standardised names, built a name + MRP product key, matched every sale to its cost, and checked that quantity × price equals the recorded total on every line (₹0 difference). 153 repeated-looking entries were verified and kept.
3. **Analysed:** descriptive statistics, gross margin analysis, a 15% target-price model capped at MRP, ABC (Pareto) analysis on both revenue and profit, a slow-mover rule, and a seasonality index per trading day.
4. **Built a dashboard:** 18 charts and tables, with KPI tiles, all driven by live formulas.
5. **Recommended and validated with the owner:** 7 SMART actions with measures and deadlines.

## Skills demonstrated

`Data collection` · `Data cleaning & validation` · `Descriptive statistics` · `Margin & pricing analysis` · `Pareto / ABC analysis` · `Seasonality analysis` · `KPI dashboards` · `Pivot tables` · `Advanced spreadsheet formulas` · `Business recommendations` · `Stakeholder communication`

---

## Analysis in charts

### 1. Pricing: best sellers earn the least

Low-margin bands bring more sales than profit; repricing six items adds ₹3,004.

![Margin bands](images/margin_bands.png)
![Repricing impact](images/repricing_impact.png)

### 2. Product priority: profit, not just sales

38 products bring 80% of sales, but at the lowest margin. Ranking by profit moves 18 products and adds six high-margin items to the must-stock list.

![Revenue Pareto](images/revenue_pareto.png)
![ABC sales class vs profit class](images/abc_heatmap.png)

### 3. Timing: the school calendar drives demand

March is 30% and April 55% above an average trading day (exams and the new session); every product group fell in May.

![Seasonality index](images/seasonality_index.png)
![Change by product group](images/change_by_group.png)

---

## Recommendations

| Priority | Action | Target |
|---|---|---|
| Urgent | Reprice HP-45 (₹260 → ₹280–283) and Jetter (₹22 → ₹24); keep the ₹7 XO Pen | ≥ ₹1,645 extra profit in 7 months |
| Urgent | 15% minimum margin for new and higher-priced items | No new item listed below 15% margin |
| Urgent | Slow movers only on request after clearing stock | Zero automatic reorders; stock cleared by 30 Jun 2027 |
| 2027 | Buy before the peak: exam items by 1 Feb, session items by 1 Mar | March–April sales ≥ ₹121,130 |
| 2027 | Keep the 44 high-profit products always in stock | No profit-A product out of stock in any week |
| 2027 | 30-minute monthly review in the workbook | 12 monthly summaries in 2027 |
| 2027 | Buy less for May–June; promote art and craft | Art and craft ≥ ₹13,245 in May–June |

---

## Repository contents

```
reports/        Proposal, Midterm and Final reports (PDF)
presentation/   Viva presentation (PPTX)
images/         Key charts from the analysis dashboard
```

**Dataset:** the raw sales data and the full analysis workbook stay in a private Google Sheet, because they are the business's confidential sales records. The reports document every cleaning and analysis step, and view access to the workbook can be given on request.

## Limitations

- Profit is estimated from current price-list costs (gross, not net).
- Seven months of data: the seasonal pattern covers one year, so no forecasting.
- The shop keeps no stock records, so stock levels are owner-reported.

---

*Project shared with the permission of the business owner; the underlying sales data remains private.*
