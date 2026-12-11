# GA4 Demo Analysis Codebook

| Variable | Definition | Calculation or source |
|---|---|---|
| `event_count` | Total number of recorded GA4 event rows | `COUNT(*)` across all daily sample tables |
| `day_count` | Number of distinct dates represented | `COUNT(DISTINCT event_date)` |
| `avg_events_per_day` | Average number of events recorded per day | `event_count / day_count` |
| `event_name` | Name assigned to a recorded interaction | GA4 event field, such as `page_view` or `purchase` |
| `event_date` | Calendar date associated with the event | GA4 export field formatted as `YYYYMMDD` |
| `page_location` | URL associated with a page-view event | Nested value in `event_params` |
| `user_pseudo_id` | Pseudonymous browser or device identifier | GA4 export field; not equivalent to a verified person |
| `traffic_source` | First-user acquisition source information | GA4 export record containing source, medium, and campaign |

## Data source

Google public BigQuery dataset: `bigquery-public-data.ga4_obfuscated_sample_ecommerce`

Analysis period: November 1, 2020 through January 31, 2021.

## Important limitation

The dataset is obfuscated and represents the Google Merchandise Store. It is used only to demonstrate a reproducible GA4 analysis workflow and does not represent traffic to Spencer Conway's portfolio.
