# Python：re 正则，最常用的四个函数

```python
import re

text = "电话：138-0000-1111，邮箱 a@b.com"

# 找第一个
print(re.search(r"\d{3}-\d{4}-\d{4}", text).group())  # 138-0000-1111

# 找全部
print(re.findall(r"\w+@\w+\.\w+", text))  # ['a@b.com']

# 分组提取
m = re.match(r"(\d+)-(\d+)", "138-0000")
print(m.group(1), m.group(2))  # 138 0000

# 替换
print(re.sub(r"\d", "*", "a1b2"))  # a*b*
```

- `match` 只从开头匹配，`search` 全文找第一个。
- `\d` 是数字，`\w` 是字母数字下划线，`\s` 是空白。
- 正则写在 `r"..."` 原始字符串里，省得反斜杠转义两次。
