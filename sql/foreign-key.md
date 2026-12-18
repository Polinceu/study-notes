# SQL：外键，让数据库帮你守住引用完整性

```sql
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
        ON DELETE CASCADE
);
```

- 有了外键，插入不存在的 user_id 会被数据库拒绝，不会产生孤儿订单。
- `ON DELETE` 决定删父行时怎么办：`CASCADE` 连子行一起删，`SET NULL` 置空，`RESTRICT`（默认）直接禁止删。
- SQLite 默认不启用外键检查，要执行 `PRAGMA foreign_keys = ON;` 才生效。
- 外键列记得建索引，否则删父行时全表扫描子表。
