The May 2025 validation snapshot execution failed with:

ValueError: TODO: Base population is missing required fund_id for account-to-fund valuation mapping.

Follow ".github/copilot-instructions.md".

Trace the base population DataFrame passed from the consolidated feature pipeline to the investment and rollover modules.

- Identify where fund_id is missing or dropped.
- Reuse the existing historically valid account-to-fund mapping.
- Ensure fund_id is available to the shared investment valuation module.
- Do not arbitrarily select a fund or remove the fund_id join condition.
- Preserve the business-aligned monthly FUM calculation.
- Maintain exactly one row per account_id per as_of_date.
- Preserve existing historical eligibility rules and reportingDate exclusion constraints.
- Do not change unrelated features, churn rules or output schema.

Make only the necessary code changes. Provide the root cause and updated file list.

Do not execute pipelines or modify persistent tables.
