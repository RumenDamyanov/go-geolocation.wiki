# Echo Framework Integration

Complete guide for integrating go-geolocation with the Echo web framework.

## Quick Start

### Basic Setup

```go
package main

import (
    "net/http"
    "github.com/labstack/echo/v4"
    "github.com/rumendamyanov/go-geolocation"
)

func main() {
    e := echo.New()

    // Simple route with geolocation
    e.GET("/", func(c echo.Context) error {
        location := geolocation.FromRequest(c.Request())
        return c.JSON(http.StatusOK, map[string]interface{}{
            "message": "Hello from " + location.Country,
            "country": location.Country,
            "ip":      location.IP,
        })
    })

    e.Logger.Fatal(e.Start(":8080"))
}
```

### Installation

```bash
go mod init your-project
go get github.com/labstack/echo/v4
go get github.com/rumendamyanov/go-geolocation
```

## Middleware Integration

### Geolocation Middleware

Create a reusable middleware that adds geolocation data to the Echo context:

```go
package middleware

import (
    "github.com/labstack/echo/v4"
    "github.com/rumendamyanov/go-geolocation"
)

// GeoLocationMiddleware adds geolocation data to the Echo context
func GeoLocationMiddleware() echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            // Extract geolocation data
            location := geolocation.FromRequest(c.Request())
            client := geolocation.ParseClientInfo(c.Request())
            language := geolocation.ParseLanguageInfo(c.Request())

            // Add to context
            c.Set("location", location)
            c.Set("client", client)
            c.Set("language", language)

            // Add convenient headers
            c.Response().Header().Set("X-User-Country", location.Country)
            c.Response().Header().Set("X-User-Language", language.Default)

            return next(c)
        }
    }
}
```

### Using the Middleware

```go
package main

import (
    "net/http"
    "github.com/labstack/echo/v4"
    "github.com/labstack/echo/v4/middleware"
    "github.com/rumendamyanov/go-geolocation"
    "your-project/geomiddleware"
)

func main() {
    e := echo.New()

    // Built-in middleware
    e.Use(middleware.Logger())
    e.Use(middleware.Recover())

    // Apply geolocation middleware globally
    e.Use(geomiddleware.GeoLocationMiddleware())

    // Routes can now access geolocation data from context
    e.GET("/", homeHandler)
    e.GET("/api/geo", geoAPIHandler)
    e.GET("/user-info", userInfoHandler)

    e.Logger.Fatal(e.Start(":8080"))
}

func homeHandler(c echo.Context) error {
    // Get location from context
    location := c.Get("location").(*geolocation.Location)

    return c.JSON(http.StatusOK, map[string]interface{}{
        "message": "Welcome from " + location.Country,
        "country": location.Country,
        "ip":      location.IP,
    })
}
```

## Advanced Middleware

### Enhanced Geolocation Middleware

