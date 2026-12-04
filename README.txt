SCHEMA = "mer_wealth_dev.mer_wealth_mra_mlops"

for horizon in [3, 6]:

    old_table = (
        f"{SCHEMA}.member_retention_ground_truth_"
        f"{horizon}month_prediction"
    )

    new_table = (
        f"{SCHEMA}.member_retention_ground_truth_"
        f"{horizon}month_corrected"
    )

    print(f"\n{horizon}-MONTH GROUND TRUTH VALIDATION")

    display(spark.sql(f"""
        SELECT
            COUNT(*) AS total_records,
            COUNT(DISTINCT as_of_date) AS total_snapshots,
            COUNT_IF(target_churn = 1) AS churn_records,
            COUNT_IF(target_churn = 0) AS non_churn_records,
            COUNT_IF(
                target_churn IS NULL
                OR target_churn NOT IN (0, 1)
            ) AS invalid_labels,
            COUNT(*) - COUNT(
                DISTINCT account_id, as_of_date
            ) AS duplicate_keys
        FROM {new_table}
    """))

    display(spark.sql(f"""
        SELECT
            COUNT_IF(o.account_id IS NULL)
                AS added_records,
            COUNT_IF(n.account_id IS NULL)
                AS missing_records,
            COUNT_IF(
                o.account_id IS NOT NULL
                AND n.account_id IS NOT NULL
                AND NOT (o.target_churn <=> n.target_churn)
            ) AS changed_churn_labels
        FROM {old_table} o
        FULL OUTER JOIN {new_table} n
            ON o.account_id = n.account_id
            AND o.as_of_date = n.as_of_date
    """))
