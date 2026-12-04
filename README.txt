DECLARE @AsOfDate DATE = '2025-05-31';

WITH latest_valuation AS (
    SELECT
        accountID,
        fundID,
        MAX(investmentDate) AS latest_date
    FROM edgeSource.accountInvestments
    WHERE accountID IN (
        22929900,
        22995597,
        22736873,
        22563073,
        22147651
    )
    AND investmentDate >= '2025-05-01'
    AND investmentDate <= @AsOfDate
    GROUP BY accountID, fundID
)
SELECT
    a.accountID,
    MAX(a.investmentDate) AS valuation_date,
    COUNT(DISTINCT a.investmentCode)
        AS investment_option_count,
    SUM(CAST(a.value AS DECIMAL(18,2)))
        AS total_fum
FROM edgeSource.accountInvestments a
INNER JOIN latest_valuation l
    ON a.accountID = l.accountID
    AND a.fundID = l.fundID
    AND a.investmentDate = l.latest_date
GROUP BY a.accountID
ORDER BY a.accountID;
