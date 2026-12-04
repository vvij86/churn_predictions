%sql
SELECT
    account_id,
    as_of_date,
    ROUND(current_account_fum_amount, 2) AS fum,
    ROUND(total_investment_value_asof, 2) AS investment_value,
    investment_option_count_asof,
    direct_investment_flag,
    partial_rollover_pct_12m,
    recent_partial_rollover_pct_90d
FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_validation_20250531_fum_fix
WHERE as_of_date = '2025-05-31'
AND account_id IN (
    22649539,
    22147651,
    22563073,
    22736873,
    22929900,
    22995597
)
ORDER BY account_id;
