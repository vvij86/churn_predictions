%sql
SELECT
    'Old Snapshot' AS dataset,
    COUNT(*) AS total_records,
    COUNT(DISTINCT account_id) AS unique_accounts
FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features
WHERE as_of_date = '2023-04-30'

UNION ALL

SELECT
    'New Snapshot',
    COUNT(*),
    COUNT(DISTINCT account_id)
FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_validation_apr2023
WHERE as_of_date = '2023-04-30';
