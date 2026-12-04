Follow ".github/copilot-instructions.md".

The six-month temporal split pipeline has successfully executed with dry_run=False and persist_output=True.

Update only temporal_split_validation.sql to reference the following current tables:

Ground truth:
mer_wealth_dev.mer_wealth_mra_mlops.member_retention_ground_truth_6month_prediction

Temporal split assignment:
mer_wealth_dev.mer_wealth_mra_mlops.member_retention_temporal_split_assignment_6month_prediction

Ensure the validation uses the existing six-calendar-month outcome horizon and purge_days=0.

Preserve all existing validation logic, account-level grain, eligibility and point-in-time rules.

Do not use AccountSummary.reportingDate for historical filtering or source row ordering. Preserve fundJoinDate eligibility rules.

Do not modify Python files, split strategy, configuration, feature values or churn labels.

Do not execute the SQL or regenerate datasets.

Summarize the changes made.
