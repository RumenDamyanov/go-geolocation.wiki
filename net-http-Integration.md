# net/http Integration

Complete guide for integrating go-geolocation with Go's standard library net/http package. This covers everything from basic usage to advanced patterns for building geolocation-aware web applications.

## Overview

The net/http integration provides:

- **Simple Handler Functions**: Easy integration with existing handlers
- **Custom Middleware**: Attach geolocation data to request context
- **Response Optimization**: Serve location-appropriate content
- **Development Support**: Local simulation for testing
- **Production Ready**: Cloudflare integration for production environments

## Basic Integration

### Simple Handler

Add geolocation to any existing HTTP handler:

```go
package main

import (
    "fmt"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

func geoHandler(w http.ResponseWriter, r *http.Request) {
    // Extract geolocation information
    location := geolocation.FromRequest(r)

    fmt.Fprintf(w, "Hello from %s!\n", location.Country)
    fmt.Fprintf(w, "Your IP: %s\n", location.IP)
}

func main() {
    http.HandleFunc("/", geoHandler)
    http.ListenAndServe(":8080", nil)
}
```

### Complete Information Handler

Get comprehensive user information:

```go
func completeInfoHandler(w http.ResponseWriter, r *http.Request) {
    // Get all available information
    location := geolocation.FromRequest(r)
    clientInfo := geolocation.ParseClientInfo(r)
    languageInfo := geolocation.ParseLanguageInfo(r)

    // Set appropriate content type
    w.Header().Set("Content-Type", "text/plain; charset=utf-8")

    fmt.Fprintf(w, "=== User Information ===\n")
    fmt.Fprintf(w, "Country: %s\n", location.Country)
    fmt.Fprintf(w, "IP: %s\n", location.IP)
    fmt.Fprintf(w, "Browser: %s %s\n", clientInfo.BrowserName, clientInfo.BrowserVersion)
    fmt.Fprintf(w, "OS: %s\n", clientInfo.OS)
    fmt.Fprintf(w, "Device: %s\n", clientInfo.Device)
    fmt.Fprintf(w, "Languages: %v\n", languageInfo.Supported)
    fmt.Fprintf(w, "Preferred: %s\n", languageInfo.Default)
}
```

## Custom Middleware

### Basic Middleware

Create middleware to attach geolocation data to request context:

```go
package main

import (
    "context"
    "fmt"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

// Context keys for storing geolocation data
type contextKey string

const (
    LocationKey    contextKey = "location"
    ClientInfoKey  contextKey = "clientInfo"
    LanguageKey    contextKey = "language"
)

// GeolocationMiddleware adds geolocation data to request context
func GeolocationMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Extract geolocation information
        location := geolocation.FromRequest(r)
        clientInfo := geolocation.ParseClientInfo(r)
        languageInfo := geolocation.ParseLanguageInfo(r)

        // Add to context
        ctx := context.WithValue(r.Context(), LocationKey, location)
        ctx = context.WithValue(ctx, ClientInfoKey, clientInfo)
        ctx = context.WithValue(ctx, LanguageKey, languageInfo)

        // Continue with updated context
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Helper functions to extract from context
func GetLocationFromContext(ctx context.Context) *geolocation.Location {
    if loc, ok := ctx.Value(LocationKey).(*geolocation.Location); ok {
        return loc
    }
    return &geolocation.Location{}
}

func GetClientInfoFromContext(ctx context.Context) *geolocation.ClientInfo {
    if info, ok := ctx.Value(ClientInfoKey).(*geolocation.ClientInfo); ok {
        return info
    }
    return &geolocation.ClientInfo{}
}

func GetLanguageFromContext(ctx context.Context) *geolocation.LanguageInfo {
    if lang, ok := ctx.Value(LanguageKey).(*geolocation.LanguageInfo); ok {
        return lang
    }
    return &geolocation.LanguageInfo{}
}

// Example handler using context data
func contextHandler(w http.ResponseWriter, r *http.Request) {
    location := GetLocationFromContext(r.Context())
    clientInfo := GetClientInfoFromContext(r.Context())

    fmt.Fprintf(w, "Context Data:\n")
    fmt.Fprintf(w, "Country: %s\n", location.Country)
    fmt.Fprintf(w, "Device: %s\n", clientInfo.Device)
}

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/", contextHandler)

    // Wrap with geolocation middleware
    handler := GeolocationMiddleware(mux)

    fmt.Println("Server starting on :8080")
    http.ListenAndServe(":8080", handler)
}
```

