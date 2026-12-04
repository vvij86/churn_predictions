%sql
WITH old_data AS (
    SELECT *
    FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features
    WHERE as_of_date = '2024-03-31'
),
new_data AS (
    SELECT *
    FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features_validation_20240331_fum_fix
    WHERE as_of_date = '2024-03-31'
)
SELECT
    COUNT_IF(o.account_id IS NOT NULL)
        AS old_records,

    COUNT_IF(n.account_id IS NOT NULL)
        AS new_records,

    COUNT_IF(o.account_id IS NULL)
        AS added_accounts,

    COUNT_IF(n.account_id IS NULL)
        AS missing_accounts,

    COUNT_IF(NOT (
        o.contribution_count_12m
        <=> n.contribution_count_12m
    )) AS contribution_count_mismatch,

    COUNT_IF(NOT (
        ROUND(o.contribution_amount_12m, 2)
        <=> ROUND(n.contribution_amount_12m, 2)
    )) AS contribution_amount_mismatch,

    COUNT_IF(NOT (
        o.partial_rollover_count_12m
        <=> n.partial_rollover_count_12m
    )) AS rollover_count_mismatch,

    COUNT_IF(NOT (
        ROUND(o.partial_rollover_amount_12m, 2)
        <=> ROUND(n.partial_rollover_amount_12m, 2)
    )) AS rollover_amount_mismatch,

    COUNT_IF(NOT (
        ROUND(o.recent_partial_rollover_amount_90d, 2)
        <=> ROUND(n.recent_partial_rollover_amount_90d, 2)
    )) AS recent_rollover_mismatch

FROM old_data o
FULL OUTER JOIN new_data n
    ON o.account_id = n.account_id
    AND o.as_of_date = n.as_of_date;
