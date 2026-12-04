%sql
SELECT
    account_id,
    as_of_date,
    partial_rollover_count_12m,
    partial_rollover_amount_12m
FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_ground_truth_6month_prediction
WHERE as_of_date = '2025-05-31'
AND account_id IN (
    22929900,
    22995597,
    22736873,
    22563073,
    22147651
)
ORDER BY account_id;
