# Swedish Clothing Imports & Retail: Supply Chain Lead–Lag Analysis

**Question:** Do clothing imports lead Swedish retail sales, and by how many months? And how concentrated is Sweden's clothing sourcing?

Part of my **Sweden Data Series**: Power BI builds on public Swedish data, with no invented numbers.

![Import flows](dashboard.png)

![Lead–lag](dashboard-lead-lag.png)

## Key findings (SCB data, Jan 2015 – Sep 2026)

- **Imports grew, sales volume didn't.** Clothing imports reached **SEK 55.3 bn in 2025**, 18% more than in 2019 (SEK 47.0 bn). Over the same period clothing stores' **sales volume fell 16.8%**. Higher prices, not more garments, explain most of the growth.
- **No reliable lead month.** Year on year, imports and clothing store sales move together in the **same month (r = 0.47 at lag 0)**. The correlation weakens to 0.26–0.35 at 1–6 months, so imports alone are not an early-warning signal.
- **The lead is seasonal.** Imports peak in **August–October**, while store sales peak in **May–June and December**. Stock lands 2–3 months before Christmas trading.
- **Sourcing is concentrated, and shifting.** The five largest countries supply **55%** of imports. **China's share fell from 26.5% (2015) to 19.2% (2025)** while **Bangladesh rose from 9.0% to 12.9%**.
- **Caveat:** SCB records the *country of consignment*. Goods shipped via EU distribution hubs (Germany, Denmark, Netherlands, Poland) appear under those countries, not where they were made.

## Data

| Source | Table | What | Used as |
|---|---|---|---|
| Statistics Sweden (SCB) | [TAB3198](https://www.statistikdatabasen.scb.se/) | Imports by trading partner and SITC commodity group, monthly, SEK thousand | `fact_imports` (SITC 84, clothing) |
| Statistics Sweden (SCB) | TAB3948 | Retail sales index by industry (SNI 2007), 2021 = 100, monthly | `fact_retail` (47.71 clothing stores, 47.71-47.72, 47.91 online, 47 all retail) |

Both tables are pulled **live from the SCB PxWebApi v2** in Power Query (`Web.Contents` with the query in the URL, CSV output), so a refresh always brings the latest month. No API key is needed.

## Data model

Star schema with two fact tables at monthly grain sharing a date dimension:

- `fact_imports`: one row per country per month (import value in SEK)
- `fact_retail`: one row per retail industry per month (sales index at current and constant prices)
- `dim_date`: daily calendar 2015–2026, **marked as the date table**; facts join on the first day of each month
- `dim_country`: trading partners with a `SourcingRegion` grouping (Asia, EU, Europe non-EU, Rest of world)
- `dim_branch`: retail industries (SNI codes and readable names)
- `Lag Parameter`: what-if parameter (0–6 months) used by the lead–lag measures

All relationships are one-to-many and filter in a single direction. A shared staging query (`scb_imports_raw`, not loaded) feeds both `fact_imports` and `dim_country`, so the API is called once.

### Metadata
Every table, column and measure has a **description** (shown as a tooltip in the field list). Measures are grouped in **display folders** (Imports, Sourcing, Retail, Lead–lag) and have **format strings**. Key columns are **hidden**, numeric attributes are set to **Don't summarize**, `MonthName` is **sorted by** `MonthNo`, and `CountryName` has the **Country** data category.

## DAX highlights

```DAX
Imports YoY % =
VAR Cur = [Import Value]
VAR PY  = CALCULATE ( [Import Value], SAMEPERIODLASTYEAR ( dim_date[Date] ) )
RETURN IF ( NOT ISBLANK ( Cur ) && NOT ISBLANK ( PY ), DIVIDE ( Cur - PY, PY ) )

Imports YoY % (lagged) =
VAR n = [Lag Value]
RETURN CALCULATE ( [Imports YoY %], DATEADD ( dim_date[Date], -n, MONTH ) )

Lag Correlation =            -- Pearson r across months, computed in DAX
VAR t =
    FILTER (
        ADDCOLUMNS ( VALUES ( dim_date[YearMonth] ),
            "@x", [Imports YoY % (lagged)],
            "@y", [Clothing Sales YoY %] ),
        NOT ISBLANK ( [@x] ) && NOT ISBLANK ( [@y] ) )
VAR mx = AVERAGEX ( t, [@x] )
VAR my = AVERAGEX ( t, [@y] )
RETURN
    DIVIDE ( SUMX ( t, ( [@x] - mx ) * ( [@y] - my ) ),
             SQRT ( SUMX ( t, ( [@x] - mx ) ^ 2 ) ) * SQRT ( SUMX ( t, ( [@y] - my ) ^ 2 ) ) )

Best Lag (months) =
VAR t = ADDCOLUMNS ( ALL ( 'Lag Parameter'[Lag (months)] ), "@r", [Lag Correlation] )
RETURN MAXX ( TOPN ( 1, t, [@r], DESC ), 'Lag Parameter'[Lag (months)] )

Top 5 Origin Share =
VAR Top5 = TOPN ( 5, ALL ( dim_country[CountryCode] ), [Import Value] )
RETURN DIVIDE ( SUMX ( Top5, [Import Value] ), CALCULATE ( [Import Value], ALL ( dim_country ) ) )
```

**Why year-on-year growth?** Imports and sales are both strongly seasonal, but their peaks fall in different months. Correlating raw monthly levels mostly measures that seasonal mismatch. Comparing YoY growth removes seasonality and tests whether *changes* in imports show up in sales later.

## Report pages

1. **Import flows:** KPIs (import value, YoY, China share, top-5 share, clothing volume vs 2019), top 10 supplier countries, monthly imports, share by country over time, clothing sales value vs volume. The Year slicer filters the KPIs and the country ranking. The trend charts always show the full period.
2. **Lead–lag:** a Lag slicer (0–6 months), correlation at the selected lag and the strongest lag, correlation by lag, YoY imports (shifted) vs YoY sales, the seasonal pattern by month, and a plain-language "So what?".

## Repository structure

```
Swedish_Retail_Supply_Chain.pbix      the report: open in Power BI Desktop
dashboard.png, dashboard-lead-lag.png screenshots of the two pages
semantic-model/                       the model as readable TMDL code (exported from the Power BI project)
  expressions.tmdl                    shared Power Query staging query (SCB API)
  relationships.tmdl                  the four one-to-many relationships
  model.tmdl, database.tmdl
  tables/*.tmdl                       every table, column and measure, with descriptions
```

The TMDL files let you review every measure, description and Power Query step on GitHub without opening Power BI.

## How to run
1. Open `Swedish_Retail_Supply_Chain.pbix` in Power BI Desktop.
2. Click **Refresh**. Choose *Anonymous* if Power BI asks how to connect to `api.scb.se`. No API key is needed.

## Tools
Power BI · Power Query (M) · DAX · TMDL · SCB PxWebApi v2

---
**Author:** Chidinma Laura Ikwechegh, BI & Data Analyst, Stockholm
[Portfolio](https://laurascodes.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/chidinma-laura-ikwechegh-4619a311b/)
