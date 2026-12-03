Follow ".github/copilot-instructions.md".

April 2023 feature snapshot regeneration using the extended May 2022 historical source start is successful.

Validation results:

- Old and new account population: 733,411.
- All account keys matched.
- Zero duplicates and detected future leakage violations.
- 16 feature columns have changed.

Review whether the changes in contribution features, partial rollover percentages, total_investment_value_asof and current_account_fum_amount are expected.

Verify that source coverage indicators and NULL handling remain correct, especially for sparse historical sources.

Confirm whether April 2023 to March 2025 (24 snapshots) is sufficient for selective regeneration, considering all feature dependencies and source-specific coverage changes.

Provide Databricks execution code to safely refresh the affected snapshots in the existing member_retention_features table, preserving all unaffected snapshots.

Do not modify files or execute pipelines. Keep the response concise.