```go
package geomiddleware

import (
    "time"
    "github.com/labstack/echo/v4"
    "github.com/rumendamyanov/go-geolocation"
)

// Config for geolocation middleware
type GeoConfig struct {
    // Skip middleware if function returns true
    Skipper echo.Skipper

    // Enable response headers
    AddHeaders bool

    // Enable geo-blocking
    EnableBlocking bool

    // Blocked countries
    BlockedCountries []string

    // Allowed countries (if specified, only these are allowed)
    AllowedCountries []string

    // Custom error handler for blocked requests
    BlockedHandler echo.HandlerFunc
}

// Default configuration
var DefaultGeoConfig = GeoConfig{
    Skipper:          echo.DefaultSkipper,
    AddHeaders:       true,
    EnableBlocking:   false,
    BlockedCountries: []string{},
    AllowedCountries: []string{},
    BlockedHandler:   nil,
}

// Enhanced geolocation middleware with configuration
func GeoLocationWithConfig(config GeoConfig) echo.MiddlewareFunc {
    // Set defaults
    if config.Skipper == nil {
        config.Skipper = DefaultGeoConfig.Skipper
    }
    if config.BlockedHandler == nil {
        config.BlockedHandler = func(c echo.Context) error {
            return c.JSON(http.StatusForbidden, map[string]interface{}{
                "error":   "Access denied",
                "country": c.Get("country"),
                "reason":  "Geographic restriction",
            })
        }
    }

    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            // Skip if configured
            if config.Skipper(c) {
                return next(c)
            }

            // Extract comprehensive geolocation data
            geoInfo := geolocation.GetGeoInfo(c.Request())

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
            c.Set("country", geoInfo.CountryCode)
            c.Set("ip", geoInfo.IP)

            // Add response headers if enabled
            if config.AddHeaders {
                c.Response().Header().Set("X-User-Country", geoInfo.CountryCode)
                c.Response().Header().Set("X-User-IP", geoInfo.IP)
                c.Response().Header().Set("X-User-Language", geoInfo.DefaultLanguage)
                c.Response().Header().Set("X-User-Device", geoInfo.Device)
                c.Response().Header().Set("X-User-Browser", geoInfo.Browser)
                c.Response().Header().Set("X-User-OS", geoInfo.OS)
                c.Response().Header().Set("X-Geo-Processed", time.Now().Format(time.RFC3339))
            }

            // Geo-blocking logic
            if config.EnableBlocking {
                country := geoInfo.CountryCode

                // Check blocked countries
                for _, blocked := range config.BlockedCountries {
                    if country == blocked {
                        return config.BlockedHandler(c)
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
                        return config.BlockedHandler(c)
                    }
                }
            }

            return next(c)
        }
    }
}
```

### Using Enhanced Middleware

```go
func main() {
    e := echo.New()

    // Configure geolocation middleware
    geoConfig := geomiddleware.GeoConfig{
        AddHeaders:       true,
        EnableBlocking:   true,
        BlockedCountries: []string{"XX", "YY"}, // Replace with actual country codes
        Skipper: func(c echo.Context) bool {
            // Skip for health check endpoints
            return c.Request().URL.Path == "/health"
        },
        BlockedHandler: func(c echo.Context) error {
            return c.JSON(http.StatusForbidden, map[string]interface{}{
                "error":     "Access denied",
                "country":   c.Get("country"),
                "message":   "This service is not available in your region",
                "support":   "contact@example.com",
            })
        },
    }

    // Apply configured middleware
    e.Use(geomiddleware.GeoLocationWithConfig(geoConfig))

    // Routes
    e.GET("/", homeHandler)
    e.GET("/health", healthHandler)

    e.Logger.Fatal(e.Start(":8080"))
}
```

## Helper Functions

### Context Helper Functions

Create utility functions to easily extract geolocation data from Echo context:

