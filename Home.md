# 🌍 go-geolocation

`go.rumenx.com/geolocation` reads the country and IP from Cloudflare headers and parses the browser, operating system, device, and languages. Build it with Go 1.26.10+ or 1.27.3+.

The PHP package covers the same job. There is no npm package.

> Country comes from `CF-IPCountry`. This module does not look up a city, region, or coordinates. `LookupIP` returns the IP you pass and does not geocode it.

## 📚 Documentation

### 🚀 Getting started
- 📦 **[Installation](Installation)** — The module
- ⚡ **[Quick Start](Quick-Start)** — `FromRequest` and `GetGeoInfo`
- 📨 **[Headers](Headers)** — The fields the package actually reads

### ✨ Features
- 🗣️ **[Language](Language)** — Accept-Language and country mapping
- 🧪 **[Simulation](Simulation)** — Fake Cloudflare headers locally

### 🔌 Integration
- 🧩 **[Frameworks](Frameworks)** — net/http, Gin, Echo, and Fiber

### 🛠️ Project
- 🧪 **[Development](Development)** — `make quality`

## 🔗 Elsewhere
- 💻 [Repository](https://github.com/RumenDamyanov/go-geolocation)
- 📦 [pkg.go.dev](https://pkg.go.dev/go.rumenx.com/geolocation)
- 🐘 [php-geolocation](https://github.com/RumenDamyanov/php-geolocation)
