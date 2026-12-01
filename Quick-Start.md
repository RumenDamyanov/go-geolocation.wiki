# ⚡ Quick Start

```go
loc := geolocation.FromRequest(r)
info := geolocation.GetGeoInfo(r)

fmt.Println(loc.IP, loc.Country)
fmt.Println(info.Browser, info.OS, info.Device, info.PreferredLanguage)
```

`Location` has `IP` and `Country`. `GeoInfo` adds the preferred language, the language list, the browser, the operating system, the device, and the screen size from `X-Screen-Width` and `X-Screen-Height`.

See [Headers](Headers) for the header names.
