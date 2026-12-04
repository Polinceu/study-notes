# Git：tag，给版本打标记

```bash
git tag v1.0.0                    # 轻量标签
git tag -a v1.0.0 -m "首个稳定版"  # 附注标签（带作者、时间、说明）
git tag                           # 列出所有标签
git push origin v1.0.0            # 推单个标签
git push origin --tags            # 推全部标签
git checkout v1.0.0               # 切到标签处看代码
git tag -d v1.0.0                 # 删本地标签
```

- 轻量标签就是个指针，附注标签是独立对象，正式发布用附注的。
- `git push` 默认不推标签，必须显式推，很多人第一次都栽在这。
- 语义化版本：`v主.次.补`，修 bug 升补位，加功能升次位，不兼容升主位。
