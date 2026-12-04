%sql
DESCRIBE HISTORY
mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features
LIMIT 5;



%sql
SELECT
    COUNT(DISTINCT as_of_date) AS total_snapshots,
    MIN(as_of_date) AS first_snapshot,
    MAX(as_of_date) AS last_snapshot,
    COUNT(*) AS total_records
FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features;
