from ml_mscs_mrt_consolidated_features import (
    run_consolidated_feature_pipeline
)

run_consolidated_feature_pipeline(
    spark=spark,
    as_of_date="2024-03-31",
    persist_output=True,
    target_table_name=(
        "mer_wealth_dev.mer_wealth_mra_mlops."
        "member_retention_features_validation_20240331_fum_fix"
    )
)