### Advanced Middleware with Configuration

More sophisticated middleware with configuration options:

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "net/http"
    "time"
    "github.com/rumendamyanov/go-geolocation"
)

// MiddlewareConfig holds configuration for the geolocation middleware
type MiddlewareConfig struct {
    EnableClientInfo    bool
    EnableLanguageInfo  bool
    EnableSimulation    bool
    DefaultCountry      string
    CacheTimeout        time.Duration
    SkipPaths          []string
}

// DefaultConfig returns sensible defaults
func DefaultConfig() MiddlewareConfig {
    return MiddlewareConfig{
        EnableClientInfo:   true,
        EnableLanguageInfo: true,
        EnableSimulation:   true,
        DefaultCountry:     "US",
        CacheTimeout:       time.Minute * 5,
        SkipPaths:         []string{"/health", "/metrics", "/favicon.ico"},
    }
}

// GeolocationData holds all geolocation information
type GeolocationData struct {
    Location     *geolocation.Location     `json:"location,omitempty"`
    ClientInfo   *geolocation.ClientInfo   `json:"client_info,omitempty"`
    LanguageInfo *geolocation.LanguageInfo `json:"language_info,omitempty"`
    IsSimulated  bool                      `json:"is_simulated"`
    Timestamp    time.Time                 `json:"timestamp"`
}

const GeoDataKey contextKey = "geoData"

// NewGeolocationMiddleware creates a new geolocation middleware with config
func NewGeolocationMiddleware(config MiddlewareConfig) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Skip processing for configured paths
            for _, path := range config.SkipPaths {
                if r.URL.Path == path {
                    next.ServeHTTP(w, r)
                    return
                }
            }

            // Create geolocation data
            geoData := &GeolocationData{
                Timestamp: time.Now(),
            }

            // Handle simulation in development
            if config.EnableSimulation && geolocation.IsLocalDevelopment(r) {
                simulatedReq := geolocation.Simulate(config.DefaultCountry, nil)
                r = simulatedReq
                geoData.IsSimulated = true
            }

            // Extract location information
            geoData.Location = geolocation.FromRequest(r)

            // Extract client information if enabled
            if config.EnableClientInfo {
                geoData.ClientInfo = geolocation.ParseClientInfo(r)
            }

            // Extract language information if enabled
            if config.EnableLanguageInfo {
                geoData.LanguageInfo = geolocation.ParseLanguageInfo(r)
            }

            // Add to context
            ctx := context.WithValue(r.Context(), GeoDataKey, geoData)

            // Continue with updated context
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}

// GetGeoData extracts geolocation data from context
func GetGeoData(ctx context.Context) *GeolocationData {
    if data, ok := ctx.Value(GeoDataKey).(*GeolocationData); ok {
        return data
    }
    return &GeolocationData{}
}

// Example handlers using the advanced middleware
func advancedHandler(w http.ResponseWriter, r *http.Request) {
    geoData := GetGeoData(r.Context())

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(geoData)
}

func countrySpecificHandler(w http.ResponseWriter, r *http.Request) {
    geoData := GetGeoData(r.Context())

    switch geoData.Location.Country {
    case "US":
        fmt.Fprintf(w, "🇺🇸 Welcome to our US site!")
    case "CA":
        fmt.Fprintf(w, "🇨🇦 Welcome to our Canadian site!")
    case "GB":
        fmt.Fprintf(w, "🇬🇧 Welcome to our UK site!")
    case "DE":
        fmt.Fprintf(w, "🇩🇪 Willkommen auf unserer deutschen Website!")
    default:
        fmt.Fprintf(w, "🌍 Welcome to our international site!")
    }

    if geoData.IsSimulated {
        fmt.Fprintf(w, "\n(Simulated for development)")
    }
}

func main() {
    config := DefaultConfig()
    middleware := NewGeolocationMiddleware(config)

    mux := http.NewServeMux()
    mux.HandleFunc("/", advancedHandler)
    mux.HandleFunc("/welcome", countrySpecificHandler)

    handler := middleware(mux)

    fmt.Println("Advanced server starting on :8080")
    http.ListenAndServe(":8080", handler)
}
```

## Content Localization

### Language-Based Content Serving

Serve content based on user's language preferences:

```go
package main

import (
    "fmt"
    "net/http"
    "path/filepath"
    "github.com/rumendamyanov/go-geolocation"
)

