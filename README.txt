%sql
WITH old_keys AS (
    SELECT account_id, as_of_date
    FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features
    VERSION AS OF 174
),
new_keys AS (
    SELECT account_id, as_of_date
    FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features
)
SELECT
    COUNT_IF(o.account_id IS NULL) AS newly_added_records,
    COUNT_IF(n.account_id IS NULL) AS missing_records,
    COUNT_IF(
        o.account_id IS NOT NULL
        AND n.account_id IS NOT NULL
    ) AS matched_records
FROM old_keys o
FULL OUTER JOIN new_keys n
    ON o.account_id = n.account_id
    AND o.as_of_date = n.as_of_date;
