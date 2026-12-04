SELECT
    a.fundID AS original_fund_id,
    ai.fundID AS valuation_fund_id,
    COUNT(DISTINCT ai.accountID) AS account_count
FROM edge.accountInvestments ai
INNER JOIN edge.accountSummary a
    ON a.accountID = ai.accountID
WHERE a.fundID IN (2480, 690, 5876, 5802, 5887, 5838, 5884)
AND ai.investmentDate >= '2025-05-01'
AND ai.investmentDate <= '2025-05-31'
GROUP BY a.fundID, ai.fundID
ORDER BY a.fundID, account_count DESC;
