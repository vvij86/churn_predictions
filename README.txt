%sql
WITH validation AS (
    SELECT
        *,
        CASE
            WHEN current_account_fum_amount > 0
             AND partial_rollover_amount_12m IS NOT NULL
             AND current_account_fum_amount
                 + partial_rollover_amount_12m > 0
            THEN partial_rollover_amount_12m /
                 (current_account_fum_amount
                  + partial_rollover_amount_12m)
            ELSE NULL
        END AS expected_pct_12m,

        CASE
            WHEN current_account_fum_amount > 0
             AND recent_partial_rollover_amount_90d IS NOT NULL
             AND current_account_fum_amount
                 + recent_partial_rollover_amount_90d > 0
            THEN recent_partial_rollover_amount_90d /
                 (current_account_fum_amount
                  + recent_partial_rollover_amount_90d)
            ELSE NULL
        END AS expected_pct_90d

    FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_validation_20250531_fum_fix
    WHERE as_of_date = '2025-05-31'
)
SELECT
    COUNT(*) AS total_records,

    COUNT_IF(
        NOT (
            ROUND(partial_rollover_pct_12m, 6)
            <=> ROUND(expected_pct_12m, 6)
        )
    ) AS mismatch_12m,

    COUNT_IF(
        NOT (
            ROUND(recent_partial_rollover_pct_90d, 6)
            <=> ROUND(expected_pct_90d, 6)
        )
    ) AS mismatch_90d

FROM validation;
