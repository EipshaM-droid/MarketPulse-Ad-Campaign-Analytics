# MarketPulse – DAX Measures
DAX Measures
MarketPulse :  Ad Campaign Analytics
1. Purpose
This document contains the 24 DAX measures defined for the MarketPulse advertising analytics model, followed by a DAX query that evaluates all measures together. The measures calculate campaign activity, spend, revenue, efficiency, funnel progression, share of total, and performance status.
2. Measure Definitions
The measures below are written against the fact_ad_events table. They respond to the active filter context in the Power BI report unless a measure explicitly modifies that context.
2.1 Event volume
Impressions
Counts rows recorded as Impression.
CALCULATE(
   COUNTROWS(fact_ad_events),
   fact_ad_events[event_type] = "Impression"
)
Landing Page Views
Counts rows recorded as Landing Page View.
CALCULATE(
   COUNTROWS(fact_ad_events),
   fact_ad_events[event_type] = "Landing Page View"
)
Clicks
Counts rows recorded as Click.
CALCULATE(
   COUNTROWS(fact_ad_events),
   fact_ad_events[event_type] = "Click"
)
Add to Carts
Counts rows recorded as Add to Cart.
CALCULATE(
   COUNTROWS(fact_ad_events),
   fact_ad_events[event_type] = "Add to Cart"
)
Purchases
Counts rows recorded as Purchase.
CALCULATE(
   COUNTROWS(fact_ad_events),
   fact_ad_events[event_type] = "Purchase"
)
Unique Clicking Users
Counts distinct users who generated a Click event.
CALCULATE(
   DISTINCTCOUNT(Fact_Ad_Events[user_id]),
   Fact_Ad_Events[event_type] = "Click"
)
Total Events
Counts all rows in the fact table.
COUNTROWS(Fact_Ad_Events)
2.2 Spend, revenue and return
Total Spend
Sums advertising spend in INR.
SUM(fact_ad_events[ad_spend_inr])
Total Revenue
Sums attributed revenue in INR.
SUM(fact_ad_events[revenue_inr])
Net Return
Calculates revenue less advertising spend.
[Total Revenue] - [Total Spend]
ROAS
Calculates return on ad spend: revenue divided by spend.
DIVIDE([Total Revenue], [Total Spend])
AOV
Calculates average order value using revenue divided by purchases.
DIVIDE([Total Revenue], [Purchases])
2.3 Efficiency and conversion
CTR
Click-through rate: clicks divided by impressions.
DIVIDE([Clicks], [Impressions])
CPM
Cost per thousand impressions.
DIVIDE([Total Spend], [Impressions]) * 1000
CPC
Cost per click.
DIVIDE([Total Spend], [Clicks])
Conversion Rate
Purchase conversion rate: purchases divided by clicks.
DIVIDE([Purchases], [Clicks])
CPA
Cost per acquisition: spend divided by purchases.
DIVIDE([Total Spend], [Purchases])
2.4 Funnel rates
Click to LPV Rate
Landing page views divided by clicks.
DIVIDE([Landing Page Views], [Clicks])
LPV to Cart Rate
Add-to-cart events divided by landing page views.
DIVIDE([Add to Carts], [Landing Page Views])
Cart to Purchase Rate
Purchases divided by add-to-cart events.
DIVIDE([Purchases], [Add to Carts])
2.5 Share and benchmark
Spend Share %
Current-context spend as a share of spend across the ALLSELECTED context.
DIVIDE(
   [Total Spend],
   CALCULATE([Total Spend], ALLSELECTED())
)
Revenue Share %
Current-context revenue as a share of revenue across the ALLSELECTED context.
DIVIDE(
   [Total Revenue],
   CALCULATE([Total Revenue], ALLSELECTED())
)
Benchmark ROAS
ROAS benchmark evaluated over the ALLSELECTED context.
CALCULATE([ROAS], ALLSELECTED())
2.6 Performance classification
Performance Status
Labels the context as No purchases, Below average, or Above average relative to the selected-context ROAS benchmark.
IF(
   [Purchases] = 0,
   "No purchases",
   IF(
       [ROAS] < [Benchmark ROAS],
       "Below average",
       "Above average"
   )
)
3. Complete DAX Query
The following query defines all 24 measures and returns a single summary row containing their evaluated values. Run it in DAX Studio or another tool that supports DAX queries against the model. The result reflects the model's current evaluation context.
DEFINE
   MEASURE 'fact_ad_events'[Impressions] =
       CALCULATE(COUNTROWS(fact_ad_events), fact_ad_events[event_type] = "Impression")
   MEASURE 'fact_ad_events'[Landing Page Views] =
       CALCULATE(COUNTROWS(fact_ad_events), fact_ad_events[event_type] = "Landing Page View")
   MEASURE 'fact_ad_events'[Clicks] =
       CALCULATE(COUNTROWS(fact_ad_events), fact_ad_events[event_type] = "Click")
   MEASURE 'fact_ad_events'[Add to Carts] =
       CALCULATE(COUNTROWS(fact_ad_events), fact_ad_events[event_type] = "Add to Cart")
   MEASURE 'fact_ad_events'[Purchases] =
       CALCULATE(COUNTROWS(fact_ad_events), fact_ad_events[event_type] = "Purchase")
   MEASURE 'fact_ad_events'[Total Spend] =
       SUM(fact_ad_events[ad_spend_inr])
   MEASURE 'fact_ad_events'[Total Revenue] =
       SUM(fact_ad_events[revenue_inr])
   MEASURE 'fact_ad_events'[CTR] =
       DIVIDE([Clicks], [Impressions])
   MEASURE 'fact_ad_events'[CPM] =
       DIVIDE([Total Spend], [Impressions]) * 1000
   MEASURE 'fact_ad_events'[CPC] =
       DIVIDE([Total Spend], [Clicks])
   MEASURE 'fact_ad_events'[Conversion Rate] =
       DIVIDE([Purchases], [Clicks])
   MEASURE 'fact_ad_events'[CPA] =
       DIVIDE([Total Spend], [Purchases])
   MEASURE 'fact_ad_events'[ROAS] =
       DIVIDE([Total Revenue], [Total Spend])
   MEASURE 'fact_ad_events'[AOV] =
       DIVIDE([Total Revenue], [Purchases])
   MEASURE 'fact_ad_events'[Click to LPV Rate] =
       DIVIDE([Landing Page Views], [Clicks])
   MEASURE 'fact_ad_events'[LPV to Cart Rate] =
       DIVIDE([Add to Carts], [Landing Page Views])
   MEASURE 'fact_ad_events'[Cart to Purchase Rate] =
       DIVIDE([Purchases], [Add to Carts])
   MEASURE 'fact_ad_events'[Net Return] =
       [Total Revenue] - [Total Spend]
   MEASURE 'fact_ad_events'[Spend Share %] =
       DIVIDE([Total Spend], CALCULATE([Total Spend], ALLSELECTED()))
   MEASURE 'fact_ad_events'[Revenue Share %] =
       DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLSELECTED()))
   MEASURE 'fact_ad_events'[Benchmark ROAS] =
       CALCULATE([ROAS], ALLSELECTED())
   MEASURE 'fact_ad_events'[Performance Status] =
       IF(
           [Purchases] = 0,
           "No purchases",
           IF([ROAS] < [Benchmark ROAS], "Below average", "Above average")
       )
   MEASURE 'fact_ad_events'[Unique Clicking Users] =
       CALCULATE(
           DISTINCTCOUNT(Fact_Ad_Events[user_id]),
           Fact_Ad_Events[event_type] = "Click"
       )
   MEASURE 'fact_ad_events'[Total Events] =
       COUNTROWS(Fact_Ad_Events)