```go
package geohelper

import (
    "github.com/labstack/echo/v4"
    "github.com/rumendamyanov/go-geolocation"
)

// GetLocation extracts location from Echo context
func GetLocation(c echo.Context) *geolocation.Location {
    if location := c.Get("location"); location != nil {
        return location.(*geolocation.Location)
    }
    // Fallback: extract directly
    return geolocation.FromRequest(c.Request())
}

// GetClient extracts client info from Echo context
func GetClient(c echo.Context) *geolocation.ClientInfo {
    if client := c.Get("client"); client != nil {
        return client.(*geolocation.ClientInfo)
    }
    // Fallback: extract directly
    return geolocation.ParseClientInfo(c.Request())
}

// GetLanguage extracts language info from Echo context
func GetLanguage(c echo.Context) *geolocation.LanguageInfo {
    if language := c.Get("language"); language != nil {
        return language.(*geolocation.LanguageInfo)
    }
    // Fallback: extract directly
    return geolocation.ParseLanguageInfo(c.Request())
}

// GetGeoInfo extracts comprehensive geo info from Echo context
func GetGeoInfo(c echo.Context) *geolocation.GeoInfo {
    if geoInfo := c.Get("geoInfo"); geoInfo != nil {
        return geoInfo.(*geolocation.GeoInfo)
    }
    // Fallback: extract directly
    return geolocation.GetGeoInfo(c.Request())
}

// GetCountry returns just the country code
func GetCountry(c echo.Context) string {
    if country := c.Get("country"); country != nil {
        return country.(string)
    }
    location := GetLocation(c)
    return location.Country
}

// GetIP returns the client IP
func GetIP(c echo.Context) string {
    if ip := c.Get("ip"); ip != nil {
        return ip.(string)
    }
    location := GetLocation(c)
    return location.IP
}

// IsCountry checks if user is from specific country
func IsCountry(c echo.Context, countryCode string) bool {
    return GetCountry(c) == countryCode
}

// IsMobile checks if user is on mobile device
func IsMobile(c echo.Context) bool {
    client := GetClient(c)
    return client.Device == "Mobile"
}

// IsDesktop checks if user is on desktop
func IsDesktop(c echo.Context) bool {
    client := GetClient(c)
    return client.Device == "Desktop"
}

// IsTablet checks if user is on tablet
func IsTablet(c echo.Context) bool {
    client := GetClient(c)
    return client.Device == "Tablet"
}

// GetDeviceType returns the device type
func GetDeviceType(c echo.Context) string {
    client := GetClient(c)
    return client.Device
}

// GetBrowser returns browser information
func GetBrowser(c echo.Context) (name, version string) {
    client := GetClient(c)
    return client.BrowserName, client.BrowserVersion
}

// GetOS returns operating system
func GetOS(c echo.Context) string {
    client := GetClient(c)
    return client.OS
}
```

### Using Helper Functions

```go
package main

import (
    "net/http"
    "github.com/labstack/echo/v4"
    "your-project/geohelper"
    "your-project/geomiddleware"
)

func main() {
    e := echo.New()
    e.Use(geomiddleware.GeoLocationMiddleware())

    e.GET("/", func(c echo.Context) error {
        // Use helper functions
        country := geohelper.GetCountry(c)
        ip := geohelper.GetIP(c)
        isMobile := geohelper.IsMobile(c)
        browserName, browserVersion := geohelper.GetBrowser(c)

        return c.JSON(http.StatusOK, map[string]interface{}{
            "country":         country,
            "ip":              ip,
            "is_mobile":       isMobile,
            "browser_name":    browserName,
            "browser_version": browserVersion,
        })
    })

    e.GET("/welcome", welcomeHandler)
    e.GET("/api/full", fullAPIHandler)

    e.Logger.Fatal(e.Start(":8080"))
}

func welcomeHandler(c echo.Context) error {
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

    return c.JSON(http.StatusOK, map[string]interface{}{
        "message": message,
        "country": geoInfo.CountryCode,
        "device":  geoInfo.Device,
    })
}
```

## Route Groups and Geo-specific Routing

### Country-specific Route Groups

