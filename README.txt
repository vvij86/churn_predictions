%sql
SELECT
    COUNT(*) AS null_fum_records,

    COUNT_IF(total_investment_value_asof = 0)
        AS investment_value_zero,

    COUNT_IF(total_investment_value_asof > 0)
        AS investment_value_positive,

    COUNT_IF(total_investment_value_asof < 0)
        AS investment_value_negative,

    COUNT_IF(total_investment_value_asof IS NULL)
        AS investment_value_null

FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_validation_20250531_fum_fix

WHERE as_of_date = '2025-05-31'
AND current_account_fum_amount IS NULL;
