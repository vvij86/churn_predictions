%sql
SELECT
    account_id,
    as_of_date,
    recent_partial_rollover_count_90d,
    recent_partial_rollover_amount_90d,
    current_account_fum_amount,
    total_investment_value_asof,
    investment_option_count_asof,
    contribution_amount_12m,
    contribution_count_12m
FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_ground_truth_6month_prediction
WHERE as_of_date = '2025-05-31'
  AND recent_partial_rollover_amount_90d > 0
ORDER BY RAND(42)
LIMIT 5;