// ContentLocalizer handles localized content serving
type ContentLocalizer struct {
    DefaultLanguage string
    ContentPath     string
    SupportedLangs  []string
}

func NewContentLocalizer() *ContentLocalizer {
    return &ContentLocalizer{
        DefaultLanguage: "en",
        ContentPath:     "./content",
        SupportedLangs:  []string{"en", "fr", "de", "es", "ja"},
    }
}

func (cl *ContentLocalizer) ServeLocalizedContent(w http.ResponseWriter, r *http.Request) {
    // Get user's preferred language
    langInfo := geolocation.ParseLanguageInfo(r)
    location := geolocation.FromRequest(r)

    // Determine best language
    bestLang := cl.getBestLanguage(langInfo.Supported, location.Country)

    // Get content file path
    requestedFile := r.URL.Path
    if requestedFile == "/" {
        requestedFile = "/index.html"
    }

    localizedFile := filepath.Join(cl.ContentPath, bestLang, requestedFile)

    // Try to serve localized content
    http.ServeFile(w, r, localizedFile)
}

func (cl *ContentLocalizer) getBestLanguage(userLangs []string, country string) string {
    // First, try to match user's preferred languages with supported languages
    for _, userLang := range userLangs {
        for _, supported := range cl.SupportedLangs {
            if userLang == supported ||
               (len(userLang) >= 2 && userLang[:2] == supported) {
                return supported
            }
        }
    }

    // Fall back to country-based language selection
    countryLangs := map[string]string{
        "FR": "fr",
        "DE": "de",
        "ES": "es",
        "JP": "ja",
    }

    if lang, exists := countryLangs[country]; exists {
        for _, supported := range cl.SupportedLangs {
            if lang == supported {
                return supported
            }
        }
    }

    return cl.DefaultLanguage
}

func main() {
    localizer := NewContentLocalizer()

    http.HandleFunc("/", localizer.ServeLocalizedContent)

    fmt.Println("Localized content server starting on :8080")
    http.ListenAndServe(":8080", nil)
}
```

### Geographic Content Delivery

Serve different content based on user's country:

```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

// Product represents a product with geo-specific information
type Product struct {
    ID          int                    `json:"id"`
    Name        string                 `json:"name"`
    Price       map[string]float64     `json:"price"`        // currency -> price
    Available   map[string]bool        `json:"available"`    // country -> availability
    Shipping    map[string]string      `json:"shipping"`     // country -> shipping info
    Restrictions map[string][]string   `json:"restrictions"` // country -> restrictions
}

func geoProductHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    // Sample product data
    product := Product{
        ID:   1,
        Name: "Premium Software License",
        Price: map[string]float64{
            "USD": 99.99,
            "EUR": 89.99,
            "GBP": 79.99,
            "CAD": 129.99,
        },
        Available: map[string]bool{
            "US": true, "CA": true, "GB": true, "DE": true,
            "FR": true, "AU": true, "JP": false, "CN": false,
        },
        Shipping: map[string]string{
            "US": "Free shipping",
            "CA": "Free shipping over $100 CAD",
            "GB": "£5 shipping fee",
            "DE": "€7 shipping fee",
            "FR": "€7 shipping fee",
            "AU": "Digital delivery only",
        },
        Restrictions: map[string][]string{
            "DE": {"GDPR compliance required", "VAT included"},
            "FR": {"VAT included", "14-day return policy"},
            "GB": {"VAT may apply", "Post-Brexit regulations"},
        },
    }

    // Customize product for user's country
    response := customizeProductForCountry(product, location.Country)

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}

type CountrySpecificProduct struct {
    Product
    UserCountry    string   `json:"user_country"`
    Currency       string   `json:"currency"`
    LocalPrice     float64  `json:"local_price"`
    IsAvailable    bool     `json:"is_available"`
    ShippingInfo   string   `json:"shipping_info"`
    LocalRestrictions []string `json:"local_restrictions"`
}