EVALUATE
   SUMMARIZECOLUMNS(
       "Impressions", [Impressions],
       "Landing Page Views", [Landing Page Views],
       "Clicks", [Clicks],
       "Add to Carts", [Add to Carts],
       "Purchases", [Purchases],
       "Total Spend", [Total Spend],
       "Total Revenue", [Total Revenue],
       "CTR", [CTR],
       "CPM", [CPM],
       "CPC", [CPC],
       "Conversion Rate", [Conversion Rate],
       "CPA", [CPA],
       "ROAS", [ROAS],
       "AOV", [AOV],
       "Click to LPV Rate", [Click to LPV Rate],
       "LPV to Cart Rate", [LPV to Cart Rate],
       "Cart to Purchase Rate", [Cart to Purchase Rate],
       "Net Return", [Net Return],
       "Spend Share %", [Spend Share %],
       "Revenue Share %", [Revenue Share %],
       "Benchmark ROAS", [Benchmark ROAS],
       "Performance Status", [Performance Status],
       "Unique Clicking Users", [Unique Clicking Users],
       "Total Events", [Total Events]
   )
4. Notes for Use
DIVIDE() is used for ratios to handle division-by-zero cases safely; it returns BLANK when the denominator is zero unless an alternate result is supplied.
CTR, Conversion Rate, Click to LPV Rate, LPV to Cart Rate, Cart to Purchase Rate, Spend Share %, and Revenue Share % should generally be formatted as percentages in Power BI.
CPM, CPC, CPA, AOV, Total Spend, Total Revenue, and Net Return are monetary measures. Apply INR currency formatting where appropriate.
ROAS and Benchmark ROAS are ratios and are usually displayed as numeric multiples or decimal values, depending on the report's formatting convention.
The ALLSELECTED() expressions calculate against the selected report context. Their results can change when slicers and filters change.
The original definitions use both fact_ad_events and Fact_Ad_Events capitalization. DAX table-name matching is generally case-insensitive, but use one consistent table name in the model and documentation for clarity.
5. Measure Count
Total measures documented: 24.
