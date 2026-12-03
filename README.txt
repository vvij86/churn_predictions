%sql
WITH old_data AS (
    SELECT as_of_date, COUNT(*) AS old_count
    FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features
    VERSION AS OF 174
    GROUP BY as_of_date
),
new_data AS (
    SELECT as_of_date, COUNT(*) AS new_count
    FROM mer_wealth_dev.mer_wealth_mra_mlops.member_retention_features
    GROUP BY as_of_date
)
SELECT
    COALESCE(o.as_of_date, n.as_of_date) AS as_of_date,
    o.old_count,
    n.new_count,
    n.new_count - o.old_count AS difference,
    CASE
        WHEN o.old_count = n.new_count THEN 'PASS'
        ELSE 'REVIEW'
    END AS validation_status
FROM old_data o
FULL OUTER JOIN new_data n
    ON o.as_of_date = n.as_of_date
ORDER BY as_of_date;
