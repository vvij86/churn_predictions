%sql
SELECT
    fund_id,
    COUNT(*) AS total_accounts,

    COUNT_IF(current_account_fum_amount IS NULL)
        AS missing_fum_count,

    COUNT_IF(current_account_fum_amount IS NOT NULL)
        AS available_fum_count,

    ROUND(
        100.0 *
        COUNT_IF(current_account_fum_amount IS NULL)
        / COUNT(*), 2
    ) AS missing_fum_pct

FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_validation_20250531_fum_fix

WHERE as_of_date = '2025-05-31'
GROUP BY fund_id
ORDER BY missing_fum_count DESC;