func customizeProductForCountry(product Product, country string) CountrySpecificProduct {
    response := CountrySpecificProduct{
        Product:     product,
        UserCountry: country,
    }

    // Determine currency and price
    currencyMap := map[string]string{
        "US": "USD", "CA": "CAD", "GB": "GBP",
        "DE": "EUR", "FR": "EUR", "ES": "EUR", "IT": "EUR",
        "AU": "USD", // Fallback to USD for Australia
    }

    currency := "USD" // default
    if c, exists := currencyMap[country]; exists {
        currency = c
    }
    response.Currency = currency

    if price, exists := product.Price[currency]; exists {
        response.LocalPrice = price
    } else {
        response.LocalPrice = product.Price["USD"] // fallback
    }

    // Check availability
    if available, exists := product.Available[country]; exists {
        response.IsAvailable = available
    } else {
        response.IsAvailable = false // not available by default
    }

    // Get shipping info
    if shipping, exists := product.Shipping[country]; exists {
        response.ShippingInfo = shipping
    } else {
        response.ShippingInfo = "Contact support for shipping information"
    }

    // Get local restrictions
    if restrictions, exists := product.Restrictions[country]; exists {
        response.LocalRestrictions = restrictions
    } else {
        response.LocalRestrictions = []string{}
    }

    return response
}

func main() {
    http.HandleFunc("/product", geoProductHandler)

    fmt.Println("Geo-aware product server starting on :8080")
    http.ListenAndServe(":8080", nil)
}
```

## Adding to Existing Server

### Gradual Integration

Add geolocation to an existing HTTP server without major refactoring:

```go
package main

import (
    "fmt"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

// Existing server handlers (imagine these already exist)
func homeHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Welcome to our website!")
}

func aboutHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "About our company")
}

// New geo-aware handlers
func geoHomeHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    // Customize greeting based on country
    greeting := getCountryGreeting(location.Country)

    fmt.Fprintf(w, "%s Welcome to our website!", greeting)
    fmt.Fprintf(w, "\nDetected country: %s", location.Country)
}

func geoAboutHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)
    clientInfo := geolocation.ParseClientInfo(r)

    fmt.Fprintf(w, "About our company\n")

    // Add geo-specific information
    if office := getNearestOffice(location.Country); office != "" {
        fmt.Fprintf(w, "\nYour nearest office: %s", office)
    }

    // Add device-specific content
    if clientInfo.Device == "Mobile" {
        fmt.Fprintf(w, "\n\n📱 Download our mobile app for the best experience!")
    }
}

func getCountryGreeting(country string) string {
    greetings := map[string]string{
        "US": "🇺🇸 Hello!",
        "CA": "🇨🇦 Hello!",
        "GB": "🇬🇧 Hello!",
        "DE": "🇩🇪 Hallo!",
        "FR": "🇫🇷 Bonjour!",
        "ES": "🇪🇸 ¡Hola!",
        "JP": "🇯🇵 こんにちは!",
    }

    if greeting, exists := greetings[country]; exists {
        return greeting
    }
    return "🌍 Hello!"
}

func getNearestOffice(country string) string {
    offices := map[string]string{
        "US": "New York, NY",
        "CA": "Toronto, ON",
        "GB": "London, UK",
        "DE": "Berlin, Germany",
        "FR": "Paris, France",
        "AU": "Sydney, Australia",
    }

    return offices[country]
}

func main() {
    // Original handlers (unchanged)
    http.HandleFunc("/old/home", homeHandler)
    http.HandleFunc("/old/about", aboutHandler)

    // New geo-aware handlers
    http.HandleFunc("/", geoHomeHandler)
    http.HandleFunc("/about", geoAboutHandler)

    fmt.Println("Server with geolocation starting on :8080")
    fmt.Println("Try: /old/home (original) vs / (geo-aware)")
    http.ListenAndServe(":8080", nil)
}
```

## Development and Testing

### Local Development Setup

Set up for local development with simulation:

```go
package main

import (
    "fmt"
    "net/http"
    "os"
    "github.com/rumendamyanov/go-geolocation"
)

func developmentAwareHandler(w http.ResponseWriter, r *http.Request) {
    var location *geolocation.Location
    var source string

    // Check for development mode
    if isDevelopment() {
        // Use simulation in development
        testCountry := getTestCountry()
        simulatedReq := geolocation.Simulate(testCountry, nil)
        location = geolocation.FromRequest(simulatedReq)
        source = fmt.Sprintf("Simulated (%s)", testCountry)
    } else {
        // Use real data in production
        location = geolocation.FromRequest(r)
        source = "Cloudflare"
    }

    fmt.Fprintf(w, "Country: %s\n", location.Country)
    fmt.Fprintf(w, "IP: %s\n", location.IP)
    fmt.Fprintf(w, "Source: %s\n", source)
}

