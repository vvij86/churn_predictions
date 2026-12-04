DECLARE @AsOfDate DATE = '2025-05-31';

DECLARE @FeatureStartDate DATE =
    DATEADD(DAY, 1, DATEADD(MONTH, -12, @AsOfDate));

SELECT
    accountID,
    COUNT(*) AS contribution_count_12m,
    SUM(CAST(inflowAmount AS DECIMAL(18,2)))
        AS contribution_amount_12m
FROM edgeSource.accountMoneyInflow
WHERE accountID IN (
    22929900,
    22995597,
    22736873,
    22563073,
    22147651
)
AND inflowDateReceived BETWEEN
    @FeatureStartDate AND @AsOfDate
AND inflowAmount > 0
AND ISNULL(inflowInternalTransferFlag, 0) = 0
AND ISNULL(inflowRolloverType, '') NOT IN ('I', 'F')
AND inflowDescription IN (
    'Employer',
    'Employer Additional Conts',
    'Voluntary Member Salary Sacrifice',
    'Member Voluntary'
)
GROUP BY accountID
ORDER BY accountID;
