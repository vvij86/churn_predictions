DECLARE @AsOfDate DATE = '2025-05-31';

SELECT *
FROM edge.accountRolloverPayment
WHERE accountID IN (
    22929900,
    22995597,
    22736873,
    22563073,
    22147651
)
AND processedDate >= DATEADD(DAY, -89, @AsOfDate)
AND processedDate <= @AsOfDate
AND partialWithdrawalFlag = 1
ORDER BY accountID, processedDate;
