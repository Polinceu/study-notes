# JS：展开运算符 ...，复制与合并

```js
// 数组合并
const a = [1, 2];
const b = [...a, 3, 4];  // [1, 2, 3, 4]

// 对象合并（后面的键赢）
const defaults = { timeout: 1000, retries: 3 };
const opts = { ...defaults, timeout: 5000 };

// 浅拷贝
const copy = { ...defaults };
copy.timeout = 1;
console.log(defaults.timeout);  // 1000，没被改

// 函数调用时展开参数
const nums = [1, 2, 3];
console.log(Math.max(...nums));  // 3
```

- 展开是**浅拷贝**：嵌套对象还是引用，改内层会互相影响。
- 对象合并时后面的键覆盖前面的，写配置默认值很常用。
- `Math.max(...nums)` 比 `Math.max.apply(null, nums)` 好读多了。
