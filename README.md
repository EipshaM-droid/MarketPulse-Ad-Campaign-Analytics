# MarketPulse-Ad-Campaign-Analytics

A Marketing analytics Project 

**Author:** EIPSHA MITTAL — [LinkedIn](https://www.linkedin.com/in/eipsha-mittal/)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-217346?style=flat&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat)
![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)

---

## 1. Project Overview

MarketPulse is an end-to-end business analytics project that analyses advertising campaign performance across Facebook and Instagram using Power BI.

The project uses a synthetic dataset containing 338,350 advertising interaction events, 50 campaigns, 200 creatives and approximately 9,800 users.

I built the full pipeline myself: loading and typing raw CSVs in Power Query, modeling a star schema (one fact table, four dimension tables), writing DAX measures, designing an interactive reports.

## 2. Business Objectives

- Compare Facebook and Instagram advertising performance.
- Identify high-performing and underperforming campaigns.
- Analyse audience engagement by demographics, city and device.
- Evaluate creative performance across advertising formats and CTA types.
- Analyse advertising funnel event volumes.
- Identify opportunities for campaign optimisation.

## 3. Tools & Technologies

- Microsoft Excel
- Power BI
- Power Query
- DAX
- GitHub

## 4. Project Dashboards

### 1. Executive Overview
Overall advertising performance, revenue, spend, CTR and ROAS.

### 2. Campaign Performance
Campaign-level revenue, ROAS, CPA and advertising spend.

### 3. Audience Insights
Audience demographics, geographic distribution, device performance and customer segmentation.

### 4. Creative & Funnel Analysis
Creative performance, ad formats, CTA effectiveness and advertising event funnel.

## 5. Dataset

The project contains four tables:

| Table | Records |
|---|---:|
| dim_campaigns | 50 |
| dim_creatives | 200 |
| dim_users | 9,800 |
| fact_ad_events | 338,350 |

The dataset is synthetic and created for analytical demonstration.

## 6. Data Preparation Process

All transformations were done in Power Query before loading into the model:

1. **Loaded** four raw CSVs (`dim_campaigns.csv`, `dim_creatives.csv`, `dim_users.csv`, `fact_ad_events.csv`).
2. **Corrected data types**  for every column — IDs as integers, `timestamp` as datetime, `start_date`/`end_date` as date, `total_budget` as decimal — rather than relying on Power BI's auto-detection, which frequently misreads mixed-format columns.
3. **Created Dim_data table** - A separate dim_date table was created using Power Query.The purpose of this table is to support time-based analysis and provide a dedicated date dimension for the data model.
4. **Built the relationship model**, connecting the fact table to all four dimension tables on their respective keys.
5. **Created 24 DAX measures** covering event volume (Impressions, Landing Page Views, Clicks, Add to Carts, Purchases, Unique Clicking Users, Total Events), spend and revenue (Total Spend, Total Revenue, Net Return, ROAS, AOV), efficiency and conversion metrics (CTR, CPM, CPC, Conversion Rate, CPA), funnel rates (Click to LPV Rate, LPV to Cart Rate, Cart to Purchase Rate), and performance benchmarks (Spend Share %, Revenue Share %, Benchmark ROAS, Performance Status). Used `DIVIDE()` for ratio calculations to safely handle division-by-zero cases.

## 7. KPIs & Metrics

| KPI | Formula | Purpose |
|---|---|---|
| Impressions | Count of `event_type = Impression` | Measures ad reach |
| Landing Page Views | Count of `event_type = Landing Page View` | Measures landing page traffic |
| Clicks | Count of `event_type = Click` | Measures user interaction |
| Add to Carts | Count of `event_type = Add to Cart` | Tracks purchase intent |
| Purchases | Count of `event_type = Purchase` | Measures completed purchases |
| Unique Clicking Users | Distinct count of users generating Click events | Measures unique audience engagement |
| CTR | Clicks / Impressions | Measures click-through effectiveness |
| CPM | (Total Spend / Impressions) * 1,000 | Measures cost per thousand impressions |
| CPC | Total Spend / Clicks | Measures cost per click |
| Conversion Rate | Purchases / Clicks | Measures click-to-purchase conversion |
| CPA | Total Spend / Purchases | Measures cost per acquisition |
| ROAS | Total Revenue / Total Spend | Measures advertising return |
| AOV | Total Revenue / Purchases | Measures average order value |
| Net Return | Total Revenue - Total Spend | Measures revenue after ad spend |
| Click to LPV Rate | Landing Page Views / Clicks | Measures click-to-landing-page progression |
| LPV to Cart Rate | Add to Carts / Landing Page Views | Measures landing-page-to-cart progression |
| Cart to Purchase Rate | Purchases / Add to Carts | Measures cart-to-purchase conversion |
| Spend Share % | Current Spend / Selected-context Spend | Shows share of advertising spend |
| Revenue Share % | Current Revenue / Selected-context Revenue | Shows contribution to total revenue |
| Benchmark ROAS | ROAS across the selected context | Provides a comparison benchmark |
| Performance Status | ROAS compared with Benchmark ROAS | Classifies campaign performance |
| Total Events | Count of all rows in the fact table | Measures total recorded marketing events |

**Note:**
- Ratio measures use `DIVIDE()` to safely handle division-by-zero cases.
- Spend Share %, Revenue Share %, and Benchmark ROAS use `ALLSELECTED()` to respect the selected report context.
- Performance Status classifies results as `No purchases`, `Below average`, or `Above average`.
- Monetary measures are calculated in INR.

## 8. Dashboard Walkthrough

The MarketPulse dashboard consists of four interactive pages designed to provide insights into marketing campaign performance.

- **Executive Overview** — Displays key KPI cards including CTR, Impressions, ROAS, Total Revenue, Total Spend, and Clicks. Includes revenue trends, platform performance, campaign objective comparisons, and spend vs. revenue analysis.
- **Campaign Performance** — Provides campaign-level analysis using ROAS, Purchases, CPA, advertising spend, and revenue to evaluate campaign effectiveness.
- **Audience Insights** — Analyzes audience behavior across customer types, age groups, devices, gender, and geographical locations.
- **Creative & Funnel Analysis** — Evaluates creative performance by ad format, creative theme, and CTA type, along with customer journey events such as impressions, clicks, landing page views, add-to-carts, and purchases.

The dashboard also includes interactive slicers to filter and explore marketing performance across different dimensions.

## 9. Interpretation 

- **CMO Dashboard:** Revenue builds into **May 2026** and falls sharply across **June–July 2026** as campaigns wind down. Objective-level ROAS stays within a narrow band (~56.9–67.0), while dual-axis platform visuals make quick comparisons harder to read.
  
- **Campaign Performance:** Returns are heavily concentrated at the top (**CMP050** leads revenue; **CMP018** is a strong ROAS/CPA outlier). Bottom-tier campaigns include **CMP024** at **0.00 ROAS**, warranting a tracking vs. demand check before further spend.
  
- **Audience Insights:** **8.23K** unique clickers out of **18K** clicks indicate repeat click behavior. **Mobile** is more CPA-efficient than **Tablet**, and new vs. returning ROAS are closely matched, though city-level map density limits exact geographic conclusions.

- **Creative & Funnel Analysis:** **Video** leads CPA efficiency, and **Customer Testimonial** / **Lifestyle** themes plus **Book Now** / **Shop Now** CTAs sit near the top on ROAS. The primary bottleneck is **Landing Page View (14,500) → Add to Cart (4,200)** (~29.0%), and zero-revenue rows in the creative table suggest sorting/filtering or low-volume edge cases.


## 10. Business Recommendations


### Budget Reallocation & Campaign Strategy
- **Protect & test top performers:** Slowly increase the budget for CMP050 (most revenue) and CMP018 (best ROAS and lowest cost per purchase), while watching to make sure costs stay low.
- **Pause weak campaigns:** stop spending on the lowest-performing campaigns and move that money to the ones that work.

### Funnel & Conversion Rate Optimization (CRO)
- **Fix the LPV → Add-to-Cart bottleneck:** Only about 29% of people who land on the site (14,500) actually add something to their cart (4,200). Make your mobile site load faster, show prices and shipping clearly, and make your offer easy to understand right at the top.
- **Reduce checkout friction:** Simplify the checkout process and add easy payment options so more people finish buying (4,200 carts down to 1,650 purchases).

### Audience & Creative Execution
- **Lean into efficient formats & angles:** Prioritize **Video** creative (lowest CPA) paired with **Customer Testimonial** and **Lifestyle** hooks, tested against **Shop Now** and **Book Now** CTAs.
- **Keep targeting broad with device weighting:** Maintain balanced gender exposure, weight mobile delivery where CPA is strongest (**₹54.66** vs. **₹65.60** on tablet).


## 11. Repository Structure

```
MarketPulse-Ad-Campaign-Analytics/
│
│
├── Documentation/
│   ├── measures.md
│   └── Data_Model.png
|
├── PowerBI/
|   ├── MarketPulse.pbix
│   └── README.md
│   
├── Screenshots/
│   ├──  01_CMO_Dashboard.png
|   ├──  02_Campaign_Performance.png
│   ├──  03_Audience_Insights.png 
│   ├──  04_Creative_Funnel_Analysis.png
│   └── README.md
| 
├── Dataset/
│   ├── dim_campaigns.csv
│   ├── dim_creatives.csv
│   ├── dim_users.csv
│   └── fact_ad_events(1).csv
│
└── README.md

```

## 12. How to View 

1. Download `MarketPulse.pbix` from the `PowerBI/` folder.
2. Open in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. The four CSVs in `dataset/` are the original source files, included for transparency and reproducibility.

