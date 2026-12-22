# MarketPulse – Data Dictionary

## Project Dataset

The project uses four synthetic CSV datasets for Facebook and Instagram advertising analytics.

### 1. dim_campaigns

| Column | Description |
|---|---|
| campaign_id | Unique campaign identifier |
| campaign_name | Campaign name |
| client_industry | Industry associated with campaign |
| platform | Advertising platform |
| campaign_objective | Campaign objective |
| start_date | Campaign start date |
| end_date | Campaign end date |
| daily_budget_inr | Daily campaign budget in INR |
| target_audience | Intended audience |
| campaign_status | Campaign status |

Records: 50

### 2. dim_creatives

| Column | Description |
|---|---|
| creative_id | Unique creative identifier |
| campaign_id | Associated campaign |
| creative_name | Advertisement creative name |
| ad_format | Advertisement format |
| creative_theme | Creative content theme |
| cta_type | Call-to-action type |

Records: 200

### 3. dim_users

| Column | Description |
|---|---|
| user_id | Unique user identifier |
| age_group | User age category |
| gender | User gender |
| city | User city |
| device_type | Device used |
| customer_type | New or returning customer |

Records: 9,800

### 4. fact_ad_events

| Column | Description |
|---|---|
| event_id | Unique event identifier |
| user_id | Associated user |
| campaign_id | Associated campaign |
| creative_id | Associated creative |
| platform | Advertising platform |
| event_type | Type of advertising interaction |
| event_timestamp | Event date and time |
| device_type | Device used |
| ad_spend_inr | Advertising expenditure in INR |
| revenue_inr | Recorded revenue in INR |

Records: 338,350

## Dataset Summary

- 4 tables
- 398,400 total records
- 50 campaigns
- 200 creatives
- 9,800 users
- 338,350 advertising events

All data is synthetic and intended for analytical demonstration.
