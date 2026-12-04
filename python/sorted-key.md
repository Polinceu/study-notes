# Python：sorted 的 key 参数，排序逻辑一次说清

```python
users = [("a", 25), ("b", 30), ("c", 22)]

# 按年龄排序
print(sorted(users, key=lambda u: u[1]))

# 按字符串长度排，再按字典序
words = ["banana", "fig", "apple"]
print(sorted(words, key=lambda w: (len(w), w)))

# 倒序：reverse=True，别用 key 返回负数这种歪招
print(sorted(users, key=lambda u: u[1], reverse=True))
```

- `key` 返回"用来比较的值"，不是布尔值。
- 多条件排序：key 返回元组，按元组逐项比较。
- `sorted` 不改原列表，`list.sort` 原地改，返回值是 None，别写 `x = x.sort()`。
