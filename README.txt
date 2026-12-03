from datetime import date
from calendar import monthrange

from ml_mscs_mrt_consolidated_features import (
    run_consolidated_feature_pipeline
)

from ml_mscs_mrt_config import (
    HISTORICAL_SOURCE_START_DATE
)

assert str(HISTORICAL_SOURCE_START_DATE) == "2022-05-01"

TARGET_TABLE = (
    "mer_wealth_dev.mer_wealth_mra_mlops."
    "member_retention_features"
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

    run_consolidated_feature_pipeline(
        spark=spark,
        as_of_date=as_of_date,
        persist_output=True,
        target_table_name=TARGET_TABLE
    )

    print(f"Completed: {as_of_date}")

print("Historical feature refresh completed")
