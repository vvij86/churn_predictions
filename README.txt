SELECT
    ai.fundID AS valuation_fund_id,
    COUNT(DISTINCT ai.accountID) AS account_count
FROM edge.accountInvestments ai
WHERE ai.investmentDate >= '2025-05-01'
AND ai.investmentDate <= '2025-05-31'
AND ai.accountID IN (
    SELECT DISTINCT accountID
    FROM edge.accountSummary
    WHERE fundID = 2480
)
GROUP BY ai.fundID
ORDER BY account_count DESC;
