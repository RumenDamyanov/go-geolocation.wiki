# Local Development Simulation

When developing locally, Cloudflare headers are not available. The go-geolocation module provides comprehensive simulation capabilities to test your application with realistic geolocation data without requiring a production environment.

## Overview

The simulation system provides:

- **8 Built-in Countries**: US, CA, GB, DE, FR, JP, AU, BR
- **Realistic IP Ranges**: Each country has authentic IP address ranges
- **Authentic User Agents**: Real browser user agent strings
- **Automatic Detection**: Recognizes local development environments
- **Customizable Options**: Override any simulation parameter

## Auto-Detection

The module automatically detects when you're in a local development environment:

```go
func handler(w http.ResponseWriter, r *http.Request) {
    if geolocation.IsLocalDevelopment(r) {
        fmt.Println("🚧 Running in local development mode")
        // Simulation features are available
    } else {
        fmt.Println("🌍 Running in production with real Cloudflare data")
    }
}
```

### Detection Criteria

Local development is detected when:

- Request comes from localhost (127.0.0.1, ::1)
- Request comes from private IP ranges (192.168.x.x, 10.x.x.x, 172.16-31.x.x)
- Cloudflare headers (CF-IPCountry, CF-Connecting-IP) are missing
- Request origin is "localhost" or contains "localhost"

## Basic Simulation

### Random Country Simulation

Generate a random country for testing:

```go
func testHandler(w http.ResponseWriter, r *http.Request) {
    // Get a random country
    country := geolocation.RandomCountry()
    fmt.Printf("Testing with country: %s\n", country)

    // Create simulated request
    simulatedReq := geolocation.Simulate(country, nil)

    // Extract geolocation data as normal
    location := geolocation.FromRequest(simulatedReq)
    clientInfo := geolocation.ParseClientInfo(simulatedReq)

    fmt.Fprintf(w, "Simulated Location: %s\n", location.Country)
    fmt.Fprintf(w, "Simulated IP: %s\n", location.IP)
    fmt.Fprintf(w, "Simulated Browser: %s\n", clientInfo.BrowserName)
}
```

### Specific Country Simulation

Test with a specific country:

```go
func germanUserHandler(w http.ResponseWriter, r *http.Request) {
    // Simulate a German user
    germanReq := geolocation.Simulate("DE", nil)

    location := geolocation.FromRequest(germanReq)
    clientInfo := geolocation.ParseClientInfo(germanReq)

    fmt.Fprintf(w, "German User Simulation:\n")
    fmt.Fprintf(w, "Country: %s\n", location.Country)
    fmt.Fprintf(w, "IP: %s (German IP range)\n", location.IP)
    fmt.Fprintf(w, "Browser: %s\n", clientInfo.BrowserName)
}
```

## Advanced Simulation Options

### Custom Simulation Parameters

Override specific simulation parameters:

```go
func customSimulationHandler(w http.ResponseWriter, r *http.Request) {
    // Custom simulation options
    options := &geolocation.SimulationOptions{
        UserAgent: "Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X) AppleWebKit/605.1.15",
        Languages: []string{"ja", "en-US"},
        IP:        "203.0.113.42", // Custom IP
    }

    // Simulate Japanese user with custom settings
    japaneseReq := geolocation.Simulate("JP", options)

    location := geolocation.FromRequest(japaneseReq)
    clientInfo := geolocation.ParseClientInfo(japaneseReq)
    langInfo := geolocation.ParseLanguageInfo(japaneseReq)

    fmt.Fprintf(w, "Custom Japanese User:\n")
    fmt.Fprintf(w, "Country: %s\n", location.Country)
    fmt.Fprintf(w, "IP: %s\n", location.IP)
    fmt.Fprintf(w, "Device: %s\n", clientInfo.Device) // Will show "Mobile" due to iPhone user agent
    fmt.Fprintf(w, "Languages: %v\n", langInfo.Supported)
}
```

### Mobile Device Simulation

Test mobile-specific functionality:

```go
func mobileSimulationHandler(w http.ResponseWriter, r *http.Request) {
    // Simulate mobile users from different countries
    countries := []string{"US", "GB", "DE", "JP"}

    for _, country := range countries {
        options := &geolocation.SimulationOptions{
            UserAgent: "Mozilla/5.0 (Linux; Android 12; SM-G991B) AppleWebKit/537.36",
            Languages: getLanguagesForCountry(country),
        }

        mobileReq := geolocation.Simulate(country, options)
        clientInfo := geolocation.ParseClientInfo(mobileReq)

        fmt.Fprintf(w, "%s Mobile User: %s device\n", country, clientInfo.Device)
    }
}

func getLanguagesForCountry(country string) []string {
    languages := map[string][]string{
        "US": {"en-US", "en"},
        "GB": {"en-GB", "en"},
        "DE": {"de-DE", "de", "en"},
        "JP": {"ja-JP", "ja", "en"},
    }
    return languages[country]
}
```

