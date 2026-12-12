# Задание 1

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

## Выводы

1. Удержание пользователей снижается с увеличением периода наблюдения. Чем больше дней прошло с момента регистрации, тем меньше пользователей продолжают проявлять активность. Наиболее заметное снижение происходит в первые 30 дней. В дальнейшем темпы снижения различаются: в одних когортах активность постепенно сокращается, в других практически полностью прекращается.

2. В мае, июне и октябре 2021 года все показатели удержания равны нулю.

3. На 30-ый день в четырёх когортах (апрель, май, июнь и октябрь 2021 года) показатель равен нулю. В восьми из четырнадцати когорт удержание на 90-й день равно нулю (март-июль 2021 года, октябрь 2021 года, март-апрель 2022 года).

# Задание 2

```sql
WITH user_balance AS (
    SELECT
        u.id,
        COALESCE(SUM(
            CASE
                WHEN t.type_id IN (2, 3, 4, 5, 6, 7, 8, 9, 10, 11,
                                   12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 29)
                THEN COALESCE(t.value, 0)
                ELSE 0
            END
        ), 0) AS credited,
        COALESCE(SUM(
            CASE
                WHEN t.type_id IN (1, 23, 24, 25, 26, 27, 28, 30)
                THEN COALESCE(t.value, 0)
                ELSE 0
            END
        ), 0) AS spent
    FROM users u
    LEFT JOIN transaction t ON t.user_id = u.id
    GROUP BY u.id
)
SELECT
    ROUND(AVG(spent), 2) AS avg_spent_per_user,
    ROUND(AVG(credited), 2) AS avg_credited_per_user,
    ROUND(AVG(credited - spent), 2) AS avg_balance,
    PERCENTILE_CONT(0.5) WITHIN GROUP (
        ORDER BY credited - spent
    ) AS median_balance
FROM user_balance;
```
## Выводы

1. В среднем на одного пользователя приходится 265,41 коина начислений и 27,10 коина списаний. Это показывает, что пользователи в среднем получают больше коинов, чем тратят.

2. Средний баланс пользователя составляет 238,31 коина, а медианный — 56 коинов. Разница между средним и медианным балансом говорит о неравномерном распределении коинов: у части пользователей накоплены большие суммы, которые повышают среднее значение.

# Задание 3

### Часть 1

```sql
WITH
total_users AS (
    SELECT COUNT(*) AS cnt
    FROM users
),
solved_tasks AS (
    SELECT
        user_id,
        COUNT(DISTINCT problem_id) AS tasks_count
    FROM codesubmit
    WHERE is_false = 0
    GROUP BY user_id
),
task_attempts AS (
    SELECT
        user_id,
        problem_id,
        COUNT(*) AS attempts
    FROM codesubmit
    GROUP BY user_id, problem_id
),
task_attempts_per_solved AS (
    SELECT
        AVG(attempts) AS avg_attempts
    FROM task_attempts
    WHERE (user_id, problem_id) IN (
        SELECT user_id, problem_id
        FROM codesubmit
        WHERE is_false = 0
    )
),
user_test_counts AS (
    SELECT
        user_id,
        COUNT(DISTINCT test_id) AS tests_count
    FROM teststart
    GROUP BY user_id
),
test_attempts AS (
    SELECT
        user_id,
        test_id,
        COUNT(*) AS attempts
    FROM teststart
    GROUP BY user_id, test_id
),
active_users AS (
    SELECT user_id FROM solved_tasks
    UNION
    SELECT user_id FROM user_test_counts
)
SELECT
    (SELECT ROUND(AVG(tasks_count), 2) FROM solved_tasks)
        AS avg_solved_tasks_per_user,
    (SELECT ROUND(AVG(tests_count), 2) FROM user_test_counts)
        AS avg_tests_per_user,
    (SELECT ROUND(avg_attempts, 2) FROM task_attempts_per_solved)
        AS avg_attempts_per_solved_task,
    (SELECT ROUND(AVG(attempts), 2) FROM test_attempts)
        AS avg_attempts_per_test,
    (SELECT ROUND(
        COUNT(*) * 100.0 / (SELECT cnt FROM total_users), 2
    ) FROM active_users)
        AS active_users_percent;
```
### Часть 2

```sql
WITH purchases AS (
    SELECT
        user_id,
        type_id
    FROM transaction
    WHERE type_id IN (23, 24, 25, 27)
),
purchase_metrics AS (
    SELECT
        COUNT(DISTINCT user_id) FILTER (WHERE type_id = 23) AS task_buyers,
        COUNT(DISTINCT user_id) FILTER (WHERE type_id = 27) AS test_buyers,
        COUNT(DISTINCT user_id) FILTER (WHERE type_id = 24) AS hint_buyers,
        COUNT(DISTINCT user_id) FILTER (WHERE type_id = 25) AS solution_buyers,
        COUNT(*) AS total_openings,
        COUNT(DISTINCT user_id) AS buyers_total
    FROM purchases
),
transaction_metrics AS (
    SELECT COUNT(DISTINCT user_id) AS users_with_transactions
    FROM transaction
)
SELECT
    pm.task_buyers,
    pm.test_buyers,
    pm.hint_buyers,
    pm.solution_buyers,
    pm.total_openings,
    pm.buyers_total,
    tm.users_with_transactions
FROM purchase_metrics pm
CROSS JOIN transaction_metrics tm;
```
