# SQL：UNION，把两个查询上下拼起来

```sql
SELECT name, '用户' AS kind FROM users
UNION
SELECT name, '管理员' AS kind FROM admins;

-- UNION ALL 不去重，更快
SELECT city FROM customers
UNION ALL
SELECT city FROM suppliers;
```

- 两边列数必须一致，类型要兼容；列名以第一个查询为准。
- `UNION` 会去重（多一步排序/哈希），不需要去重时用 `UNION ALL` 性能好得多。
- ORDER BY 只能写在最后，对整个合并结果排序。
