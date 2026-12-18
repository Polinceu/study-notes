# SQL：WITH 子句（CTE），把复杂查询拆开写

```sql
WITH big_orders AS (
    SELECT user_id, SUM(amount) AS total
    FROM orders
    GROUP BY user_id
    HAVING SUM(amount) > 1000
)
SELECT u.name, b.total
FROM users u
JOIN big_orders b ON b.user_id = u.id
ORDER BY b.total DESC;
```

- CTE 就是给子查询起个名字，嵌套三层的查询拆成几个 CTE 可读性立刻上来。
- 同一个 CTE 可以被引用多次；多数数据库会把它物化或内联，性能看执行计划。
- `WITH RECURSIVE` 能写递归查询，比如查组织架构树、分类层级。
