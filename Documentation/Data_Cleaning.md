# MarketPulse – Data Inspection and Cleaning

## 1. Data Inspection

All four CSV files were inspected before analysis.

| Table | Rows | Columns | Missing Values | Duplicates |
|---|---:|---:|---:|---:|
| dim_campaigns | 50 | 10 | 0 | 0 |
| dim_creatives | 200 | 6 | 0 | 0 |
| dim_users | 9,800 | 6 | 0 | 0 |
| fact_ad_events | 338,350 | 10 | 0 | 0 |

## 2. Data Type Validation

- Text columns were loaded as text.
- Campaign start_date and end_date required date conversion.
- event_timestamp required date/time conversion.
- ad_spend_inr and revenue_inr were stored as decimal values.

## 3. Primary Key Validation

| Table | Primary Key | Unique Records |
|---|---|---:|
| dim_campaigns | campaign_id | 50/50 |
| dim_creatives | creative_id | 200/200 |
| dim_users | user_id | 9,800/9,800 |
| fact_ad_events | event_id | 338,350/338,350 |

No duplicate primary keys were identified.

## 4. Referential Integrity

The following relationships were validated:

- fact_ad_events[user_id] → dim_users[user_id]
- fact_ad_events[campaign_id] → dim_campaigns[campaign_id]
- fact_ad_events[creative_id] → dim_creatives[creative_id]
- dim_creatives[campaign_id] → dim_campaigns[campaign_id]

No orphan foreign keys were identified.

Additional consistency checks confirmed:

- Every event's campaign matched its creative's campaign.
- Event platform matched campaign platform.
- Event device matched the associated user's device.

## 5. Data Modelling Decisions

A star schema was designed using:

- One fact table: fact_ad_events.
- Three dimension tables: dim_campaigns, dim_creatives and dim_users.

The fact table connects to each dimension through its corresponding key.

Duplicated platform and device_type attributes in the fact table were not used for analytical slicing; the dimension-table attributes were preferred.

The creative-to-campaign relationship was treated as a reference link rather than an additional active model relationship.

## 6. Data Quality Conclusion

The inspection identified:

- Zero missing values.
- Zero full-row duplicates.
- Zero duplicate primary keys.
- Zero orphan foreign keys.

The dataset passed the initial structural and referential-integrity checks and was suitable for subsequent analytical modelling.