func isDevelopment() bool {
    env := os.Getenv("ENV")
    return env == "development" || env == "dev" || env == ""
}

func getTestCountry() string {
    // Allow overriding test country via environment variable
    if country := os.Getenv("TEST_COUNTRY"); country != "" {
        return country
    }

    // Default to a random country for varied testing
    return geolocation.RandomCountry()
}

func main() {
    http.HandleFunc("/", developmentAwareHandler)

    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    fmt.Printf("Server starting on :%s\n", port)
    if isDevelopment() {
        fmt.Println("Running in DEVELOPMENT mode with simulation")
        fmt.Println("Set TEST_COUNTRY environment variable to test specific countries")
    } else {
        fmt.Println("Running in PRODUCTION mode with real Cloudflare data")
    }

    http.ListenAndServe(":"+port, nil)
}
```

## Best Practices

1. **Use Middleware**: Centralize geolocation processing in middleware
2. **Context Storage**: Store geolocation data in request context for handler access
3. **Graceful Fallbacks**: Always handle cases where geolocation data is unavailable
4. **Performance**: Cache geolocation results when appropriate
5. **Development Support**: Use simulation for local development and testing
6. **Error Handling**: Implement proper error handling for geolocation failures
7. **Privacy Compliance**: Respect user privacy and follow relevant regulations

## Complete Example Server

Here's a complete, production-ready example:

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "log"
    "net/http"
    "os"
    "time"
    "github.com/rumendamyanov/go-geolocation"
)

func main() {
    server := NewGeoServer()

    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    log.Printf("Starting server on :%s", port)
    log.Fatal(http.ListenAndServe(":"+port, server))
}

type GeoServer struct {
    mux *http.ServeMux
}

func NewGeoServer() *GeoServer {
    s := &GeoServer{
        mux: http.NewServeMux(),
    }

    s.setupRoutes()
    return s
}

func (s *GeoServer) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    // Add geolocation middleware
    handler := s.geolocationMiddleware(s.mux)
    handler.ServeHTTP(w, r)
}

func (s *GeoServer) setupRoutes() {
    s.mux.HandleFunc("/", s.homeHandler)
    s.mux.HandleFunc("/api/geo", s.geoAPIHandler)
    s.mux.HandleFunc("/health", s.healthHandler)
}

func (s *GeoServer) geolocationMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Skip geolocation for health checks
        if r.URL.Path == "/health" {
            next.ServeHTTP(w, r)
            return
        }

        // Add geolocation data to context
        geoData := s.extractGeoData(r)
        ctx := context.WithValue(r.Context(), "geoData", geoData)

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func (s *GeoServer) extractGeoData(r *http.Request) map[string]interface{} {
    // Handle development simulation
    if geolocation.IsLocalDevelopment(r) {
        simulatedReq := geolocation.Simulate(geolocation.RandomCountry(), nil)
        r = simulatedReq
    }

    location := geolocation.FromRequest(r)
    clientInfo := geolocation.ParseClientInfo(r)
    languageInfo := geolocation.ParseLanguageInfo(r)

    return map[string]interface{}{
        "location":  location,
        "client":    clientInfo,
        "language":  languageInfo,
        "timestamp": time.Now(),
    }
}

func (s *GeoServer) homeHandler(w http.ResponseWriter, r *http.Request) {
    geoData := r.Context().Value("geoData").(map[string]interface{})
    location := geoData["location"].(*geolocation.Location)

    w.Header().Set("Content-Type", "text/html; charset=utf-8")
    fmt.Fprintf(w, `
<!DOCTYPE html>
<html>
<head>
    <title>Geolocation Demo</title>
</head>
<body>
    <h1>Hello from %s!</h1>
    <p>Your IP: %s</p>
    <p><a href="/api/geo">View detailed geo info</a></p>
</body>
</html>`, location.Country, location.IP)
}

func (s *GeoServer) geoAPIHandler(w http.ResponseWriter, r *http.Request) {
    geoData := r.Context().Value("geoData").(map[string]interface{})

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(geoData)
}

func (s *GeoServer) healthHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{
        "status": "healthy",
        "time":   time.Now().Format(time.RFC3339),
    })
}
```

## Next Steps

- [Gin Integration](gin-integration) - Using with Gin framework
- [Production Setup](production) - Deploying to production with Cloudflare
- [Language Negotiation](language-negotiation) - Advanced language handling
- [Client Detection](client-detection) - Browser and device detection
