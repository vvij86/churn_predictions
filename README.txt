DECLARE @AsOfDate DATE = '2025-05-31';

SELECT
    accountID,
    COUNT(*) AS partial_rollover_count_12m,
    SUM(CAST(paymentAmount AS DECIMAL(18,2)))
        AS partial_rollover_amount_12m
FROM edge.accountRolloverPayment
WHERE accountID IN (
    22929900,
    22995597,
    22736873,
    22563073,
    22147651
)
AND processedDate > DATEADD(MONTH, -12, @AsOfDate)
AND processedDate <= @AsOfDate
AND partialWithdrawalFlag = 1
AND paymentCategory = 'External Rollover'
AND internalTransferFlag = 0
GROUP BY accountID
ORDER BY accountID;
