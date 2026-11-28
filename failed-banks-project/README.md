# Failed Banks Project

A Power BI Desktop report on US bank failures since 2000, built on a star-schema semantic model with explicit DAX measures.

- **File:** [Failed_Banks_Project.pbix](Failed_Banks_Project.pbix) (open with Power BI Desktop)
- **Data:** the public FDIC Failed Bank List, read from the FDIC website's download link, so a refresh picks up new failures
- **Built with:** Power BI Desktop (Power Query, DAX), no paid licence needed

## Semantic model

![Model view: star schema](images/model-view.png)

A star schema: one fact table and three dimensions, all one-to-many relationships with single filter direction.

| Table | Type | Grain / key | Built with |
|---|---|---|---|
| `failed-banks` | Fact | One row per failed bank | Power Query: removed unused columns, `City State` built with Column From Examples |
| `Calendar` | Dimension (date) | One row per date | DAX calculated table; Year, Quarter, Month, Year Month, Month Short (sorted by Month Number); **marked as date table** |
| `Dim Location` | Dimension | `City State` (city names repeat across states) | Power Query: referenced the fact query, kept the location columns, removed duplicates |
| `Dim Acquirer` | Dimension | `Acquiring Institution` | Power Query: same pattern |
| `_Measures` | Measure table | — | Holds every explicit measure |

Model hygiene:

- relationships `Calendar[Date]`, `Dim Location[City State]` and `Dim Acquirer[Acquiring Institution]` → `failed-banks`, single direction;
- key and descriptive columns hidden on the fact side, so visuals filter from the dimensions;
- Auto date/time turned off; all visuals use explicit measures, not implicit counts.

## DAX measures

| Measure | Purpose | DAX |
|---|---|---|
| Failed Banks Count | Base measure | `COUNTROWS('failed-banks')` |
| % of All Failures | Share of every failure (removes all filters) | `DIVIDE([Failed Banks Count], CALCULATE([Failed Banks Count], ALL('failed-banks')))` |
| % of Year Failures | Share within the selected year (removes only the state filter) | `DIVIDE([Failed Banks Count], CALCULATE([Failed Banks Count], ALL('Dim Location'[State])))` |
| Failures YTD | Year to date | `TOTALYTD([Failed Banks Count], 'Calendar'[Date])` |
| Failures Prior Year | Same period last year | `CALCULATE([Failed Banks Count], SAMEPERIODLASTYEAR('Calendar'[Date]))` |
| YoY Change | Difference to prior year | `[Failed Banks Count] - [Failures Prior Year]` |
| YoY % | Growth rate | `DIVIDE([YoY Change], [Failures Prior Year])` |
| Running Total | Cumulative failures since the first date | `CALCULATE([Failed Banks Count], FILTER(ALL('Calendar'[Date]), 'Calendar'[Date] <= MAX('Calendar'[Date])))` |
| Crisis Failures 2008-2012 | Fixed crisis window (replaces the year filter) | `CALCULATE([Failed Banks Count], 'Calendar'[Year] >= 2008, 'Calendar'[Year] <= 2012)` |
| Distinct Acquirers | How many institutions took over failed banks | `DISTINCTCOUNT('failed-banks'[Acquiring Institution])` |
| State Rank | Rank of each state by failures; blank on the total row and for states with no failures | `IF(HASONEVALUE('Dim Location'[State]) && NOT ISBLANK([Failed Banks Count]), RANKX(ALL('Dim Location'[State]), [Failed Banks Count]))` |

Note: in the model, the `State` and `Acquiring Institution` columns keep a trailing non-breaking space from the FDIC CSV header; it is left out above for readability.

Checked by hand with 2009 selected: 140 failures, prior year 25, YoY change 115 (460%), YTD reaching 140 in December.

## Report pages

### Overview

- **Bar chart:** failed banks by state
- **Column chart:** failed banks by month
- **Matrix:** banks by state, drillable to city

### Trends

![Trends page with 2015 selected](images/trends-page.png)

- **Year slicer** (years with failures only)
- **Card:** Failures YTD
- **Line chart:** failures vs prior year by year (interaction with the slicer turned off, so every year stays visible)
- **Line chart:** running total by date (reaches all 578 failures; the steep part is the 2009–2011 crisis)
- **Bar chart:** top 6 acquirers of failed banks, all years (from `Dim Acquirer`; Top N filter by `Failed Banks Count`, placeholder "No Acquirer" excluded, slicer interaction off)
- **Tables:** by year (prior year, YoY, crisis window, distinct acquirers), by state (% of all, % of year, rank), by month (YTD, running total)

### Tooltip page

- **Azure map:** failed banks by city and state, shown on hover

## What I learned

- `CALCULATE` changes the filter context: a filter argument on a column **replaces** an outside filter on that column (Crisis Failures shows 465 even with 2009 selected); `KEEPFILTERS` intersects instead.
- Choosing the denominator of a "% of total" is a business question: `ALL('failed-banks')` vs `ALL('Dim Location'[State])`.
- Time intelligence needs a continuous, marked date table; blank is not zero (the first year's YoY change equals its full count).
- `RANKX` needs `ALL()` over the column it ranks, otherwise every row ranks 1.
- Data quality: the biggest "acquirer" was the placeholder **No Acquirer** (failures where no bank took over). It is excluded on the chart; in production I'd clean it in Power Query, because `Distinct Acquirers` counts it as one more acquirer.
- Top N keeps ties: in a quiet year every acquirer tied on one failure, so "top 6" returned 17 bars. Showing the chart across all years fixed that.
