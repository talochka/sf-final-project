# Задание 1

SQL-запрос для расчёта retention:

```sql
WITH user_activity AS (
    SELECT
        u.id AS user_id,
        DATE_TRUNC('month', u.date_joined) AS cohort_month,
        MAX(e.entry_at::date - u.date_joined::date)
            FILTER (WHERE e.entry_at >= u.date_joined)
            AS max_days
    FROM users u
    LEFT JOIN userentry e
        ON u.id = e.user_id
    GROUP BY
        u.id,
        DATE_TRUNC('month', u.date_joined)
)
SELECT
    cohort_month,

    ROUND(100.0 * COUNT(*) FILTER (WHERE max_days >= 0) / COUNT(*), 2) AS retention_0,
    ROUND(100.0 * COUNT(*) FILTER (WHERE max_days >= 1) / COUNT(*), 2) AS retention_1,
    ROUND(100.0 * COUNT(*) FILTER (WHERE max_days >= 3) / COUNT(*), 2) AS retention_3,
    ROUND(100.0 * COUNT(*) FILTER (WHERE max_days >= 7) / COUNT(*), 2) AS retention_7,
    ROUND(100.0 * COUNT(*) FILTER (WHERE max_days >= 14) / COUNT(*), 2) AS retention_14,
    ROUND(100.0 * COUNT(*) FILTER (WHERE max_days >= 30) / COUNT(*), 2) AS retention_30,
    ROUND(100.0 * COUNT(*) FILTER (WHERE max_days >= 60) / COUNT(*), 2) AS retention_60,
    ROUND(100.0 * COUNT(*) FILTER (WHERE max_days >= 90) / COUNT(*), 2) AS retention_90

FROM user_activity
GROUP BY cohort_month
ORDER BY cohort_month;
```
