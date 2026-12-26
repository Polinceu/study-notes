# SQL：COALESCE，NULL 时给个兜底值

```sql
-- 昵称为空就显示用户名
SELECT COALESCE(nickname, username, '匿名') AS display_name FROM users;

-- 金额为空按 0 算，避免 SUM 出 NULL
SELECT SUM(COALESCE(amount, 0)) FROM orders;

-- NULLIF：两值相等返回 NULL，常用来防除零
SELECT total / NULLIF(count, 0) FROM stats;
```

- `COALESCE(a, b, c)` 返回第一个非 NULL 的参数，可以串一长串兜底。
- 注意 NULL 参与运算结果都是 NULL：`1 + NULL` 是 NULL，聚合前先 COALESCE 兜底。
- `NULLIF(x, 0)` 在 x=0 时返回 NULL，让除法得到 NULL 而不是报错。