```go
func setupRoutes(e *echo.Echo) {
    // Apply geolocation middleware
    e.Use(geomiddleware.GeoLocationMiddleware())

    // API routes
    api := e.Group("/api")
    {
        api.GET("/geo", geoAPIHandler)
        api.GET("/location", locationHandler)
        api.GET("/client", clientHandler)
    }

    // Country-specific routes
    us := e.Group("/us", requireCountry("US"))
    {
        us.GET("", usHomeHandler)
        us.GET("/stores", usStoresHandler)
        us.GET("/support", usSupportHandler)
    }

    eu := e.Group("/eu", requireCountryGroup([]string{"DE", "FR", "IT", "ES", "NL"}))
    {
        eu.GET("", euHomeHandler)
        eu.GET("/privacy", gdprHandler)
        eu.GET("/cookies", cookieConsentHandler)
    }

    // Mobile-specific routes
    mobile := e.Group("/m", requireMobile())
    {
        mobile.GET("", mobileHomeHandler)
        mobile.GET("/app", appDownloadHandler)
    }

    // Device-specific routes
    e.GET("/download", func(c echo.Context) error {
        if geohelper.IsMobile(c) {
            return c.Redirect(http.StatusFound, "/m/app")
        }
        return desktopDownloadHandler(c)
    })
}

// Middleware to require specific country
func requireCountry(requiredCountry string) echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            if !geohelper.IsCountry(c, requiredCountry) {
                return c.JSON(http.StatusForbidden, map[string]interface{}{
                    "error": "Access restricted to " + requiredCountry,
                })
            }
            return next(c)
        }
    }
}

// Middleware to require country from group
func requireCountryGroup(allowedCountries []string) echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            country := geohelper.GetCountry(c)
            for _, allowed := range allowedCountries {
                if country == allowed {
                    return next(c)
                }
            }
            return c.JSON(http.StatusForbidden, map[string]interface{}{
                "error": "Access restricted to EU countries",
            })
        }
    }
}

// Middleware to require mobile device
func requireMobile() echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            if !geohelper.IsMobile(c) {
                return c.JSON(http.StatusForbidden, map[string]interface{}{
                    "error": "Mobile-only endpoint",
                })
            }
            return next(c)
        }
    }
}
```

## Content Localization

### Language-based Content Service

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
            "contact": {
                "en": "Contact Us",
                "fr": "Contactez-nous",
                "de": "Kontakt",
                "es": "Contáctanos",
                "ja": "お問い合わせ",
            },
        },
    }
}

func (cs *ContentService) Get(key, language string) string {
    if content, exists := cs.content[key]; exists {
        // Try exact match first
        if text, exists := content[language]; exists {
            return text
        }
        // Try language prefix (e.g., "en" for "en-US")
        if len(language) >= 2 {
            if text, exists := content[language[:2]]; exists {
                return text
            }
        }
        // Fallback to English
        if text, exists := content["en"]; exists {
            return text
        }
    }
    return key // Fallback to key itself
}

func (cs *ContentService) LocalizedContentHandler(c echo.Context) error {
    language := geohelper.GetLanguage(c)

    return c.JSON(http.StatusOK, map[string]interface{}{
        "welcome":  cs.Get("welcome", language.Default),
        "products": cs.Get("products", language.Default),
        "contact":  cs.Get("contact", language.Default),
        "language": language.Default,
        "all_languages": language.Supported,
    })
}
```

## Real-world Examples

### E-commerce Application

```go
package main

import (
    "net/http"
    "strconv"
    "github.com/labstack/echo/v4"
    "your-project/geohelper"
    "your-project/geomiddleware"
)

type Product struct {
    ID          int     `json:"id"`
    Name        string  `json:"name"`
    Price       float64 `json:"price"`
    Currency    string  `json:"currency"`
    Available   bool    `json:"available"`
    Shipping    string  `json:"shipping"`
}

func main() {
    e := echo.New()
    e.Use(geomiddleware.GeoLocationMiddleware())

    // Product routes
    e.GET("/products", getProducts)
    e.GET("/product/:id", getProduct)
    e.GET("/shipping", getShippingInfo)
    e.GET("/currency", getCurrencyInfo)

    e.Logger.Fatal(e.Start(":8080"))
}

func getProducts(c echo.Context) error {
    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    products := []Product{
        {
            ID:        1,
            Name:      "Widget A",
            Price:     convertPrice(29.99, currency),
            Currency:  currency,
            Available: isAvailableInCountry(1, country),
            Shipping:  getShippingInfo(country),
        },
        {
            ID:        2,
            Name:      "Widget B",
            Price:     convertPrice(49.99, currency),
            Currency:  currency,
            Available: isAvailableInCountry(2, country),
            Shipping:  getShippingInfo(country),
        },
    }

    return c.JSON(http.StatusOK, map[string]interface{}{
        "products": products,
        "country":  country,
        "currency": currency,
    })
}

