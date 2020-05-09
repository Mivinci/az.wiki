通过 `Bind` 方法将 GET 参数绑定到结构体对应字段上

```go
package main

import "github.com/mivinci/nut"

// User .
type User struct {
    ID int `form:"id" validate:"required,min=1" json:"id"`
}

func handler(c nut.Context) {
    user := new(User)
    if err := c.Bind(user); err != nil {
        return
    }
    c.JSON(user, nil)
}

func main() {
    e := nut.New()
    e.GET("/user", handler)
    e.POST("/user", handler)
    e.Start(":8000")
}
```

validate 支持的属性：
- `required` 用于必要字段，bind 失败后返回 400 状态码
- `default` 字段默认值
- `max` 字段最大值 
- `min` 字段最小值

示例：
```go
type ComplexDefaultStruct struct {
    Int        int     `form:"int" default:"999"`
    String     string  `form:"string" default:"default-string"`
    Bool       bool    `form:"bool" default:"false"`
    Int64Slice []int64 `form:"int64_slice,split" default:"1,2,3,4"`
    Int8Slice  []int8  `form:"int8_slice,split" default:"1,2,3,4"`
}
```