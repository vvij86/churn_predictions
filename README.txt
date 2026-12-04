SELECT
    fundID,
    COUNT(*) AS investment_records,
    COUNT(DISTINCT accountID) AS distinct_accounts,
    MIN(investmentDate) AS earliest_valuation,
    MAX(investmentDate) AS latest_valuation,
    COUNT(DISTINCT CASE
        WHEN investmentDate >= '2025-05-01'
         AND investmentDate <= '2025-05-31'
        THEN accountID
    END) AS accounts_with_may_valuation
FROM edge.accountInvestments
WHERE fundID IN (
    2480, 5651, 5896, 5876,
    690, 5890, 5891, 5888
)
AND investmentDate <= '2025-05-31'
GROUP BY fundID
ORDER BY fundID;
