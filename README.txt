from ml_mscs_mrt_target_labels import run_target_label_pipeline

SCHEMA = "mer_wealth_dev.mer_wealth_mra_mlops"

FEATURE_TABLE = f"{SCHEMA}.member_retention_features"

for horizon in [3, 6]:

    OLD_TABLE = (
        f"{SCHEMA}.member_retention_ground_truth_"
        f"{horizon}month_prediction"
    )

    TARGET_TABLE = (
        f"{SCHEMA}.member_retention_ground_truth_"
        f"{horizon}month_corrected"
    )

    # Reuse existing ground truth snapshot dates
    snapshot_dates = [
        str(row.as_of_date)
        for row in spark.table(OLD_TABLE)
        .select("as_of_date")
        .distinct()
        .orderBy("as_of_date")
        .collect()
    ]

    assert len(snapshot_dates) == 31

    # Protect against accidentally reusing a target table
    assert not spark.catalog.tableExists(TARGET_TABLE), (
        f"Target table already exists: {TARGET_TABLE}"
    )

    print(f"Starting {horizon}-month ground truth")
    print(f"Target table: {TARGET_TABLE}")

    for i, as_of_date in enumerate(snapshot_dates, start=1):

        print(f"[{horizon}M] Processing {i}/31: {as_of_date}")

        run_target_label_pipeline(
            spark=spark,
            as_of_date=as_of_date,
            outcome_horizon_mode="calendar_months",
            outcome_horizon_value=horizon,
            persist_output=True,
            target_table_name=TARGET_TABLE,
            feature_table_name=FEATURE_TABLE
        )

        print(f"Completed: {as_of_date}")

    print(f"{horizon}-month ground truth completed.")

print("Both ground truth datasets completed.")
