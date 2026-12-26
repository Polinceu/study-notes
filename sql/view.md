# SQL：VIEW，把常用查询存成虚拟表

```sql
CREATE VIEW active_users AS
SELECT id, name, email
FROM users
WHERE status = 'active' AND deleted_at IS NULL;

SELECT * FROM active_users WHERE name LIKE 'a%';

CREATE OR REPLACE VIEW active_users AS
SELECT id, name FROM users WHERE status = 'active';

DROP VIEW active_users;
```

- 视图不存数据，每次查询都现算底层表；要缓存结果用物化视图（PostgreSQL 支持）。
- 适合封装复杂 JOIN、给不同角色暴露不同列。
- 简单视图可以 INSERT/UPDATE，带聚合和 JOIN 的一般不行。
