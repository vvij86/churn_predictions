Review ml_mscs_mrt_rollover_features.py and confirm whether partial_rollover_pct_12m and recent_partial_rollover_pct_90d are intentionally set to NULL when the account has insufficient historical observability.

Our May 2025 validation identified:

- 62,848 NULL percentage mismatches, all with tenure below 12 months.
- 390 NULL percentage mismatches, all with tenure of 1 or 2 months.

Confirm the exact conditions and whether these results are expected.

Do not modify any code.
