# Gin Framework Integration

Complete guide for integrating go-geolocation with the Gin web framework.

## Quick Start

### Basic Setup

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-geolocation"
)

func main() {
    r := gin.Default()

    // Simple route with geolocation
    r.GET("/", func(c *gin.Context) {
        location := geolocation.FromRequest(c.Request)
        c.JSON(http.StatusOK, gin.H{
            "message": "Hello from " + location.Country,
            "country": location.Country,
            "ip":      location.IP,
        })
    })

    r.Run(":8080")
}
```

### Installation

```bash
go mod init your-project
go get github.com/gin-gonic/gin
go get github.com/rumendamyanov/go-geolocation
```

## Middleware Integration

### Geolocation Middleware

Create a reusable middleware that adds geolocation data to the Gin context:

```go
package middleware

import (
    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-geolocation"
)

// GeoLocationMiddleware adds geolocation data to the Gin context
func GeoLocationMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        // Extract geolocation data
        location := geolocation.FromRequest(c.Request)
        client := geolocation.ParseClientInfo(c.Request)
        language := geolocation.ParseLanguageInfo(c.Request)

        // Add to context
        c.Set("location", location)
        c.Set("client", client)
        c.Set("language", language)

        // Add convenient headers
        c.Header("X-User-Country", location.Country)
        c.Header("X-User-Language", language.Default)

        c.Next()
    }
}
```

### Using the Middleware

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-geolocation"
    "your-project/middleware"
)

func main() {
    r := gin.Default()

    // Apply geolocation middleware globally
    r.Use(middleware.GeoLocationMiddleware())

    // Routes can now access geolocation data from context
    r.GET("/", homeHandler)
    r.GET("/api/geo", geoAPIHandler)
    r.GET("/user-info", userInfoHandler)

    r.Run(":8080")
}

func homeHandler(c *gin.Context) {
    // Get location from context
    location, _ := c.Get("location")
    loc := location.(*geolocation.Location)

    c.JSON(http.StatusOK, gin.H{
        "message": "Welcome from " + loc.Country,
        "country": loc.Country,
        "ip":      loc.IP,
    })
}
```

## Advanced Middleware

### Enhanced Geolocation Middleware

```go
package middleware

import (
    "time"
    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-geolocation"
)

// Config for geolocation middleware
type GeoConfig struct {
    // Skip middleware if function returns true
    Skipper func(*gin.Context) bool

    // Enable response headers
    AddHeaders bool

    // Enable geo-blocking
    EnableBlocking bool

    // Blocked countries
    BlockedCountries []string

    // Allowed countries (if specified, only these are allowed)
    AllowedCountries []string
}

// Default configuration
var DefaultGeoConfig = GeoConfig{
    Skipper:          nil,
    AddHeaders:       true,
    EnableBlocking:   false,
    BlockedCountries: []string{},
    AllowedCountries: []string{},
}

// Enhanced geolocation middleware with configuration
func GeoLocationWithConfig(config GeoConfig) gin.HandlerFunc {
    // Set defaults
    if config.Skipper == nil {
        config.Skipper = func(c *gin.Context) bool { return false }
    }

    return func(c *gin.Context) {
        // Skip if configured
        if config.Skipper(c) {
            c.Next()
            return
        }

        // Extract comprehensive geolocation data
        geoInfo := geolocation.GetGeoInfo(c.Request)

        // Store in context
        c.Set("geoInfo", geoInfo)
        c.Set("location", &geolocation.Location{
            Country: geoInfo.CountryCode,
            IP:      geoInfo.IP,
        })
        c.Set("client", &geolocation.ClientInfo{
            BrowserName:    geoInfo.Browser,
            BrowserVersion: geoInfo.BrowserVersion,
            OS:             geoInfo.OS,
            Device:         geoInfo.Device,
            UserAgent:      geoInfo.UserAgent,
        })
        c.Set("language", &geolocation.LanguageInfo{
            Default:   geoInfo.DefaultLanguage,
            Supported: geoInfo.AllLanguages,
        })

        // Add response headers if enabled
        if config.AddHeaders {
            c.Header("X-User-Country", geoInfo.CountryCode)
            c.Header("X-User-IP", geoInfo.IP)
            c.Header("X-User-Language", geoInfo.DefaultLanguage)
            c.Header("X-User-Device", geoInfo.Device)
            c.Header("X-User-Browser", geoInfo.Browser)
            c.Header("X-User-OS", geoInfo.OS)
            c.Header("X-Geo-Processed", time.Now().Format(time.RFC3339))
        }

        // Geo-blocking logic
        if config.EnableBlocking {
            country := geoInfo.CountryCode

            // Check blocked countries
            for _, blocked := range config.BlockedCountries {
                if country == blocked {
                    c.JSON(http.StatusForbidden, gin.H{
                        "error":   "Access denied",
                        "country": country,
                        "reason":  "Country blocked",
                    })
                    c.Abort()
                    return
                }
            }

            // Check allowed countries (if specified)
            if len(config.AllowedCountries) > 0 {
                allowed := false
                for _, allowedCountry := range config.AllowedCountries {
                    if country == allowedCountry {
                        allowed = true
                        break
                    }
                }
                if !allowed {
                    c.JSON(http.StatusForbidden, gin.H{
                        "error":   "Access denied",
                        "country": country,
                        "reason":  "Country not allowed",
                    })
                    c.Abort()
                    return
                }
            }
        }

        c.Next()
    }
}
```

