Follow ".github/copilot-instructions.md".

Historical feature generation and ground truth regeneration are completed successfully.

Review the existing "ml_mscs_mrt_temporal_split.py", related configuration and temporal split validation SQL.

Current dataset:

- Source: mer_wealth_dev.mer_wealth_mra_mlops.member_retention_ground_truth_6month_prediction
- 31 monthly snapshots from April 2023 to October 2025.
- Total records: 25,017,421.
- Churn records: 1,499,241.
- Prediction horizon: 6 calendar months.
- Feature lookback: 12 months.
- Grain: one row per account_id and as_of_date.
- 92 historical features.

Confirm:

1. Existing training, validation and test date ranges.
2. Whether the split prevents outcome-window leakage between training, validation and test datasets considering the six-month prediction horizon.
3. Whether the existing implementation supports time-based cross-validation.
4. Whether any configuration changes are required.
5. Provide the exact Databricks notebook execution code and output table names.

Preserve existing feature values, churn labels, eligibility and point-in-time rules.

Do not use AccountSummary.reportingDate for historical filtering or source row ordering. Preserve fundJoinDate eligibility rules. FundJoinDate alone does not establish historical validity of mutable attributes.

Do not modify files, regenerate datasets or execute any code. Review only.
