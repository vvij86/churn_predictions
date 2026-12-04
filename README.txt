DECLARE @AsOfDate DATE = '2025-05-31';

SELECT
    accountID,
    inflowType,
    inflowDescription,
    inflowSourceDescription,
    inflowInternalTransferFlag,
    inflowTakeonTransferFlag,
    COUNT(*) AS record_count,
    SUM(CAST(inflowAmount AS DECIMAL(18,2)))
        AS total_amount
FROM edge.accountMoneyInflow
WHERE accountID IN (
    22929900,
    22995597,
    22736873,
    22563073,
    22147651
)
AND inflowDateReceived > DATEADD(MONTH, -12, @AsOfDate)
AND inflowDateReceived <= @AsOfDate
GROUP BY
    accountID,
    inflowType,
    inflowDescription,
    inflowSourceDescription,
    inflowInternalTransferFlag,
    inflowTakeonTransferFlag
ORDER BY accountID, inflowType;