### Using Enhanced Middleware

```go
func main() {
    r := gin.Default()

    // Configure geolocation middleware
    geoConfig := middleware.GeoConfig{
        AddHeaders:       true,
        EnableBlocking:   true,
        BlockedCountries: []string{"XX", "YY"}, // Replace with actual country codes
        Skipper: func(c *gin.Context) bool {
            // Skip for health check endpoints
            return c.Request.URL.Path == "/health"
        },
    }

    // Apply configured middleware
    r.Use(middleware.GeoLocationWithConfig(geoConfig))

    // Routes
    r.GET("/", homeHandler)
    r.GET("/health", healthHandler)

    r.Run(":8080")
}
```

## Helper Functions

### Context Helper Functions

Create utility functions to easily extract geolocation data from Gin context:

```go
package geohelper

import (
    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-geolocation"
)

// GetLocation extracts location from Gin context
func GetLocation(c *gin.Context) *geolocation.Location {
    if location, exists := c.Get("location"); exists {
        return location.(*geolocation.Location)
    }
    // Fallback: extract directly
    return geolocation.FromRequest(c.Request)
}

// GetClient extracts client info from Gin context
func GetClient(c *gin.Context) *geolocation.ClientInfo {
    if client, exists := c.Get("client"); exists {
        return client.(*geolocation.ClientInfo)
    }
    // Fallback: extract directly
    return geolocation.ParseClientInfo(c.Request)
}

// GetLanguage extracts language info from Gin context
func GetLanguage(c *gin.Context) *geolocation.LanguageInfo {
    if language, exists := c.Get("language"); exists {
        return language.(*geolocation.LanguageInfo)
    }
    // Fallback: extract directly
    return geolocation.ParseLanguageInfo(c.Request)
}

// GetGeoInfo extracts comprehensive geo info from Gin context
func GetGeoInfo(c *gin.Context) *geolocation.GeoInfo {
    if geoInfo, exists := c.Get("geoInfo"); exists {
        return geoInfo.(*geolocation.GeoInfo)
    }
    // Fallback: extract directly
    return geolocation.GetGeoInfo(c.Request)
}

// GetCountry returns just the country code
func GetCountry(c *gin.Context) string {
    location := GetLocation(c)
    return location.Country
}

// GetIP returns the client IP
func GetIP(c *gin.Context) string {
    location := GetLocation(c)
    return location.IP
}

// IsCountry checks if user is from specific country
func IsCountry(c *gin.Context, countryCode string) bool {
    return GetCountry(c) == countryCode
}

// IsMobile checks if user is on mobile device
func IsMobile(c *gin.Context) bool {
    client := GetClient(c)
    return client.Device == "Mobile"
}

// IsDesktop checks if user is on desktop
func IsDesktop(c *gin.Context) bool {
    client := GetClient(c)
    return client.Device == "Desktop"
}
```

