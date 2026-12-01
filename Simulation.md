# 🧪 Simulation

`IsLocalDevelopment` is true for localhost, a local IP, or a request that has no Cloudflare country header.

`Simulate` and `SimulateRequest` build an `*http.Request` with fake Cloudflare headers for a country code. `FakeCloudflareHeaders` returns those headers as a map. `GetAvailableCountries` lists the built-in codes. `AddCountryData` adds another code for local simulation.

```go
req := geolocation.Simulate("DE", nil)
loc := geolocation.FromRequest(req)
```

`loc.Country` is `DE` because the fake request carries `CF-IPCountry`. It is not a lookup of a real visitor.
