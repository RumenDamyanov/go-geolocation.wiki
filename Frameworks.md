# 🧩 Frameworks

The core package also has `HTTPMiddleware` and `FromContext` for `net/http`. The Gin, Echo, and Fiber adapters expose `Middleware` and `FromContext`.

```go
import ginadapter "go.rumenx.com/geolocation/adapters/gin"

r.Use(ginadapter.Middleware())
```

The middleware stores the `Location` from Cloudflare headers. Read the browser and language with `ParseClientInfo` and `ParseLanguageInfo` on the request. They are not fields added by the middleware.

Runnable servers are in `examples/nethttp-adapter`, `examples/gin-adapter`, `examples/echo-adapter`, and `examples/fiber-adapter`.
