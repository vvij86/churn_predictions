SELECT
    accountId,
    YEAR(callDate) AS call_year,
    MONTH(callDate) AS call_month,
    inquiryDescription,
    COUNT(*) AS record_count
FROM edgeSource.accountEngagementWeb
WHERE callDate IS NOT NULL
  AND inquiryDescription IS NOT NULL
GROUP BY
    accountId,
    YEAR(callDate),
    MONTH(callDate),
    inquiryDescription
HAVING COUNT(*) > 1
ORDER BY record_count DESC;






SELECT COUNT(DISTINCT accountId) AS affected_accounts
FROM (
    SELECT accountId
    FROM edgeSource.accountEngagementWeb
    WHERE callDate IS NOT NULL
      AND inquiryDescription IS NOT NULL
    GROUP BY
        accountId,
        YEAR(callDate),
        MONTH(callDate),
        inquiryDescription
    HAVING COUNT(*) > 1
) t;
