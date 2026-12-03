Follow ".github/copilot-instructions.md".

The historical source start date needs to be extended from 01-Apr-2023 to 01-May-2022 for ML feature lookback calculations.

Requirements:

- Retain April 2023 as the training start period.
- Retain the existing 12-month feature lookback and prediction horizons.
- Maintain one record per account_id per as_of_date.
- Preserve existing churn rules, historical eligibility, NULL handling and point-in-time constraints.
- Do not use AccountSummary.reportingDate for historical filtering or source row ordering.
- FundJoinDate alone does not establish historical validity of mutable attributes.

Review the existing implementation and identify:

1. Required configuration and code changes.
2. Databricks SQL queries to verify historical data availability from May 2022 across relevant source tables.
3. Historical feature and Ground Truth snapshots requiring regeneration.
4. Whether selective regeneration is possible instead of regenerating all snapshots.

Do not modify any files or execute pipelines yet. Keep the response concise.
