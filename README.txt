SELECT
    fundID,
    MIN(investmentDate) AS first_valuation_date,
    MAX(investmentDate) AS last_valuation_date,
    COUNT(DISTINCT accountID) AS total_accounts
FROM edge.accountInvestments
WHERE fundID IN (
    2480, 690, 5876, 5802,
    5887, 5838, 5884
)
GROUP BY fundID
ORDER BY last_valuation_date;
