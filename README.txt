%sql
SELECT
    MIN(as_of_date) AS first_snapshot,
    MAX(as_of_date) AS last_snapshot,
    COUNT(DISTINCT as_of_date) AS total_snapshots,
    COUNT(*) AS total_records,
    COUNT(DISTINCT account_id, as_of_date) AS unique_records,
    COUNT(*) - COUNT(DISTINCT account_id, as_of_date)
        AS duplicate_or_null_keys,
    COUNT_IF(account_id IS NULL OR as_of_date IS NULL)
        AS null_keys
FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features;