### Using Helper Functions

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
    "your-project/geohelper"
    "your-project/middleware"
)

func main() {
    r := gin.Default()
    r.Use(middleware.GeoLocationMiddleware())

    r.GET("/", func(c *gin.Context) {
        // Use helper functions
        country := geohelper.GetCountry(c)
        ip := geohelper.GetIP(c)
        isMobile := geohelper.IsMobile(c)

        c.JSON(http.StatusOK, gin.H{
            "country":   country,
            "ip":        ip,
            "is_mobile": isMobile,
        })
    })

    r.GET("/welcome", welcomeHandler)
    r.GET("/api/full", fullAPIHandler)

    r.Run(":8080")
}

func welcomeHandler(c *gin.Context) {
    geoInfo := geohelper.GetGeoInfo(c)

    // Country-specific welcome message
    messages := map[string]string{
        "US": "🇺🇸 Welcome to our US site!",
        "CA": "🇨🇦 Welcome to our Canadian site!",
        "GB": "🇬🇧 Welcome to our UK site!",
        "DE": "🇩🇪 Willkommen auf unserer deutschen Website!",
        "FR": "🇫🇷 Bienvenue sur notre site français!",
        "JP": "🇯🇵 日本のサイトへようこそ！",
    }

    message := messages[geoInfo.CountryCode]
    if message == "" {
        message = "🌍 Welcome to our international site!"
    }

    c.JSON(http.StatusOK, gin.H{
        "message": message,
        "country": geoInfo.CountryCode,
        "device":  geoInfo.Device,
    })
}
```

## Route Groups and Geo-specific Routing

### Country-specific Route Groups

```go
func setupRoutes(r *gin.Engine) {
    // Apply geolocation middleware
    r.Use(middleware.GeoLocationMiddleware())

    // API routes
    api := r.Group("/api")
    {
        api.GET("/geo", geoAPIHandler)
        api.GET("/location", locationHandler)
        api.GET("/client", clientHandler)
    }

    // Country-specific routes
    us := r.Group("/us")
    us.Use(requireCountry("US"))
    {
        us.GET("/", usHomeHandler)
        us.GET("/stores", usStoresHandler)
    }

    eu := r.Group("/eu")
    eu.Use(requireCountryGroup([]string{"DE", "FR", "IT", "ES", "NL"}))
    {
        eu.GET("/", euHomeHandler)
        eu.GET("/privacy", gdprHandler)
    }

    // Mobile-specific routes
    mobile := r.Group("/m")
    mobile.Use(requireMobile())
    {
        mobile.GET("/", mobileHomeHandler)
        mobile.GET("/app", appDownloadHandler)
    }
}

// Middleware to require specific country
func requireCountry(requiredCountry string) gin.HandlerFunc {
    return func(c *gin.Context) {
        if !geohelper.IsCountry(c, requiredCountry) {
            c.JSON(http.StatusForbidden, gin.H{
                "error": "Access restricted to " + requiredCountry,
            })
            c.Abort()
            return
        }
        c.Next()
    }
}

// Middleware to require country from group
func requireCountryGroup(allowedCountries []string) gin.HandlerFunc {
    return func(c *gin.Context) {
        country := geohelper.GetCountry(c)
        for _, allowed := range allowedCountries {
            if country == allowed {
                c.Next()
                return
            }
        }
        c.JSON(http.StatusForbidden, gin.H{
            "error": "Access restricted",
        })
        c.Abort()
    }
}

