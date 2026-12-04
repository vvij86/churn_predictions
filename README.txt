SELECT
    investmentDate,
    COUNT(*) AS record_count,
    SUM(CAST(value AS DECIMAL(18,2))) AS investment_value
FROM edge.accountInvestments
WHERE accountID = 22649539
  AND investmentDate <= '2025-05-31'
GROUP BY investmentDate
ORDER BY investmentDate DESC;




SELECT *
FROM edge.accountInvestments
WHERE accountID = 22649539
  AND investmentDate = (
      SELECT MAX(investmentDate)
      FROM edge.accountInvestments
      WHERE accountID = 22649539
        AND investmentDate <= '2025-05-31'
  );
