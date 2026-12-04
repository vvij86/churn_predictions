%sql
WITH combined AS (
    SELECT '3m' AS dataset,
           account_id,
           as_of_date,
           target_churn
    FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_ground_truth_3month_prediction

    UNION ALL

    SELECT '6m' AS dataset,
           account_id,
           as_of_date,
           target_churn
    FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_ground_truth_6month_prediction
)
SELECT
    dataset,
    COUNT(DISTINCT as_of_date) AS snapshots,
    COUNT(*) AS total_records,
    SUM(target_churn) AS churn_count,
    COUNT_IF(target_churn = 0) AS non_churn_count,
    ROUND(AVG(target_churn) * 100, 4) AS churn_rate,
    COUNT(*) - COUNT(DISTINCT account_id, as_of_date)
        AS duplicate_or_null_keys,
    COUNT_IF(target_churn IS NULL) AS null_targets,
    COUNT_IF(target_churn NOT IN (0, 1)) AS invalid_targets
FROM combined
GROUP BY dataset
ORDER BY dataset;
