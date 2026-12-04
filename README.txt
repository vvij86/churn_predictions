%sql
SELECT
    COUNT_IF(
        partial_rollover_pct_12m IS NULL
        AND current_account_fum_amount > 0
        AND partial_rollover_amount_12m = 0
    ) AS null_pct_with_zero_rollover_12m,

    COUNT_IF(
        partial_rollover_pct_12m IS NULL
        AND current_account_fum_amount > 0
        AND partial_rollover_amount_12m > 0
    ) AS null_pct_with_positive_rollover_12m,

    COUNT_IF(
        recent_partial_rollover_pct_90d IS NULL
        AND current_account_fum_amount > 0
        AND recent_partial_rollover_amount_90d = 0
    ) AS null_pct_with_zero_rollover_90d,

    COUNT_IF(
        recent_partial_rollover_pct_90d IS NULL
        AND current_account_fum_amount > 0
        AND recent_partial_rollover_amount_90d > 0
    ) AS null_pct_with_positive_rollover_90d

FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_validation_20250531_fum_fix
WHERE as_of_date = '2025-05-31';
