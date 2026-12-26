# TypeScript：satisfies，校验形状但保留推断

```ts
type Color = "red" | "green" | "blue";
type Palette = Record<Color, string | [number, number, number]>;

// 用 satisfies：既检查符合 Palette，又保留每个值的具体类型
const palette = {
  red: [255, 0, 0],
  green: "#00ff00",
  blue: [0, 0, 255],
} satisfies Palette;

palette.red.map((n) => n * 2); // OK，red 被推断为 number[]
palette.green.toUpperCase();   // OK，green 被推断为 string
```

- 直接标注 `: Palette` 会把每个值拓宽成 `string | number[]`，用的时候还得做类型收窄。
- `satisfies` 只做检查不拓宽，写错键名/值类型照样报错，但推断出的精确类型保留下来。
- 配置对象、路由表这类"形状要校验、值要精确"的场景最适合。
