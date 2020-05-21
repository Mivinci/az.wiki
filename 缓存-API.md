有些计算量大但实时性要求不高的接口可以添加 cache 中间件，将计算结果放到缓存中，缓存时间内的请求将直接从缓存中拿到之前计算的数据

```go
package main

import (
    "log"
    "time"

    "github.com/mivinci/abc"
    "github.com/mivinci/abc/middlewares/cache"
)

func main() {
    e := abc.New()
    store := cache.New(time.Minute)
    e.GET("/cache", store.ServeHTTP, func(c abc.Context) {
        c.Store.Set(cache.KeyCtx, "XJJ from cache")
    })
    e.Start(":8000")
}
```
这样，在一次计算后的 1 小时内的请求都将从缓存中直接获取数据。