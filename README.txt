from datetime import date
import calendar

from ml_mscs_mrt_consolidated_features import (
    run_consolidated_feature_pipeline
)

TARGET_TABLE = (
    "mer_wealth_dev.mer_wealth_mra_mlops."
    "member_retention_features_fum_corrected"
)

# Generate all 40 existing month-end snapshot dates
snapshot_dates = []

for year in range(2023, 2027):
    for month in range(1, 13):

        last_day = calendar.monthrange(year, month)[1]
        snapshot_date = date(year, month, last_day)

        if date(2023, 4, 30) <= snapshot_date <= date(2026, 7, 31):
            snapshot_dates.append(snapshot_date.isoformat())

assert len(snapshot_dates) == 40

print(f"Total snapshots: {len(snapshot_dates)}")
print(f"Target table: {TARGET_TABLE}")

# Regenerate all 92 features
for i, as_of_date in enumerate(snapshot_dates, start=1):

    print(f"Processing {i}/40: {as_of_date}")

    run_consolidated_feature_pipeline(
        spark=spark,
        as_of_date=as_of_date,
        persist_output=True,
        target_table_name=TARGET_TABLE
    )

    print(f"Completed: {as_of_date}")

print("All 40 historical snapshots completed.")
