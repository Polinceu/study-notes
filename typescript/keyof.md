# TypeScript：keyof，拿到对象的所有键名类型

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

type UserKey = keyof User; // "id" | "name" | "email"

// 索引访问类型：取某个键的值类型
type NameType = User["name"]; // string

// 经典用法：类型安全的取属性函数
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const u: User = { id: 1, name: "小明", email: "a@b.c" };
const n = getProp(u, "name"); // n 的类型是 string
// getProp(u, "age"); // 报错：age 不是 User 的键
```

- `keyof T` 把键名变成联合类型，拼错键名在编译期就被拦下。
- `T[K]` 是索引访问类型，配合泛型约束能写出完全类型安全的工具函数。
- 对数组类型用 keyof 会拿到数组方法名等一堆键，一般只对普通对象用。
