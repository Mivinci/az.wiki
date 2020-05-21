定义了两个路由如下
* GET: /user/:id
* POST: /user/:id

从 `context.Params` 属性拿到对应 URI 参数：

```go
package main

import "github.com/mivinci/abc"

func handler(c nut.Context) {
    id, ok := c.Params["id"]
    if !ok {
        c.AbortWithStatus(400)
        return
    }
    c.String(200, id)
}

func main() {
    e := abc.New()
    e.GET("/user/:id", handler)
    e.POST("/user/:id", handler)
    e.PUT("/user/:id", handler)
    e.Start(":8000")
}
```