// Middleware to require mobile device
func requireMobile() gin.HandlerFunc {
    return func(c *gin.Context) {
        if !geohelper.IsMobile(c) {
            c.JSON(http.StatusForbidden, gin.H{
                "error": "Mobile-only endpoint",
            })
            c.Abort()
            return
        }
        c.Next()
    }
}
```

## Content Localization

### Language-based Content

```go
type ContentService struct {
    content map[string]map[string]string
}

func NewContentService() *ContentService {
    return &ContentService{
        content: map[string]map[string]string{
            "welcome": {
                "en": "Welcome to our website!",
                "fr": "Bienvenue sur notre site web!",
                "de": "Willkommen auf unserer Website!",
                "es": "¡Bienvenido a nuestro sitio web!",
                "ja": "私たちのウェブサイトへようこそ！",
            },
            "products": {
                "en": "Our Products",
                "fr": "Nos Produits",
                "de": "Unsere Produkte",
                "es": "Nuestros Productos",
                "ja": "私たちの製品",
            },
        },
    }
}

func (cs *ContentService) Get(key, language string) string {
    if content, exists := cs.content[key]; exists {
        if text, exists := content[language]; exists {
            return text
        }
        // Fallback to English
        if text, exists := content["en"]; exists {
            return text
        }
    }
    return key // Fallback to key itself
}

func localizedContentHandler(cs *ContentService) gin.HandlerFunc {
    return func(c *gin.Context) {
        language := geohelper.GetLanguage(c)

        c.JSON(http.StatusOK, gin.H{
            "welcome":  cs.Get("welcome", language.Default),
            "products": cs.Get("products", language.Default),
            "language": language.Default,
        })
    }
}
```

## Real-world Examples

### E-commerce Application

```go
package main

import (
    "net/http"
    "strconv"
    "github.com/gin-gonic/gin"
    "your-project/geohelper"
    "your-project/middleware"
)

type Product struct {
    ID       int     `json:"id"`
    Name     string  `json:"name"`
    Price    float64 `json:"price"`
    Currency string  `json:"currency"`
}

func main() {
    r := gin.Default()
    r.Use(middleware.GeoLocationMiddleware())

    // Product routes
    r.GET("/products", getProducts)
    r.GET("/product/:id", getProduct)
    r.GET("/currency", getCurrencyInfo)

    r.Run(":8080")
}

func getProducts(c *gin.Context) {
    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    products := []Product{
        {ID: 1, Name: "Widget A", Price: convertPrice(29.99, currency), Currency: currency},
        {ID: 2, Name: "Widget B", Price: convertPrice(49.99, currency), Currency: currency},
        {ID: 3, Name: "Widget C", Price: convertPrice(79.99, currency), Currency: currency},
    }

    c.JSON(http.StatusOK, gin.H{
        "products": products,
        "country":  country,
        "currency": currency,
    })
}

func getProduct(c *gin.Context) {
    idStr := c.Param("id")
    id, err := strconv.Atoi(idStr)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "Invalid product ID"})
        return
    }

    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    // Mock product lookup
    product := Product{
        ID:       id,
        Name:     "Product " + idStr,
        Price:    convertPrice(29.99, currency),
        Currency: currency,
    }

    c.JSON(http.StatusOK, product)
}

func getCurrencyInfo(c *gin.Context) {
    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    c.JSON(http.StatusOK, gin.H{
        "country":  country,
        "currency": currency,
        "symbol":   getCurrencySymbol(currency),
    })
}

func getCurrencyForCountry(country string) string {
    currencies := map[string]string{
        "US": "USD",
        "CA": "CAD",
        "GB": "GBP",
        "DE": "EUR",
        "FR": "EUR",
        "JP": "JPY",
        "AU": "AUD",
        "BR": "BRL",
    }

    if currency, exists := currencies[country]; exists {
        return currency
    }
    return "USD" // Default
}

