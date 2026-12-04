SCHEMA = "mer_wealth_dev.mer_wealth_mra_mlops"

for horizon in [3, 6]:

    print(f"{horizon}-month FUM validation")

    display(spark.sql(f"""
        SELECT
            COUNT_IF(f.account_id IS NULL)
                AS missing_feature_records,
            COUNT_IF(
                NOT (
                    g.current_account_fum_amount
                    <=> f.current_account_fum_amount
                )
                OR NOT (
                    g.total_investment_value_asof
                    <=> f.total_investment_value_asof
                )
            ) AS fum_mismatches
        FROM {SCHEMA}.member_retention_ground_truth_{horizon}month_corrected g
        LEFT JOIN {SCHEMA}.member_retention_features f
            ON g.account_id = f.account_id
            AND g.as_of_date = f.as_of_date
    """))
