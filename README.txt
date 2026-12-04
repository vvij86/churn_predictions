%sql
SELECT
    COUNT(*) AS total_records,

    COUNT_IF(current_account_fum_amount IS NULL)
        AS null_fum_count,

    COUNT_IF(total_investment_value_asof IS NULL)
        AS null_investment_count,

    COUNT_IF(NOT (
        ROUND(current_account_fum_amount, 2)
        <=>
        ROUND(total_investment_value_asof, 2)
    )) AS fum_mismatch_count

FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_validation_20240331_fum_fix

WHERE as_of_date = '2024-03-31';