## Testing Different Scenarios

### E-commerce Testing

Test geo-specific pricing and shipping:

```go
func ecommerceTestHandler(w http.ResponseWriter, r *http.Request) {
    testCountries := []string{"US", "CA", "GB", "DE", "AU"}

    fmt.Fprintf(w, "E-commerce Geolocation Testing:\n\n")

    for _, country := range testCountries {
        req := geolocation.Simulate(country, nil)
        location := geolocation.FromRequest(req)

        // Simulate your business logic
        currency := getCurrencyForCountry(country)
        shippingZone := getShippingZone(country)
        taxRate := getTaxRate(country)

        fmt.Fprintf(w, "Country: %s\n", country)
        fmt.Fprintf(w, "  IP: %s\n", location.IP)
        fmt.Fprintf(w, "  Currency: %s\n", currency)
        fmt.Fprintf(w, "  Shipping Zone: %s\n", shippingZone)
        fmt.Fprintf(w, "  Tax Rate: %.2f%%\n\n", taxRate)
    }
}

func getCurrencyForCountry(country string) string {
    currencies := map[string]string{
        "US": "USD", "CA": "CAD", "GB": "GBP",
        "DE": "EUR", "AU": "AUD",
    }
    return currencies[country]
}

func getShippingZone(country string) string {
    zones := map[string]string{
        "US": "Domestic", "CA": "North America",
        "GB": "Europe", "DE": "Europe", "AU": "Asia-Pacific",
    }
    return zones[country]
}

func getTaxRate(country string) float64 {
    rates := map[string]float64{
        "US": 8.5, "CA": 13.0, "GB": 20.0,
        "DE": 19.0, "AU": 10.0,
    }
    return rates[country]
}
```

### Multi-language Website Testing

Test language negotiation for international sites:

```go
func multilangTestHandler(w http.ResponseWriter, r *http.Request) {
    // Available site languages
    availableLanguages := []string{"en", "fr", "de", "es", "ja"}

    // Test configuration
    config := &geolocation.Config{
        DefaultLanguage: "en",
        CountryToLanguageMap: map[string][]string{
            "CA": {"en", "fr"},
            "CH": {"de", "fr", "it"},
            "BE": {"nl", "fr", "de"},
        },
    }

    testCountries := []string{"US", "CA", "CH", "DE", "FR", "JP"}

    fmt.Fprintf(w, "Multi-language Website Testing:\n\n")

    for _, country := range testCountries {
        // Simulate user with country-appropriate languages
        options := &geolocation.SimulationOptions{
            Languages: getTypicalLanguagesForCountry(country),
        }

        req := geolocation.Simulate(country, options)

        // Test language negotiation
        bestLanguage := geolocation.GetLanguageForCountry(req, config, country, availableLanguages)
        langInfo := geolocation.ParseLanguageInfo(req)

        fmt.Fprintf(w, "Country: %s\n", country)
        fmt.Fprintf(w, "  Browser Languages: %v\n", langInfo.Supported)
        fmt.Fprintf(w, "  Selected Language: %s\n", bestLanguage)
        fmt.Fprintf(w, "  Reason: %s\n\n", getLanguageSelectionReason(country, bestLanguage))
    }
}

func getTypicalLanguagesForCountry(country string) []string {
    typical := map[string][]string{
        "US": {"en-US", "en"},
        "CA": {"en-CA", "fr-CA", "en"},
        "CH": {"de-CH", "fr-CH", "it-CH", "en"},
        "DE": {"de-DE", "de", "en"},
        "FR": {"fr-FR", "fr", "en"},
        "JP": {"ja-JP", "ja", "en"},
    }
    return typical[country]
}

func getLanguageSelectionReason(country, language string) string {
    reasons := map[string]map[string]string{
        "US": {"en": "Default country language"},
        "CA": {"en": "Primary country language", "fr": "Secondary country language"},
        "CH": {"de": "Primary country language", "fr": "Secondary country language"},
        "DE": {"de": "Browser and country match"},
        "FR": {"fr": "Browser and country match", "en": "Fallback language"},
        "JP": {"ja": "Browser and country match", "en": "Fallback language"},
    }
    return reasons[country][language]
}
```

## Available Countries

### Built-in Country Data

```go
func showAvailableCountriesHandler(w http.ResponseWriter, r *http.Request) {
    countries := geolocation.GetAvailableCountries()

    fmt.Fprintf(w, "Available Countries for Simulation:\n\n")

    for _, country := range countries {
        req := geolocation.Simulate(country, nil)
        location := geolocation.FromRequest(req)
        clientInfo := geolocation.ParseClientInfo(req)

        fmt.Fprintf(w, "🌍 %s:\n", country)
        fmt.Fprintf(w, "  Sample IP: %s\n", location.IP)
        fmt.Fprintf(w, "  Sample Browser: %s\n", clientInfo.BrowserName)
        fmt.Fprintf(w, "  Sample OS: %s\n", clientInfo.OS)
        fmt.Fprintf(w, "\n")
    }
}
```

