SCHEMA = "mer_wealth_dev.mer_wealth_mra_mlops"

for horizon, version in [(3, 32), (6, 33)]:

    table = (
        f"{SCHEMA}.member_retention_ground_truth_"
        f"{horizon}month_prediction"
    )

    result = spark.sql(f"""
        WITH old_data AS (
            SELECT account_id, as_of_date, target_churn
            FROM {table} VERSION AS OF {version}
        ),
        new_data AS (
            SELECT account_id, as_of_date, target_churn
            FROM {table}
        )
        SELECT
            '{horizon}m' AS dataset,
            COUNT_IF(o.account_id IS NULL) AS added_records,
            COUNT_IF(n.account_id IS NULL) AS missing_records,
            COUNT_IF(
                o.account_id IS NOT NULL
                AND n.account_id IS NOT NULL
                AND NOT (o.target_churn <=> n.target_churn)
            ) AS changed_churn_labels
        FROM old_data o
        FULL OUTER JOIN new_data n
            ON o.account_id = n.account_id
            AND o.as_of_date = n.as_of_date
    """)

    display(result)
