# Go：接口是隐式实现的，不用声明

```go
package main

import "fmt"

type Speaker interface {
    Speak() string
}

type Dog struct{}

func (Dog) Speak() string { return "汪" }

func Say(s Speaker) {
    fmt.Println(s.Speak())
}

func main() {
    Say(Dog{}) // Dog 没写 implements，但它满足接口，直接能用
}
```

- Go 的接口是"鸭子类型"：方法齐了就算实现，不用写声明。
- 接口值存的是（类型，值）一对，空接口 `any` 能装任何东西。
- 接口越小越好：`io.Reader` 只有一个方法，全世界都在用。
- 类型断言：`v, ok := s.(Dog)`，ok 判断别漏了。