func getCurrencySymbol(currency string) string {
    symbols := map[string]string{
        "USD": "$",
        "CAD": "C$",
        "GBP": "£",
        "EUR": "€",
        "JPY": "¥",
        "AUD": "A$",
        "BRL": "R$",
    }

    if symbol, exists := symbols[currency]; exists {
        return symbol
    }
    return "$"
}

func convertPrice(basePrice float64, currency string) float64 {
    // Mock currency conversion (use real exchange rates in production)
    rates := map[string]float64{
        "USD": 1.0,
        "CAD": 1.25,
        "GBP": 0.75,
        "EUR": 0.85,
        "JPY": 110.0,
        "AUD": 1.35,
        "BRL": 5.0,
    }

    if rate, exists := rates[currency]; exists {
        return basePrice * rate
    }
    return basePrice
}
```

### Analytics and Logging

```go
package middleware

import (
    "log"
    "time"
    "github.com/gin-gonic/gin"
    "your-project/geohelper"
)

// GeoAnalyticsMiddleware logs geolocation data for analytics
func GeoAnalyticsMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        start := time.Now()

        // Process request
        c.Next()

        // Log analytics data
        geoInfo := geohelper.GetGeoInfo(c)
        duration := time.Since(start)

        log.Printf("Analytics: %s %s | Country: %s | Device: %s | Browser: %s | Duration: %v | Status: %d",
            c.Request.Method,
            c.Request.URL.Path,
            geoInfo.CountryCode,
            geoInfo.Device,
            geoInfo.Browser,
            duration,
            c.Writer.Status(),
        )

        // Send to analytics service (implement as needed)
        sendToAnalytics(AnalyticsEvent{
            Timestamp:     start,
            Method:        c.Request.Method,
            Path:          c.Request.URL.Path,
            Country:       geoInfo.CountryCode,
            Device:        geoInfo.Device,
            Browser:       geoInfo.Browser,
            Language:      geoInfo.DefaultLanguage,
            IP:            geoInfo.IP,
            UserAgent:     geoInfo.UserAgent,
            ResponseTime:  duration,
            StatusCode:    c.Writer.Status(),
        })
    }
}

type AnalyticsEvent struct {
    Timestamp    time.Time `json:"timestamp"`
    Method       string    `json:"method"`
    Path         string    `json:"path"`
    Country      string    `json:"country"`
    Device       string    `json:"device"`
    Browser      string    `json:"browser"`
    Language     string    `json:"language"`
    IP           string    `json:"ip"`
    UserAgent    string    `json:"user_agent"`
    ResponseTime time.Duration `json:"response_time"`
    StatusCode   int       `json:"status_code"`
}

func sendToAnalytics(event AnalyticsEvent) {
    // Implement your analytics service integration
    // Examples: send to database, send to external service, etc.
}
```

## Testing with Gin

### Testing Handlers

```go
package main

import (
    "net/http"
    "net/http/httptest"
    "testing"
    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-geolocation"
    "github.com/stretchr/testify/assert"
)

func TestGeoHandler(t *testing.T) {
    gin.SetMode(gin.TestMode)

    r := gin.New()
    r.Use(middleware.GeoLocationMiddleware())
    r.GET("/test", func(c *gin.Context) {
        country := geohelper.GetCountry(c)
        c.JSON(http.StatusOK, gin.H{"country": country})
    })

    // Test with simulated request
    req := geolocation.Simulate("DE", nil)
    w := httptest.NewRecorder()

    r.ServeHTTP(w, req)

    assert.Equal(t, http.StatusOK, w.Code)
    assert.Contains(t, w.Body.String(), `"country":"DE"`)
}

func TestGeoBlocking(t *testing.T) {
    gin.SetMode(gin.TestMode)

    r := gin.New()

    // Configure middleware to block specific country
    geoConfig := middleware.GeoConfig{
        EnableBlocking:   true,
        BlockedCountries: []string{"XX"},
    }
    r.Use(middleware.GeoLocationWithConfig(geoConfig))

    r.GET("/test", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"message": "success"})
    })

    // Test blocked country
    blockedReq := geolocation.Simulate("XX", nil)
    w1 := httptest.NewRecorder()
    r.ServeHTTP(w1, blockedReq)
    assert.Equal(t, http.StatusForbidden, w1.Code)

    // Test allowed country
    allowedReq := geolocation.Simulate("US", nil)
    w2 := httptest.NewRecorder()
    r.ServeHTTP(w2, allowedReq)
    assert.Equal(t, http.StatusOK, w2.Code)
}
```

## Performance Considerations

### Caching

```go
package middleware

