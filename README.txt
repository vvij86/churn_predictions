Follow ".github/copilot-instructions.md".

Extend the historical source start date to 2022-05-01 while retaining the training snapshot start date as 2023-04-30.

Databricks DEV historical availability from May 2022 to March 2023:

- Money inflow: 11/11 months.
- Rollover payments: 11/11 months.
- Third-party authority: 11/11 months.
- Campaign events: 6/11 months.
- Investments: 4/11 months.
- Helpline: 3/11 months.
- Website engagement: 0/11 months.

Requirements:

- Preserve source-specific historical coverage indicators and NULL handling.
- Do not assume complete coverage for every source from May 2022.
- Distinguish unavailable history from genuine inactivity.
- Retain existing feature definitions, churn rules and prediction horizons.
- Maintain one row per account_id per as_of_date.
- Do not use AccountSummary.reportingDate for historical filtering or source row ordering.
- FundJoinDate alone does not establish historical validity of mutable attributes.
- Enforce 2023-04-30 as the earliest training snapshot.
- Verify affected snapshot dates, including contribution baseline windows.
- Make only necessary code changes.

Provide the updated file list and execution code for regenerating a single April 2023 feature snapshot into a separate validation table.

Do not execute pipelines or overwrite existing persistent tables.
