Follow ".github/copilot-instructions.md".

The corrected May 2025 validation snapshot passed consolidated validation, and all six sample accounts match the business FUM calculation.

However, full snapshot validation identified the following:

- Total records: 863328
- NULL current_account_fum_amount: 311933
- All these 311933 records have total_investment_value_asof = 0.
- Remaining FUM values match between both columns.

Investigate where unavailable investment valuations are being converted to zero, including the investment module and consolidated feature pipeline.

Correct the NULL-handling inconsistency:

- Preserve NULL when monthly valuation is unavailable.
- Preserve genuine zero balances.
- Review investment_option_count_asof and direct_investment_flag for the same missing-data issue.
- Do not blindly copy NULLs between columns. Verify the underlying valuation availability and fund mapping.
- Preserve the corrected business-aligned monthly valuation logic.
- Preserve existing rollover percentage formulas, account-level grain, historical eligibility and point-in-time constraints.
- Do not use AccountSummary.reportingDate for historical filtering or source row ordering.
- Do not modify unrelated features or churn classification logic.

Make minimal necessary changes and update relevant tests.

Provide the root cause and modified file list. Do not execute pipelines or overwrite persistent tables.
