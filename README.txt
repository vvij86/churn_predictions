WITH latest_investments AS (
    SELECT
        accountID,
        investmentCode,
        investmentDate,
        units,
        value,
        ROW_NUMBER() OVER (
            PARTITION BY accountID, investmentCode
            ORDER BY investmentDate DESC
        ) AS rn
    FROM edge.accountInvestments
    WHERE accountID = 22649539
      AND investmentDate <= '2025-05-31'
)
SELECT
    accountID,
    investmentCode,
    investmentDate,
    units,
    value,
    SUM(CAST(value AS DECIMAL(18,2))) OVER ()
        AS total_investment_value
FROM latest_investments
WHERE rn = 1;
