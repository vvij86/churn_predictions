Follow ".github/copilot-instructions.md".

Correct the existing investment and FUM feature calculations to align with the following business-provided Power BI SQL logic.

Business reference SQL – Account Balance at Each Month End:

WITH MonthlyValuationDate AS (
    SELECT
        ai.fundID,
        ai.accountID,
        DATEADD(DAY, 1,
            EOMONTH(ai.investmentDate, -1)) AS month_start,
        MAX(ai.investmentDate) AS InvestmentDate
    FROM MercerEdge.EdgeSource.accountInvestments ai
    INNER JOIN #AccountsInScope a
        ON a.fundID = ai.fundID
        AND a.accountID = ai.accountID
    WHERE ai.investmentDate >= @DataStart
        AND ai.investmentDate < DATEADD(DAY, 1, @ReportEnd)
    GROUP BY
        ai.fundID,
        ai.accountID,
        DATEADD(DAY, 1, EOMONTH(ai.investmentDate, -1))
)
SELECT
    d.fundID,
    d.accountID,
    d.month_start,
    d.InvestmentDate,
    SUM(ai.value) AS FUM_Event
INTO #FUM_Monthly
FROM MonthlyValuationDate d
INNER JOIN MercerEdge.EdgeSource.accountInvestments ai
    ON ai.fundID = d.fundID
    AND ai.accountID = d.accountID
    AND ai.investmentDate = d.InvestmentDate
GROUP BY
    d.fundID,
    d.accountID,
    d.month_start,
    d.InvestmentDate;

CREATE UNIQUE CLUSTERED INDEX IX_FUM_Monthly
ON #FUM_Monthly (accountID, month_start);

Identified issue:

The existing ML implementation selects the latest valuation independently for each accountID and investmentCode. This can include stale or discontinued investment holdings and overstate the current account balance.

Sample validation for 2025-05-31 identified the following discrepancies:

accountID| Existing ML FUM| Business SQL FUM
22649539| 90954.49| 75481.23
22147651| 316051.02| 286713.78
22563073| 81084.74| 63766.77

Required changes:

- Identify the latest investment valuation date per accountID and fundID within the snapshot month.
- Aggregate investment holdings only from that selected valuation date.
- Do not carry forward historical investment codes from older valuation dates.
- Preserve account-level grain and validate account-to-fund mapping, including accounts with multiple fundIDs.
- Reuse common valuation logic across investment and rollover feature modules.
- Use the existing ML eligible account population rather than introducing unrelated Power BI population filters.

Review and correct these six features:

1. current_account_fum_amount
2. total_investment_value_asof
3. investment_option_count_asof
4. direct_investment_flag
5. partial_rollover_pct_12m
6. recent_partial_rollover_pct_90d

Mandatory constraints:

- Preserve existing partial rollover percentage formulas; correct only the FUM denominator input.
- Do not change contribution or partial rollover amount/count calculations.
- Preserve NULL handling for unavailable valuation data. Do not assume missing valuations represent zero balances.
- Maintain exactly one row per account_id per as_of_date.
- Preserve existing historical source start date 2022-05-01.
- Preserve earliest training snapshot date 2023-04-30.
- Preserve existing historical account eligibility rules.
- Do not use AccountSummary.reportingDate for historical as_of_date filtering or source row ordering.
- FundJoinDate alone does not establish historical validity of mutable attributes.
- Prevent future data leakage.
- Preserve existing churn classification rules and both 3-month and 6-month prediction horizons.
- Ensure the FUM value used in the future ML scoring output aligns with the business Power BI calculation.
- Preserve existing output column names and schema.

Review the source data assumptions regarding complete holdings on each valuation date, missing monthly valuations and duplicate investment records. Highlight any unresolved ambiguity.

Update relevant validation logic and tests.

Provide:

- Updated file list.
- Affected feature list.
- Historical snapshot regeneration impact.
- Databricks execution code to regenerate only the 2025-05-31 feature snapshot into a separate validation table.
- SQL validation queries to compare existing and corrected feature values for the sample accounts.

Make only necessary code changes. Do not execute pipelines, regenerate historical snapshots or overwrite existing persistent tables.