func getProduct(c echo.Context) error {
    idStr := c.Param("id")
    id, err := strconv.Atoi(idStr)
    if err != nil {
        return c.JSON(http.StatusBadRequest, map[string]interface{}{
            "error": "Invalid product ID",
        })
    }

    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    if !isAvailableInCountry(id, country) {
        return c.JSON(http.StatusNotFound, map[string]interface{}{
            "error":   "Product not available in your region",
            "country": country,
        })
    }

    product := Product{
        ID:        id,
        Name:      "Product " + idStr,
        Price:     convertPrice(29.99, currency),
        Currency:  currency,
        Available: true,
        Shipping:  getShippingInfo(country),
    }

    return c.JSON(http.StatusOK, product)
}

func getShippingInfo(c echo.Context) error {
    country := geohelper.GetCountry(c)

    shippingInfo := map[string]interface{}{
        "country":      country,
        "shipping_cost": getShippingCost(country),
        "delivery_time": getDeliveryTime(country),
        "free_shipping_threshold": getFreeShippingThreshold(country),
    }

    return c.JSON(http.StatusOK, shippingInfo)
}

func getCurrencyInfo(c echo.Context) error {
    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    return c.JSON(http.StatusOK, map[string]interface{}{
        "country":  country,
        "currency": currency,
        "symbol":   getCurrencySymbol(currency),
        "rate":     getExchangeRate(currency),
    })
}

// Helper functions
func getCurrencyForCountry(country string) string {
    currencies := map[string]string{
        "US": "USD", "CA": "CAD", "GB": "GBP",
        "DE": "EUR", "FR": "EUR", "IT": "EUR", "ES": "EUR",
        "JP": "JPY", "AU": "AUD", "BR": "BRL",
    }
    if currency, exists := currencies[country]; exists {
        return currency
    }
    return "USD"
}

func getCurrencySymbol(currency string) string {
    symbols := map[string]string{
        "USD": "$", "CAD": "C$", "GBP": "£", "EUR": "€",
        "JPY": "¥", "AUD": "A$", "BRL": "R$",
    }
    if symbol, exists := symbols[currency]; exists {
        return symbol
    }
    return "$"
}

func convertPrice(basePrice float64, currency string) float64 {
    rates := map[string]float64{
        "USD": 1.0, "CAD": 1.25, "GBP": 0.75, "EUR": 0.85,
        "JPY": 110.0, "AUD": 1.35, "BRL": 5.0,
    }
    if rate, exists := rates[currency]; exists {
        return basePrice * rate
    }
    return basePrice
}

func isAvailableInCountry(productID int, country string) bool {
    // Mock availability logic
    restrictedProducts := map[int][]string{
        1: {"XX", "YY"}, // Product 1 not available in XX, YY
    }
    if restricted, exists := restrictedProducts[productID]; exists {
        for _, restricted := range restricted {
            if country == restricted {
                return false
            }
        }
    }
    return true
}

func getShippingInfo(country string) string {
    shipping := map[string]string{
        "US": "Free shipping over $50",
        "CA": "Free shipping over $75 CAD",
        "GB": "Free shipping over £40",
        "DE": "Kostenloser Versand ab 50€",
        "FR": "Livraison gratuite dès 50€",
        "JP": "¥5000以上で送料無料",
    }
    if info, exists := shipping[country]; exists {
        return info
    }
    return "International shipping available"
}

func getShippingCost(country string) float64 {
    costs := map[string]float64{
        "US": 5.99, "CA": 7.99, "GB": 4.99,
        "DE": 5.99, "FR": 5.99, "JP": 8.99,
    }
    if cost, exists := costs[country]; exists {
        return cost
    }
    return 15.99 // International rate
}

