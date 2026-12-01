# 🗣️ Language

`ParseLanguageInfo` reads `Accept-Language`. `Default` is the first tag. `Supported` is the full list, without the quality weights.

`LoadConfig` reads a `.json`, `.yaml`, or `.yml` file into `Config`. The map is `country_to_language_map`.

```go
cfg, err := geolocation.LoadConfig("config.yaml")
lang := geolocation.GetLanguageForCountry(r, cfg, "CH", []string{"en", "fr", "de"})
```

`ShouldSetLanguage` is true when the named cookie is missing. `SetCookie` writes that cookie. The package does not choose a language by itself inside a framework middleware.
