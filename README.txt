SELECT
    fundID,
    EOMONTH(investmentDate) AS valuation_month,
    COUNT(*) AS total_records,
    COUNT(DISTINCT accountID) AS distinct_accounts
FROM edge.accountInvestments
WHERE fundID IN (
    2480, 690, 5876, 5802,
    5887, 5838, 5884
)
AND investmentDate >= '2024-01-01'
AND investmentDate < '2026-09-01'
GROUP BY
    fundID,
    EOMONTH(investmentDate)
ORDER BY
    fundID,
    valuation_month;
