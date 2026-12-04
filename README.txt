%sql
SELECT
    account_tenure_months,
    COUNT(*) AS affected_accounts,
    COUNT_IF(partial_rollover_amount_12m = 0)
        AS zero_rollover_count,
    COUNT_IF(partial_rollover_amount_12m > 0)
        AS positive_rollover_count
FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_validation_20250531_fum_fix
WHERE as_of_date = '2025-05-31'
AND current_account_fum_amount > 0
AND partial_rollover_pct_12m IS NULL
AND partial_rollover_amount_12m >= 0
GROUP BY account_tenure_months
ORDER BY account_tenure_months;
