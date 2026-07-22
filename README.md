# aia-data-sample

Sample data for the AIA Audit Analytics course (VTI Academy).

The `main` branch holds the combined master snapshot. Each **date branch**
(`20260718` … `20260722`) holds a single-day feed with the same schema and
file names — useful for practising daily-feed ingestion and date-based audit tests.

| File | Description |
|---|---|
| policy_dummy_tables.csv | Policy master snapshot (carried over) |
| agent_dummy_tables.csv | Agent master snapshot (carried over) |
| premium_dummy_tables.csv | **New audit topic** — premium collections / reconciliation feed |

## Premium collections (audit hot topic)

A revenue-assurance feed for reconciliation testing. Key fields:
`DUE_AMOUNT` vs `PAID_AMOUNT` (`VARIANCE`), `DUE_DATE`/`PAID_DATE`/`DAYS_LATE`,
`PAYMENT_STATUS` (Paid / Partial / Overpaid / Overdue / Unpaid),
and `RECON_STATUS` (Matched / Investigate / Unmatched).

Seeded anomalies (~10%) support common tests:
short/partial payments, overpayments, unallocated cash (blank `POLICY_NUMBER`),
and overdue collections past the 30-day grace period.

Raw base URL for notebooks:

```
https://raw.githubusercontent.com/MeowvipPro/aia-data-sample/main/
```
