from datetime import date
from calendar import monthrange
from ml_mscs_mrt_target_labels import run_target_label_pipeline

SCHEMA = "mer_wealth_dev.mer_wealth_mra_mlops"

FEATURE_TABLE = f"{SCHEMA}.member_retention_features"

TARGET_TABLE = (
    f"{SCHEMA}.member_retention_ground_truth_3month_prediction"
)

snapshots = [
    date(y, m, monthrange(y, m)[1]).isoformat()
    for y in range(2023, 2026)
    for m in range(1, 13)
    if date(2023, 4, 1) <= date(y, m, 1)
    <= date(2025, 3, 1)
]

assert len(snapshots) == 24

for i, as_of_date in enumerate(snapshots, 1):

    print(f"Processing {i}/24: {as_of_date}")

    run_target_label_pipeline(
        spark=spark,
        as_of_date=as_of_date,
        outcome_horizon_mode="calendar_months",
        outcome_horizon_value=3,
        persist_output=True,
        target_table_name=TARGET_TABLE,
        feature_table_name=FEATURE_TABLE
    )

    print(f"Completed: {as_of_date}")

print("3-month Ground Truth refresh completed")