func getDeliveryTime(country string) string {
    times := map[string]string{
        "US": "2-3 business days", "CA": "3-5 business days",
        "GB": "1-2 business days", "DE": "2-3 business days",
        "FR": "2-3 business days", "JP": "3-5 business days",
    }
    if time, exists := times[country]; exists {
        return time
    }
    return "5-10 business days"
}

func getFreeShippingThreshold(country string) float64 {
    thresholds := map[string]float64{
        "US": 50.0, "CA": 75.0, "GB": 40.0,
        "DE": 50.0, "FR": 50.0, "JP": 5000.0,
    }
    if threshold, exists := thresholds[country]; exists {
        return threshold
    }
    return 100.0
}

func getExchangeRate(currency string) float64 {
    return convertPrice(1.0, currency)
}
```

### Analytics and Logging

```go
package geomiddleware

import (
    "time"
    "github.com/labstack/echo/v4"
    "github.com/labstack/echo/v4/middleware"
    "your-project/geohelper"
)

// GeoAnalyticsMiddleware logs geolocation data for analytics
func GeoAnalyticsMiddleware() echo.MiddlewareFunc {
    return middleware.LoggerWithConfig(middleware.LoggerConfig{
        Format: `${time_custom} | ${status} | ${latency_human} | ${remote_ip} | ${method} ${uri} | ` +
               `Country: ${header:X-User-Country} | Device: ${header:X-User-Device} | ` +
               `Browser: ${header:X-User-Browser} | Language: ${header:X-User-Language}` + "\n",
        CustomTimeFormat: "2006-01-02 15:04:05",
    })
}

// Custom analytics middleware
func CustomAnalyticsMiddleware() echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            start := time.Now()

            // Process request
            err := next(c)

            // Log analytics data
            geoInfo := geohelper.GetGeoInfo(c)
            duration := time.Since(start)

            // Create analytics event
            event := AnalyticsEvent{
                Timestamp:    start,
                Method:       c.Request().Method,
                Path:         c.Request().URL.Path,
                Country:      geoInfo.CountryCode,
                Device:       geoInfo.Device,
                Browser:      geoInfo.Browser,
                Language:     geoInfo.DefaultLanguage,
                IP:           geoInfo.IP,
                UserAgent:    geoInfo.UserAgent,
                ResponseTime: duration,
                StatusCode:   c.Response().Status,
                UserID:       getUserID(c), // Extract user ID if available
            }

            // Send to analytics service (async)
            go sendToAnalytics(event)

            return err
        }
    }
}

type AnalyticsEvent struct {
    Timestamp    time.Time     `json:"timestamp"`
    Method       string        `json:"method"`
    Path         string        `json:"path"`
    Country      string        `json:"country"`
    Device       string        `json:"device"`
    Browser      string        `json:"browser"`
    Language     string        `json:"language"`
    IP           string        `json:"ip"`
    UserAgent    string        `json:"user_agent"`
    ResponseTime time.Duration `json:"response_time"`
    StatusCode   int           `json:"status_code"`
    UserID       string        `json:"user_id,omitempty"`
}

func sendToAnalytics(event AnalyticsEvent) {
    // Implement your analytics service integration
    // Examples: send to database, send to external service, etc.
}

func getUserID(c echo.Context) string {
    // Extract user ID from JWT token, session, etc.
    return ""
}
```

## Testing with Echo

### Testing Handlers

```go
package main

import (
    "net/http"
    "net/http/httptest"
    "testing"
    "github.com/labstack/echo/v4"
    "github.com/rumendamyanov/go-geolocation"
    "github.com/stretchr/testify/assert"
)

