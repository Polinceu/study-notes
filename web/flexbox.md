# CSS：Flexbox，一维布局的主力

```css
.container {
  display: flex;
  justify-content: space-between; /* 主轴：两端对齐，中间均分 */
  align-items: center;            /* 交叉轴：垂直居中 */
  gap: 16px;                      /* 子项间距，不用再写 margin */
}
.item {
  flex: 1; /* 占满剩余空间，多个 flex:1 就等分 */
}
```

- 主轴方向由 `flex-direction` 决定（默认 row 横排），justify 管主轴、align 管交叉轴，记反了调半天。
- 垂直水平居中三件套：`display:flex; justify-content:center; align-items:center;`。
- 子项默认不换行会被压缩，`flex-wrap: wrap` 允许折行；`flex-shrink: 0` 禁止某个子项被压。
- 一维排布用 Flex，二维网格用 Grid，两者经常嵌套混用。
