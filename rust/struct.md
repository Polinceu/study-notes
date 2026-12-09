# Rust：struct + impl，方法和数据放一起

```rust
struct User {
    name: String,
    age: u32,
}

impl User {
    // 关联函数（类似静态方法）：不用实例就能调
    fn new(name: &str, age: u32) -> Self {
        Self { name: name.to_string(), age }
    }

    // 方法：&self 是借用，不拿走所有权
    fn greet(&self) {
        println!("你好，我是 {}，{} 岁", self.name, self.age);
    }

    // 可变方法
    fn birthday(&mut self) {
        self.age += 1;
    }
}

fn main() {
    let mut u = User::new("a", 20);
    u.greet();
    u.birthday();
}
```

- `Self` 是 `User` 的别名，写 `new` 返回值时很方便。
- `&self` 读，`&mut self` 改，`self` 拿走所有权，三种按需选。
- 字段初始化简写：变量名和字段名一样时写 `name` 就行，不用 `name: name`。