func TestGeoHandler(t *testing.T) {
    e := echo.New()
    e.Use(geomiddleware.GeoLocationMiddleware())
    e.GET("/test", func(c echo.Context) error {
        country := geohelper.GetCountry(c)
        return c.JSON(http.StatusOK, map[string]interface{}{
            "country": country,
        })
    })

    // Test with simulated request
    req := geolocation.Simulate("DE", nil)
    rec := httptest.NewRecorder()

    e.ServeHTTP(rec, req)

    assert.Equal(t, http.StatusOK, rec.Code)
    assert.Contains(t, rec.Body.String(), `"country":"DE"`)
}

func TestGeoBlocking(t *testing.T) {
    e := echo.New()

    // Configure middleware to block specific country
    geoConfig := geomiddleware.GeoConfig{
        EnableBlocking:   true,
        BlockedCountries: []string{"XX"},
    }
    e.Use(geomiddleware.GeoLocationWithConfig(geoConfig))

    e.GET("/test", func(c echo.Context) error {
        return c.JSON(http.StatusOK, map[string]interface{}{
            "message": "success",
        })
    })

    // Test blocked country
    blockedReq := geolocation.Simulate("XX", nil)
    rec1 := httptest.NewRecorder()
    e.ServeHTTP(rec1, blockedReq)
    assert.Equal(t, http.StatusForbidden, rec1.Code)

    // Test allowed country
    allowedReq := geolocation.Simulate("US", nil)
    rec2 := httptest.NewRecorder()
    e.ServeHTTP(rec2, allowedReq)
    assert.Equal(t, http.StatusOK, rec2.Code)
}

func TestCountrySpecificRoute(t *testing.T) {
    e := echo.New()
    e.Use(geomiddleware.GeoLocationMiddleware())

    us := e.Group("/us", requireCountry("US"))
    us.GET("", func(c echo.Context) error {
        return c.JSON(http.StatusOK, map[string]interface{}{
            "message": "US site",
        })
    })

    // Test with US request
    usReq := geolocation.Simulate("US", nil)
    rec1 := httptest.NewRecorder()
    e.ServeHTTP(rec1, usReq)
    assert.Equal(t, http.StatusOK, rec1.Code)

    // Test with non-US request
    nonUSReq := geolocation.Simulate("CA", nil)
    rec2 := httptest.NewRecorder()
    e.ServeHTTP(rec2, nonUSReq)
    assert.Equal(t, http.StatusForbidden, rec2.Code)
}
```

## Performance Considerations

### Caching Middleware

```go
package geomiddleware

import (
    "sync"
    "time"
    "github.com/labstack/echo/v4"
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
func CachedGeoLocationMiddleware() echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            ip := c.RealIP()

            // Check cache first
            cacheMux.RLock()
            if cached, exists := geoCache[ip]; exists && time.Since(cached.Timestamp) < cacheTTL {
                // Use cached data
                c.Set("geoInfo", cached.GeoInfo)
                cacheMux.RUnlock()
                return next(c)
            }
            cacheMux.RUnlock()

            // Extract fresh data
            geoInfo := geolocation.GetGeoInfo(c.Request())

            // Cache the data
            cacheMux.Lock()
            geoCache[ip] = &CachedGeoData{
                GeoInfo:   geoInfo,
                Timestamp: time.Now(),
            }
            cacheMux.Unlock()

            // Set in context
            c.Set("geoInfo", geoInfo)

            return next(c)
        }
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

// Start cache cleanup goroutine
func StartCacheCleanup(interval time.Duration) {
    ticker := time.NewTicker(interval)
    go func() {
        for range ticker.C {
            CleanupCache()
        }
    }()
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
    "time"
)

type GeoConfig struct {
    EnableBlocking   bool
    BlockedCountries []string
    AllowedCountries []string
    CacheTTL         time.Duration
    AddHeaders       bool
    LogAnalytics     bool
    CleanupInterval  time.Duration
}

