%sql
SELECT
    COUNT_IF(o.account_id IS NULL) AS added_records,
    COUNT_IF(n.account_id IS NULL) AS missing_records
FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features o
FULL OUTER JOIN
mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_fum_corrected n
ON o.account_id = n.account_id
AND o.as_of_date = n.as_of_date;