import (
    "sync"
    "time"
    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-geolocation"
)

type CachedGeoData struct {
    GeoInfo   *geolocation.GeoInfo
    Timestamp time.Time
}

var (
    geoCache = make(map[string]*CachedGeoData)
    cacheMux = sync.RWMutex{}
    cacheTTL = 5 * time.Minute
)

// CachedGeoLocationMiddleware caches geolocation data by IP
func CachedGeoLocationMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        ip := c.ClientIP()

        // Check cache first
        cacheMux.RLock()
        if cached, exists := geoCache[ip]; exists && time.Since(cached.Timestamp) < cacheTTL {
            // Use cached data
            c.Set("geoInfo", cached.GeoInfo)
            cacheMux.RUnlock()
            c.Next()
            return
        }
        cacheMux.RUnlock()

        // Extract fresh data
        geoInfo := geolocation.GetGeoInfo(c.Request)

        // Cache the data
        cacheMux.Lock()
        geoCache[ip] = &CachedGeoData{
            GeoInfo:   geoInfo,
            Timestamp: time.Now(),
        }
        cacheMux.Unlock()

        // Set in context
        c.Set("geoInfo", geoInfo)

        c.Next()
    }
}

// CleanupCache removes expired entries (call periodically)
func CleanupCache() {
    cacheMux.Lock()
    defer cacheMux.Unlock()

    now := time.Now()
    for ip, cached := range geoCache {
        if now.Sub(cached.Timestamp) > cacheTTL {
            delete(geoCache, ip)
        }
    }
}
```

## Configuration

### Environment-based Configuration

```go
package config

import (
    "os"
    "strconv"
    "strings"
)

type GeoConfig struct {
    EnableBlocking   bool
    BlockedCountries []string
    AllowedCountries []string
    CacheTTL         int // in minutes
    AddHeaders       bool
    LogAnalytics     bool
}

func LoadGeoConfig() GeoConfig {
    config := GeoConfig{
        EnableBlocking: getBoolEnv("GEO_ENABLE_BLOCKING", false),
        CacheTTL:       getIntEnv("GEO_CACHE_TTL", 5),
        AddHeaders:     getBoolEnv("GEO_ADD_HEADERS", true),
        LogAnalytics:   getBoolEnv("GEO_LOG_ANALYTICS", false),
    }

    if blocked := os.Getenv("GEO_BLOCKED_COUNTRIES"); blocked != "" {
        config.BlockedCountries = strings.Split(blocked, ",")
    }

    if allowed := os.Getenv("GEO_ALLOWED_COUNTRIES"); allowed != "" {
        config.AllowedCountries = strings.Split(allowed, ",")
    }

    return config
}

func getBoolEnv(key string, defaultValue bool) bool {
    if value := os.Getenv(key); value != "" {
        if parsed, err := strconv.ParseBool(value); err == nil {
            return parsed
        }
    }
    return defaultValue
}

func getIntEnv(key string, defaultValue int) int {
    if value := os.Getenv(key); value != "" {
        if parsed, err := strconv.Atoi(value); err == nil {
            return parsed
        }
    }
    return defaultValue
}
```

## Next Steps

- **[Echo Integration](echo-integration)** - Using with Echo framework
- **[Fiber Integration](fiber-integration)** - Using with Fiber framework
- **[Production Deployment](production)** - Production setup and optimization
- **[Multi-language Websites](multilang-websites)** - Building multi-language sites
- **[API Reference](api-reference)** - Complete API documentation