func LoadGeoConfig() GeoConfig {
    config := GeoConfig{
        EnableBlocking:  getBoolEnv("GEO_ENABLE_BLOCKING", false),
        CacheTTL:        getDurationEnv("GEO_CACHE_TTL", 5*time.Minute),
        AddHeaders:      getBoolEnv("GEO_ADD_HEADERS", true),
        LogAnalytics:    getBoolEnv("GEO_LOG_ANALYTICS", false),
        CleanupInterval: getDurationEnv("GEO_CLEANUP_INTERVAL", 10*time.Minute),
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

func getDurationEnv(key string, defaultValue time.Duration) time.Duration {
    if value := os.Getenv(key); value != "" {
        if parsed, err := time.ParseDuration(value); err == nil {
            return parsed
        }
    }
    return defaultValue
}
```

## Complete Example Application

```go
package main

import (
    "context"
    "net/http"
    "os"
    "os/signal"
    "time"
    "github.com/labstack/echo/v4"
    "github.com/labstack/echo/v4/middleware"
    "your-project/config"
    "your-project/geohelper"
    "your-project/geomiddleware"
)

func main() {
    // Load configuration
    geoConfig := config.LoadGeoConfig()

    // Create Echo instance
    e := echo.New()

    // Built-in middleware
    e.Use(middleware.Logger())
    e.Use(middleware.Recover())
    e.Use(middleware.CORS())

    // Geolocation middleware
    if geoConfig.CacheTTL > 0 {
        e.Use(geomiddleware.CachedGeoLocationMiddleware())
        geomiddleware.StartCacheCleanup(geoConfig.CleanupInterval)
    } else {
        e.Use(geomiddleware.GeoLocationMiddleware())
    }

    // Analytics middleware
    if geoConfig.LogAnalytics {
        e.Use(geomiddleware.CustomAnalyticsMiddleware())
    }

    // Setup routes
    setupRoutes(e)

    // Start server
    go func() {
        if err := e.Start(":8080"); err != nil && err != http.ErrServerClosed {
            e.Logger.Fatal("shutting down the server")
        }
    }()

    // Wait for interrupt signal to gracefully shutdown the server
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, os.Interrupt)
    <-quit

    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    if err := e.Shutdown(ctx); err != nil {
        e.Logger.Fatal(err)
    }
}

func setupRoutes(e *echo.Echo) {
    // Health check
    e.GET("/health", func(c echo.Context) error {
        return c.JSON(http.StatusOK, map[string]interface{}{
            "status": "healthy",
            "time":   time.Now(),
        })
    })

    // Main routes
    e.GET("/", homeHandler)
    e.GET("/geo", geoInfoHandler)

    // API routes
    api := e.Group("/api")
    api.GET("/location", locationAPIHandler)
    api.GET("/device", deviceAPIHandler)
    api.GET("/language", languageAPIHandler)
}

func homeHandler(c echo.Context) error {
    geoInfo := geohelper.GetGeoInfo(c)
    return c.JSON(http.StatusOK, map[string]interface{}{
        "message": "Hello from " + geoInfo.CountryCode,
        "country": geoInfo.CountryCode,
        "device":  geoInfo.Device,
    })
}

func geoInfoHandler(c echo.Context) error {
    return c.JSON(http.StatusOK, geohelper.GetGeoInfo(c))
}

func locationAPIHandler(c echo.Context) error {
    location := geohelper.GetLocation(c)
    return c.JSON(http.StatusOK, location)
}

func deviceAPIHandler(c echo.Context) error {
    client := geohelper.GetClient(c)
    return c.JSON(http.StatusOK, client)
}

func languageAPIHandler(c echo.Context) error {
    language := geohelper.GetLanguage(c)
    return c.JSON(http.StatusOK, language)
}
```

## Next Steps

- **[Fiber Integration](fiber-integration)** - Using with Fiber framework
- **[Production Deployment](production)** - Production setup and optimization
- **[Multi-language Websites](multilang-websites)** - Building multi-language sites
- **[Analytics Integration](analytics)** - Advanced analytics and tracking
- **[API Reference](api-reference)** - Complete API documentation