The built-in countries are:

- **US** (United States) - IPs: 192.0.2.x range
- **CA** (Canada) - IPs: 198.51.100.x range
- **GB** (United Kingdom) - IPs: 203.0.113.x range
- **DE** (Germany) - IPs: 192.168.1.x range
- **FR** (France) - IPs: 10.0.0.x range
- **JP** (Japan) - IPs: 172.16.0.x range
- **AU** (Australia) - IPs: 192.168.100.x range
- **BR** (Brazil) - IPs: 10.1.0.x range

## Integration with Testing

### Unit Testing

Use simulation in your unit tests:

```go
func TestGeolocationFeatures(t *testing.T) {
    testCases := []struct {
        country  string
        expected string
    }{
        {"US", "USD"},
        {"GB", "GBP"},
        {"DE", "EUR"},
        {"JP", "JPY"},
    }

    for _, tc := range testCases {
        t.Run(tc.country, func(t *testing.T) {
            // Simulate request from specific country
            req := geolocation.Simulate(tc.country, nil)

            // Test your geolocation-dependent logic
            currency := determineCurrency(req)

            if currency != tc.expected {
                t.Errorf("Expected currency %s for %s, got %s",
                    tc.expected, tc.country, currency)
            }
        })
    }
}

func determineCurrency(r *http.Request) string {
    location := geolocation.FromRequest(r)
    // Your business logic here
    currencies := map[string]string{
        "US": "USD", "GB": "GBP", "DE": "EUR", "JP": "JPY",
    }
    return currencies[location.Country]
}
```

### HTTP Testing

Test HTTP handlers with simulated requests:

```go
func TestGeoHandler(t *testing.T) {
    handler := http.HandlerFunc(yourGeoHandler)

    testCountries := []string{"US", "DE", "JP"}

    for _, country := range testCountries {
        // Create simulated request
        simulatedReq := geolocation.Simulate(country, nil)

        // Convert to HTTP test request
        req := httptest.NewRequest("GET", "/geo", nil)

        // Copy simulation headers
        for key, values := range simulatedReq.Header {
            for _, value := range values {
                req.Header.Add(key, value)
            }
        }

        // Test the handler
        rr := httptest.NewRecorder()
        handler.ServeHTTP(rr, req)

        // Verify response
        if status := rr.Code; status != http.StatusOK {
            t.Errorf("Handler returned wrong status code: got %v want %v",
                status, http.StatusOK)
        }

        // Verify country-specific logic
        body := rr.Body.String()
        if !strings.Contains(body, country) {
            t.Errorf("Response should contain country %s", country)
        }
    }
}
```

## Production Transition

### Environment-Aware Code

Write code that works in both development and production:

```go
func smartGeoHandler(w http.ResponseWriter, r *http.Request) {
    var location *geolocation.Location
    var source string

    if geolocation.IsLocalDevelopment(r) {
        // Development: Use simulation
        country := geolocation.RandomCountry()
        simulatedReq := geolocation.Simulate(country, nil)
        location = geolocation.FromRequest(simulatedReq)
        source = fmt.Sprintf("Simulated (%s)", country)
    } else {
        // Production: Use real Cloudflare data
        location = geolocation.FromRequest(r)
        source = "Cloudflare"
    }

    fmt.Fprintf(w, "Location: %s (Source: %s)\n", location.Country, source)
}
```

### Configuration-Based Simulation

Use environment variables to control simulation:

```go
func configuredHandler(w http.ResponseWriter, r *http.Request) {
    var location *geolocation.Location

    // Check for forced simulation via environment
    if simCountry := os.Getenv("GEO_SIMULATE_COUNTRY"); simCountry != "" {
        simulatedReq := geolocation.Simulate(simCountry, nil)
        location = geolocation.FromRequest(simulatedReq)
    } else if geolocation.IsLocalDevelopment(r) {
        // Auto-detect development
        simulatedReq := geolocation.Simulate("US", nil) // Default to US
        location = geolocation.FromRequest(simulatedReq)
    } else {
        // Production mode
        location = geolocation.FromRequest(r)
    }

    fmt.Fprintf(w, "Country: %s\n", location.Country)
}
```

## Best Practices

1. **Always Test Multiple Countries**: Don't just test with your local country
2. **Test Mobile and Desktop**: Use different user agents for comprehensive testing
3. **Verify Language Logic**: Test multi-language scenarios thoroughly
4. **Use Random Testing**: Incorporate `RandomCountry()` for broader test coverage
5. **Environment Awareness**: Write code that gracefully handles both development and production

## Next Steps

- [Language Negotiation](language-negotiation) - Advanced multi-language support
- [Client Detection](client-detection) - Browser, OS, and device detection
- [Production Setup](production) - Deploying with real Cloudflare data
- [API Reference](api-reference) - Complete function documentation
