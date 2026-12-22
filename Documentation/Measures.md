# MarketPulse – DAX Measures

## 1. Advertising Performance

### Total Impressions

```dax
Total Impressions =
CALCULATE(
    COUNTROWS(Fact_Ad_Events),
    Fact_Ad_Events[event_type] = "Impression"
)
```

### Total Clicks

```dax
Total Clicks =
CALCULATE(
    COUNTROWS(Fact_Ad_Events),
    Fact_Ad_Events[event_type] = "Click"
)
```

### CTR

```dax
CTR =
DIVIDE(
    [Total Clicks],
    [Total Impressions],
    0
)
```

### Total Ad Spend

```dax
Total Ad Spend =
SUM(Fact_Ad_Events[ad_spend_inr])
```

### Total Revenue

```dax
Total Revenue =
SUM(Fact_Ad_Events[revenue_inr])
```

### ROAS

```dax
ROAS =
DIVIDE(
    [Total Revenue],
    [Total Ad Spend],
    0
)
```

## 2. Conversion Metrics

### Total Purchases

```dax
Total Purchases =
CALCULATE(
    COUNTROWS(Fact_Ad_Events),
    Fact_Ad_Events[event_type] = "Purchase"
)
```

### CPA

```dax
CPA =
DIVIDE(
    [Total Ad Spend],
    [Total Purchases],
    0
)
```

## 3. Audience Analytics

### Total Landing Page Views

```dax
Total Landing Page Views =
CALCULATE(
    COUNTROWS(Fact_Ad_Events),
    Fact_Ad_Events[event_type] = "Landing Page View"
)
```

### Total Add to Cart

```dax
Total Add to Cart =
CALCULATE(
    COUNTROWS(Fact_Ad_Events),
    Fact_Ad_Events[event_type] = "Add to Cart"
)
```

### Unique Clicking Users

```dax
Unique Clicking Users =
CALCULATE(
    DISTINCTCOUNT(Fact_Ad_Events[user_id]),
    Fact_Ad_Events[event_type] = "Click"
)
```

### Unique Purchasing Users

```dax
Unique Purchasing Users =
CALCULATE(
    DISTINCTCOUNT(Fact_Ad_Events[user_id]),
    Fact_Ad_Events[event_type] = "Purchase"
)
```

## 4. Creative and Funnel Analytics

### Total Events

```dax
Total Events =
COUNTROWS(Fact_Ad_Events)
```

## 5. Notes

- CTR is expressed as a percentage.
- ROAS is a revenue-to-ad-spend ratio.
- CPA is advertising spend divided by recorded purchase events.
- Unique user measures count distinct users associated with an event type.
- Event funnel counts represent aggregate events, not verified user-level progression.
- All financial metrics are denominated in INR.
