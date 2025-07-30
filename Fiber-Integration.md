# Fiber Framework Integration

Complete guide for integrating go-geolocation with the Fiber web framework.

## Quick Start

### Basic Setup

```go
package main

import (
    "github.com/gofiber/fiber/v2"
    "github.com/rumendamyanov/go-geolocation"
)

func main() {
    app := fiber.New()

    // Simple route with geolocation
    app.Get("/", func(c *fiber.Ctx) error {
        location := geolocation.FromRequest(c.Context().Request())
        return c.JSON(fiber.Map{
            "message": "Hello from " + location.Country,
            "country": location.Country,
            "ip":      location.IP,
        })
    })

    app.Listen(":8080")
}
```

### Installation

```bash
go mod init your-project
go get github.com/gofiber/fiber/v2
go get github.com/rumendamyanov/go-geolocation
```

## Middleware Integration

### Geolocation Middleware

Create a reusable middleware that adds geolocation data to the Fiber context:

```go
package middleware

import (
    "github.com/gofiber/fiber/v2"
    "github.com/rumendamyanov/go-geolocation"
)

// GeoLocationMiddleware adds geolocation data to the Fiber context
func GeoLocationMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        // Extract geolocation data
        location := geolocation.FromRequest(c.Context().Request())
        client := geolocation.ParseClientInfo(c.Context().Request())
        language := geolocation.ParseLanguageInfo(c.Context().Request())

        // Add to locals (Fiber's context storage)
        c.Locals("location", location)
        c.Locals("client", client)
        c.Locals("language", language)

        // Add convenient headers
        c.Set("X-User-Country", location.Country)
        c.Set("X-User-Language", language.Default)

        return c.Next()
    }
}
```

### Using the Middleware

```go
package main

import (
    "github.com/gofiber/fiber/v2"
    "github.com/gofiber/fiber/v2/middleware/logger"
    "github.com/gofiber/fiber/v2/middleware/recover"
    "github.com/rumendamyanov/go-geolocation"
    "your-project/middleware"
)

func main() {
    app := fiber.New()

    // Built-in middleware
    app.Use(logger.New())
    app.Use(recover.New())

    // Apply geolocation middleware globally
    app.Use(middleware.GeoLocationMiddleware())

    // Routes can now access geolocation data from locals
    app.Get("/", homeHandler)
    app.Get("/api/geo", geoAPIHandler)
    app.Get("/user-info", userInfoHandler)

    app.Listen(":8080")
}

func homeHandler(c *fiber.Ctx) error {
    // Get location from locals
    location := c.Locals("location").(*geolocation.Location)

    return c.JSON(fiber.Map{
        "message": "Welcome from " + location.Country,
        "country": location.Country,
        "ip":      location.IP,
    })
}
```

## Advanced Middleware

### Enhanced Geolocation Middleware

```go
package middleware

import (
    "time"
    "github.com/gofiber/fiber/v2"
    "github.com/rumendamyanov/go-geolocation"
)

// Config for geolocation middleware
type GeoConfig struct {
    // Skip middleware if function returns true
    Skip func(*fiber.Ctx) bool

    // Enable response headers
    AddHeaders bool

    // Enable geo-blocking
    EnableBlocking bool

    // Blocked countries
    BlockedCountries []string

    // Allowed countries (if specified, only these are allowed)
    AllowedCountries []string

    // Custom error handler for blocked requests
    BlockedHandler fiber.Handler

    // Custom error response
    BlockedResponse interface{}
}

// Default configuration
var DefaultGeoConfig = GeoConfig{
    Skip:             nil,
    AddHeaders:       true,
    EnableBlocking:   false,
    BlockedCountries: []string{},
    AllowedCountries: []string{},
    BlockedHandler:   nil,
    BlockedResponse: fiber.Map{
        "error":   "Access denied",
        "message": "Geographic restriction",
    },
}

// Enhanced geolocation middleware with configuration
func GeoLocationWithConfig(config GeoConfig) fiber.Handler {
    // Set defaults
    if config.Skip == nil {
        config.Skip = func(c *fiber.Ctx) bool { return false }
    }
    if config.BlockedHandler == nil {
        config.BlockedHandler = func(c *fiber.Ctx) error {
            return c.Status(fiber.StatusForbidden).JSON(config.BlockedResponse)
        }
    }

    return func(c *fiber.Ctx) error {
        // Skip if configured
        if config.Skip(c) {
            return c.Next()
        }

        // Extract comprehensive geolocation data
        req := c.Context().Request()
        geoInfo := geolocation.GetGeoInfo(req)

        // Store in locals
        c.Locals("geoInfo", geoInfo)
        c.Locals("location", &geolocation.Location{
            Country: geoInfo.CountryCode,
            IP:      geoInfo.IP,
        })
        c.Locals("client", &geolocation.ClientInfo{
            BrowserName:    geoInfo.Browser,
            BrowserVersion: geoInfo.BrowserVersion,
            OS:             geoInfo.OS,
            Device:         geoInfo.Device,
            UserAgent:      geoInfo.UserAgent,
        })
        c.Locals("language", &geolocation.LanguageInfo{
            Default:   geoInfo.DefaultLanguage,
            Supported: geoInfo.AllLanguages,
        })
        c.Locals("country", geoInfo.CountryCode)
        c.Locals("ip", geoInfo.IP)

        // Add response headers if enabled
        if config.AddHeaders {
            c.Set("X-User-Country", geoInfo.CountryCode)
            c.Set("X-User-IP", geoInfo.IP)
            c.Set("X-User-Language", geoInfo.DefaultLanguage)
            c.Set("X-User-Device", geoInfo.Device)
            c.Set("X-User-Browser", geoInfo.Browser)
            c.Set("X-User-OS", geoInfo.OS)
            c.Set("X-Geo-Processed", time.Now().Format(time.RFC3339))
        }

        // Geo-blocking logic
        if config.EnableBlocking {
            country := geoInfo.CountryCode

            // Check blocked countries
            for _, blocked := range config.BlockedCountries {
                if country == blocked {
                    c.Locals("blocked_country", country)
                    c.Locals("block_reason", "Country blocked")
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
                    c.Locals("blocked_country", country)
                    c.Locals("block_reason", "Country not allowed")
                    return config.BlockedHandler(c)
                }
            }
        }

        return c.Next()
    }
}
```

### Using Enhanced Middleware

```go
func main() {
    app := fiber.New()

    // Configure geolocation middleware
    geoConfig := middleware.GeoConfig{
        AddHeaders:       true,
        EnableBlocking:   true,
        BlockedCountries: []string{"XX", "YY"}, // Replace with actual country codes
        Skip: func(c *fiber.Ctx) bool {
            // Skip for health check endpoints
            return c.Path() == "/health"
        },
        BlockedHandler: func(c *fiber.Ctx) error {
            return c.Status(fiber.StatusForbidden).JSON(fiber.Map{
                "error":     "Access denied",
                "country":   c.Locals("blocked_country"),
                "reason":    c.Locals("block_reason"),
                "message":   "This service is not available in your region",
                "support":   "contact@example.com",
            })
        },
    }

    // Apply configured middleware
    app.Use(middleware.GeoLocationWithConfig(geoConfig))

    // Routes
    app.Get("/", homeHandler)
    app.Get("/health", healthHandler)

    app.Listen(":8080")
}
```

## Helper Functions

### Context Helper Functions

Create utility functions to easily extract geolocation data from Fiber context:

```go
package geohelper

import (
    "github.com/gofiber/fiber/v2"
    "github.com/rumendamyanov/go-geolocation"
)

// GetLocation extracts location from Fiber context
func GetLocation(c *fiber.Ctx) *geolocation.Location {
    if location := c.Locals("location"); location != nil {
        return location.(*geolocation.Location)
    }
    // Fallback: extract directly
    return geolocation.FromRequest(c.Context().Request())
}

// GetClient extracts client info from Fiber context
func GetClient(c *fiber.Ctx) *geolocation.ClientInfo {
    if client := c.Locals("client"); client != nil {
        return client.(*geolocation.ClientInfo)
    }
    // Fallback: extract directly
    return geolocation.ParseClientInfo(c.Context().Request())
}

// GetLanguage extracts language info from Fiber context
func GetLanguage(c *fiber.Ctx) *geolocation.LanguageInfo {
    if language := c.Locals("language"); language != nil {
        return language.(*geolocation.LanguageInfo)
    }
    // Fallback: extract directly
    return geolocation.ParseLanguageInfo(c.Context().Request())
}

// GetGeoInfo extracts comprehensive geo info from Fiber context
func GetGeoInfo(c *fiber.Ctx) *geolocation.GeoInfo {
    if geoInfo := c.Locals("geoInfo"); geoInfo != nil {
        return geoInfo.(*geolocation.GeoInfo)
    }
    // Fallback: extract directly
    return geolocation.GetGeoInfo(c.Context().Request())
}

// GetCountry returns just the country code
func GetCountry(c *fiber.Ctx) string {
    if country := c.Locals("country"); country != nil {
        return country.(string)
    }
    location := GetLocation(c)
    return location.Country
}

// GetIP returns the client IP
func GetIP(c *fiber.Ctx) string {
    if ip := c.Locals("ip"); ip != nil {
        return ip.(string)
    }
    location := GetLocation(c)
    return location.IP
}

// IsCountry checks if user is from specific country
func IsCountry(c *fiber.Ctx, countryCode string) bool {
    return GetCountry(c) == countryCode
}

// IsMobile checks if user is on mobile device
func IsMobile(c *fiber.Ctx) bool {
    client := GetClient(c)
    return client.Device == "Mobile"
}

// IsDesktop checks if user is on desktop
func IsDesktop(c *fiber.Ctx) bool {
    client := GetClient(c)
    return client.Device == "Desktop"
}

// IsTablet checks if user is on tablet
func IsTablet(c *fiber.Ctx) bool {
    client := GetClient(c)
    return client.Device == "Tablet"
}

// GetDeviceType returns the device type
func GetDeviceType(c *fiber.Ctx) string {
    client := GetClient(c)
    return client.Device
}

// GetBrowser returns browser information
func GetBrowser(c *fiber.Ctx) (name, version string) {
    client := GetClient(c)
    return client.BrowserName, client.BrowserVersion
}

// GetOS returns operating system
func GetOS(c *fiber.Ctx) string {
    client := GetClient(c)
    return client.OS
}

// GetUserAgent returns the full user agent string
func GetUserAgent(c *fiber.Ctx) string {
    client := GetClient(c)
    return client.UserAgent
}
```

### Using Helper Functions

```go
package main

import (
    "github.com/gofiber/fiber/v2"
    "your-project/geohelper"
    "your-project/middleware"
)

func main() {
    app := fiber.New()
    app.Use(middleware.GeoLocationMiddleware())

    app.Get("/", func(c *fiber.Ctx) error {
        // Use helper functions
        country := geohelper.GetCountry(c)
        ip := geohelper.GetIP(c)
        isMobile := geohelper.IsMobile(c)
        browserName, browserVersion := geohelper.GetBrowser(c)

        return c.JSON(fiber.Map{
            "country":         country,
            "ip":              ip,
            "is_mobile":       isMobile,
            "browser_name":    browserName,
            "browser_version": browserVersion,
        })
    })

    app.Get("/welcome", welcomeHandler)
    app.Get("/api/full", fullAPIHandler)

    app.Listen(":8080")
}

func welcomeHandler(c *fiber.Ctx) error {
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

    return c.JSON(fiber.Map{
        "message": message,
        "country": geoInfo.CountryCode,
        "device":  geoInfo.Device,
    })
}

func fullAPIHandler(c *fiber.Ctx) error {
    return c.JSON(geohelper.GetGeoInfo(c))
}
```

## Route Groups and Geo-specific Routing

### Country-specific Route Groups

```go
func setupRoutes(app *fiber.App) {
    // Apply geolocation middleware
    app.Use(middleware.GeoLocationMiddleware())

    // API routes
    api := app.Group("/api")
    api.Get("/geo", geoAPIHandler)
    api.Get("/location", locationHandler)
    api.Get("/client", clientHandler)

    // Country-specific routes
    us := app.Group("/us", requireCountry("US"))
    us.Get("/", usHomeHandler)
    us.Get("/stores", usStoresHandler)
    us.Get("/support", usSupportHandler)

    eu := app.Group("/eu", requireCountryGroup([]string{"DE", "FR", "IT", "ES", "NL"}))
    eu.Get("/", euHomeHandler)
    eu.Get("/privacy", gdprHandler)
    eu.Get("/cookies", cookieConsentHandler)

    // Mobile-specific routes
    mobile := app.Group("/m", requireMobile())
    mobile.Get("/", mobileHomeHandler)
    mobile.Get("/app", appDownloadHandler)

    // Device-specific routing
    app.Get("/download", func(c *fiber.Ctx) error {
        if geohelper.IsMobile(c) {
            return c.Redirect("/m/app", fiber.StatusFound)
        }
        return desktopDownloadHandler(c)
    })
}

// Middleware to require specific country
func requireCountry(requiredCountry string) fiber.Handler {
    return func(c *fiber.Ctx) error {
        if !geohelper.IsCountry(c, requiredCountry) {
            return c.Status(fiber.StatusForbidden).JSON(fiber.Map{
                "error": "Access restricted to " + requiredCountry,
            })
        }
        return c.Next()
    }
}

// Middleware to require country from group
func requireCountryGroup(allowedCountries []string) fiber.Handler {
    return func(c *fiber.Ctx) error {
        country := geohelper.GetCountry(c)
        for _, allowed := range allowedCountries {
            if country == allowed {
                return c.Next()
            }
        }
        return c.Status(fiber.StatusForbidden).JSON(fiber.Map{
            "error": "Access restricted to specified regions",
        })
    }
}

// Middleware to require mobile device
func requireMobile() fiber.Handler {
    return func(c *fiber.Ctx) error {
        if !geohelper.IsMobile(c) {
            return c.Status(fiber.StatusForbidden).JSON(fiber.Map{
                "error": "Mobile-only endpoint",
            })
        }
        return c.Next()
    }
}

// Middleware to require desktop device
func requireDesktop() fiber.Handler {
    return func(c *fiber.Ctx) error {
        if !geohelper.IsDesktop(c) {
            return c.Status(fiber.StatusForbidden).JSON(fiber.Map{
                "error": "Desktop-only endpoint",
            })
        }
        return c.Next()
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
                "pt": "Bem-vindo ao nosso site!",
                "it": "Benvenuto nel nostro sito web!",
                "zh": "欢迎访问我们的网站！",
            },
            "products": {
                "en": "Our Products",
                "fr": "Nos Produits",
                "de": "Unsere Produkte",
                "es": "Nuestros Productos",
                "ja": "私たちの製品",
                "pt": "Nossos Produtos",
                "it": "I Nostri Prodotti",
                "zh": "我们的产品",
            },
            "contact": {
                "en": "Contact Us",
                "fr": "Contactez-nous",
                "de": "Kontakt",
                "es": "Contáctanos",
                "ja": "お問い合わせ",
                "pt": "Contate-nos",
                "it": "Contattaci",
                "zh": "联系我们",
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

func (cs *ContentService) LocalizedContentHandler(c *fiber.Ctx) error {
    language := geohelper.GetLanguage(c)

    return c.JSON(fiber.Map{
        "welcome":       cs.Get("welcome", language.Default),
        "products":      cs.Get("products", language.Default),
        "contact":       cs.Get("contact", language.Default),
        "language":      language.Default,
        "all_languages": language.Supported,
    })
}

// Middleware for automatic content localization
func (cs *ContentService) LocalizationMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        language := geohelper.GetLanguage(c)

        // Store content service and language in locals
        c.Locals("contentService", cs)
        c.Locals("currentLanguage", language.Default)

        return c.Next()
    }
}

// Helper function to get localized content from context
func GetLocalizedContent(c *fiber.Ctx, key string) string {
    if cs := c.Locals("contentService"); cs != nil {
        if lang := c.Locals("currentLanguage"); lang != nil {
            return cs.(*ContentService).Get(key, lang.(string))
        }
    }
    return key
}
```

## Real-world Examples

### E-commerce Application

```go
package main

import (
    "strconv"
    "github.com/gofiber/fiber/v2"
    "your-project/geohelper"
    "your-project/middleware"
)

type Product struct {
    ID          int     `json:"id"`
    Name        string  `json:"name"`
    Price       float64 `json:"price"`
    Currency    string  `json:"currency"`
    Available   bool    `json:"available"`
    Shipping    string  `json:"shipping"`
    TaxRate     float64 `json:"tax_rate"`
}

func main() {
    app := fiber.New(fiber.Config{
        JSONEncoder: json.Marshal,
        JSONDecoder: json.Unmarshal,
    })

    app.Use(middleware.GeoLocationMiddleware())

    // Product routes
    app.Get("/products", getProducts)
    app.Get("/product/:id", getProduct)
    app.Get("/shipping", getShippingInfo)
    app.Get("/currency", getCurrencyInfo)
    app.Get("/tax", getTaxInfo)

    app.Listen(":8080")
}

func getProducts(c *fiber.Ctx) error {
    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    products := []Product{
        {
            ID:        1,
            Name:      "Premium Widget",
            Price:     convertPrice(29.99, currency),
            Currency:  currency,
            Available: isAvailableInCountry(1, country),
            Shipping:  getShippingInfo(country),
            TaxRate:   getTaxRate(country),
        },
        {
            ID:        2,
            Name:      "Deluxe Widget",
            Price:     convertPrice(49.99, currency),
            Currency:  currency,
            Available: isAvailableInCountry(2, country),
            Shipping:  getShippingInfo(country),
            TaxRate:   getTaxRate(country),
        },
        {
            ID:        3,
            Name:      "Ultimate Widget",
            Price:     convertPrice(79.99, currency),
            Currency:  currency,
            Available: isAvailableInCountry(3, country),
            Shipping:  getShippingInfo(country),
            TaxRate:   getTaxRate(country),
        },
    }

    return c.JSON(fiber.Map{
        "products": products,
        "country":  country,
        "currency": currency,
        "total_products": len(products),
    })
}

func getProduct(c *fiber.Ctx) error {
    idStr := c.Params("id")
    id, err := strconv.Atoi(idStr)
    if err != nil {
        return c.Status(fiber.StatusBadRequest).JSON(fiber.Map{
            "error": "Invalid product ID",
        })
    }

    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    if !isAvailableInCountry(id, country) {
        return c.Status(fiber.StatusNotFound).JSON(fiber.Map{
            "error":   "Product not available in your region",
            "country": country,
            "product_id": id,
        })
    }

    basePrice := getBasePrice(id)
    finalPrice := convertPrice(basePrice, currency)
    taxRate := getTaxRate(country)

    product := Product{
        ID:        id,
        Name:      getProductName(id),
        Price:     finalPrice,
        Currency:  currency,
        Available: true,
        Shipping:  getShippingInfo(country),
        TaxRate:   taxRate,
    }

    return c.JSON(fiber.Map{
        "product":    product,
        "price_breakdown": fiber.Map{
            "base_price": finalPrice,
            "tax":        finalPrice * taxRate,
            "total":      finalPrice * (1 + taxRate),
        },
    })
}

func getShippingInfo(c *fiber.Ctx) error {
    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    shippingInfo := fiber.Map{
        "country":         country,
        "currency":        currency,
        "shipping_cost":   convertPrice(getShippingCost(country), currency),
        "delivery_time":   getDeliveryTime(country),
        "free_threshold":  convertPrice(getFreeShippingThreshold(country), currency),
        "methods":         getShippingMethods(country),
    }

    return c.JSON(shippingInfo)
}

func getCurrencyInfo(c *fiber.Ctx) error {
    country := geohelper.GetCountry(c)
    currency := getCurrencyForCountry(country)

    return c.JSON(fiber.Map{
        "country":       country,
        "currency":      currency,
        "symbol":        getCurrencySymbol(currency),
        "exchange_rate": getExchangeRate(currency),
        "decimal_places": getCurrencyDecimals(currency),
    })
}

func getTaxInfo(c *fiber.Ctx) error {
    country := geohelper.GetCountry(c)

    return c.JSON(fiber.Map{
        "country":  country,
        "tax_rate": getTaxRate(country),
        "tax_name": getTaxName(country),
        "included": isTaxIncluded(country),
    })
}

// Helper functions
func getCurrencyForCountry(country string) string {
    currencies := map[string]string{
        "US": "USD", "CA": "CAD", "GB": "GBP",
        "DE": "EUR", "FR": "EUR", "IT": "EUR", "ES": "EUR", "NL": "EUR",
        "JP": "JPY", "AU": "AUD", "BR": "BRL", "MX": "MXN",
        "IN": "INR", "CN": "CNY", "KR": "KRW", "SG": "SGD",
    }
    if currency, exists := currencies[country]; exists {
        return currency
    }
    return "USD"
}

func getCurrencySymbol(currency string) string {
    symbols := map[string]string{
        "USD": "$", "CAD": "C$", "GBP": "£", "EUR": "€",
        "JPY": "¥", "AUD": "A$", "BRL": "R$", "MXN": "MX$",
        "INR": "₹", "CNY": "¥", "KRW": "₩", "SGD": "S$",
    }
    if symbol, exists := symbols[currency]; exists {
        return symbol
    }
    return "$"
}

func getCurrencyDecimals(currency string) int {
    // Currencies that don't use decimal places
    if currency == "JPY" || currency == "KRW" {
        return 0
    }
    return 2
}

func convertPrice(basePrice float64, currency string) float64 {
    rates := map[string]float64{
        "USD": 1.0, "CAD": 1.25, "GBP": 0.75, "EUR": 0.85,
        "JPY": 110.0, "AUD": 1.35, "BRL": 5.0, "MXN": 20.0,
        "INR": 75.0, "CNY": 6.5, "KRW": 1200.0, "SGD": 1.35,
    }
    if rate, exists := rates[currency]; exists {
        return basePrice * rate
    }
    return basePrice
}

func getTaxRate(country string) float64 {
    taxRates := map[string]float64{
        "US": 0.08, "CA": 0.13, "GB": 0.20,
        "DE": 0.19, "FR": 0.20, "IT": 0.22, "ES": 0.21,
        "JP": 0.10, "AU": 0.10, "BR": 0.20,
    }
    if rate, exists := taxRates[country]; exists {
        return rate
    }
    return 0.0
}

func getTaxName(country string) string {
    taxNames := map[string]string{
        "US": "Sales Tax", "CA": "HST/GST", "GB": "VAT",
        "DE": "MwSt", "FR": "TVA", "IT": "IVA", "ES": "IVA",
        "JP": "消費税", "AU": "GST", "BR": "ICMS",
    }
    if name, exists := taxNames[country]; exists {
        return name
    }
    return "Tax"
}

func isTaxIncluded(country string) bool {
    // In most countries outside US/CA, tax is included in price
    return country != "US" && country != "CA"
}

func getBasePrice(productID int) float64 {
    prices := map[int]float64{
        1: 29.99,
        2: 49.99,
        3: 79.99,
    }
    if price, exists := prices[productID]; exists {
        return price
    }
    return 0.0
}

func getProductName(productID int) string {
    names := map[int]string{
        1: "Premium Widget",
        2: "Deluxe Widget",
        3: "Ultimate Widget",
    }
    if name, exists := names[productID]; exists {
        return name
    }
    return "Unknown Product"
}

func isAvailableInCountry(productID int, country string) bool {
    // Mock availability logic
    restrictedProducts := map[int][]string{
        1: {"XX", "YY"}, // Product 1 not available in XX, YY
        3: {"ZZ"},       // Product 3 not available in ZZ
    }
    if restricted, exists := restrictedProducts[productID]; exists {
        for _, restrictedCountry := range restricted {
            if country == restrictedCountry {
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
        "AU": "Free shipping over A$60",
        "BR": "Frete grátis acima de R$150",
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
        "AU": 8.99, "BR": 12.99,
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
        "AU": "3-5 business days", "BR": "5-7 business days",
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
        "AU": 60.0, "BR": 150.0,
    }
    if threshold, exists := thresholds[country]; exists {
        return threshold
    }
    return 100.0
}

func getShippingMethods(country string) []string {
    methods := map[string][]string{
        "US": {"Standard", "Express", "Next Day"},
        "CA": {"Standard", "Express"},
        "GB": {"Standard", "Express", "Next Day"},
        "DE": {"Standard", "Express"},
        "FR": {"Standard", "Express"},
        "JP": {"Standard", "Express"},
        "AU": {"Standard", "Express"},
        "BR": {"Standard"},
    }
    if method, exists := methods[country]; exists {
        return method
    }
    return []string{"International"}
}

func getExchangeRate(currency string) float64 {
    return convertPrice(1.0, currency)
}
```

## Analytics and Logging

### Analytics Middleware

```go
package middleware

import (
    "time"
    "github.com/gofiber/fiber/v2"
    "your-project/geohelper"
)

// GeoAnalyticsMiddleware logs geolocation data for analytics
func GeoAnalyticsMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        start := time.Now()

        // Process request
        err := c.Next()

        // Log analytics data
        geoInfo := geohelper.GetGeoInfo(c)
        duration := time.Since(start)

        // Create analytics event
        event := AnalyticsEvent{
            Timestamp:    start,
            Method:       c.Method(),
            Path:         c.Path(),
            Country:      geoInfo.CountryCode,
            Device:       geoInfo.Device,
            Browser:      geoInfo.Browser,
            Language:     geoInfo.DefaultLanguage,
            IP:           geoInfo.IP,
            UserAgent:    geoInfo.UserAgent,
            ResponseTime: duration,
            StatusCode:   c.Response().StatusCode(),
            UserID:       getUserID(c), // Extract user ID if available
            Route:        c.Route().Path,
        }

        // Send to analytics service (async)
        go sendToAnalytics(event)

        return err
    }
}

type AnalyticsEvent struct {
    Timestamp    time.Time     `json:"timestamp"`
    Method       string        `json:"method"`
    Path         string        `json:"path"`
    Route        string        `json:"route"`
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

func getUserID(c *fiber.Ctx) string {
    // Extract user ID from JWT token, session, etc.
    if userID := c.Locals("userID"); userID != nil {
        return userID.(string)
    }
    return ""
}
```

## Testing with Fiber

### Testing Handlers

```go
package main

import (
    "io"
    "net/http"
    "testing"
    "github.com/gofiber/fiber/v2"
    "github.com/rumendamyanov/go-geolocation"
    "github.com/stretchr/testify/assert"
)

func TestGeoHandler(t *testing.T) {
    app := fiber.New()
    app.Use(middleware.GeoLocationMiddleware())
    app.Get("/test", func(c *fiber.Ctx) error {
        country := geohelper.GetCountry(c)
        return c.JSON(fiber.Map{"country": country})
    })

    // Test with simulated request
    req := geolocation.Simulate("DE", nil)

    resp, err := app.Test(req)
    assert.NoError(t, err)
    assert.Equal(t, http.StatusOK, resp.StatusCode)

    body, err := io.ReadAll(resp.Body)
    assert.NoError(t, err)
    assert.Contains(t, string(body), `"country":"DE"`)
}

func TestGeoBlocking(t *testing.T) {
    app := fiber.New()

    // Configure middleware to block specific country
    geoConfig := middleware.GeoConfig{
        EnableBlocking:   true,
        BlockedCountries: []string{"XX"},
    }
    app.Use(middleware.GeoLocationWithConfig(geoConfig))

    app.Get("/test", func(c *fiber.Ctx) error {
        return c.JSON(fiber.Map{"message": "success"})
    })

    // Test blocked country
    blockedReq := geolocation.Simulate("XX", nil)
    resp1, err := app.Test(blockedReq)
    assert.NoError(t, err)
    assert.Equal(t, http.StatusForbidden, resp1.StatusCode)

    // Test allowed country
    allowedReq := geolocation.Simulate("US", nil)
    resp2, err := app.Test(allowedReq)
    assert.NoError(t, err)
    assert.Equal(t, http.StatusOK, resp2.StatusCode)
}

func TestCountrySpecificRoute(t *testing.T) {
    app := fiber.New()
    app.Use(middleware.GeoLocationMiddleware())

    us := app.Group("/us", requireCountry("US"))
    us.Get("/", func(c *fiber.Ctx) error {
        return c.JSON(fiber.Map{"message": "US site"})
    })

    // Test with US request
    usReq := geolocation.Simulate("US", nil)
    resp1, err := app.Test(usReq)
    assert.NoError(t, err)
    assert.Equal(t, http.StatusOK, resp1.StatusCode)

    // Test with non-US request
    nonUSReq := geolocation.Simulate("CA", nil)
    resp2, err := app.Test(nonUSReq)
    assert.NoError(t, err)
    assert.Equal(t, http.StatusForbidden, resp2.StatusCode)
}

func TestMobileDetection(t *testing.T) {
    app := fiber.New()
    app.Use(middleware.GeoLocationMiddleware())

    app.Get("/device", func(c *fiber.Ctx) error {
        return c.JSON(fiber.Map{
            "is_mobile":  geohelper.IsMobile(c),
            "is_desktop": geohelper.IsDesktop(c),
            "device":     geohelper.GetDeviceType(c),
        })
    })

    // Test with mobile user agent
    mobileReq := geolocation.Simulate("US", &geolocation.SimulateOptions{
        UserAgent: "Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X)",
    })

    resp, err := app.Test(mobileReq)
    assert.NoError(t, err)
    assert.Equal(t, http.StatusOK, resp.StatusCode)

    body, err := io.ReadAll(resp.Body)
    assert.NoError(t, err)
    assert.Contains(t, string(body), `"is_mobile":true`)
    assert.Contains(t, string(body), `"device":"Mobile"`)
}
```

## Performance Considerations

### Caching Middleware

```go
package middleware

import (
    "sync"
    "time"
    "github.com/gofiber/fiber/v2"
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
func CachedGeoLocationMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        ip := c.IP()

        // Check cache first
        cacheMux.RLock()
        if cached, exists := geoCache[ip]; exists && time.Since(cached.Timestamp) < cacheTTL {
            // Use cached data
            c.Locals("geoInfo", cached.GeoInfo)
            cacheMux.RUnlock()
            return c.Next()
        }
        cacheMux.RUnlock()

        // Extract fresh data
        geoInfo := geolocation.GetGeoInfo(c.Context().Request())

        // Cache the data
        cacheMux.Lock()
        geoCache[ip] = &CachedGeoData{
            GeoInfo:   geoInfo,
            Timestamp: time.Now(),
        }
        cacheMux.Unlock()

        // Set in locals
        c.Locals("geoInfo", geoInfo)

        return c.Next()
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
    MaxCacheSize     int
}

func LoadGeoConfig() GeoConfig {
    config := GeoConfig{
        EnableBlocking:  getBoolEnv("GEO_ENABLE_BLOCKING", false),
        CacheTTL:        getDurationEnv("GEO_CACHE_TTL", 5*time.Minute),
        AddHeaders:      getBoolEnv("GEO_ADD_HEADERS", true),
        LogAnalytics:    getBoolEnv("GEO_LOG_ANALYTICS", false),
        CleanupInterval: getDurationEnv("GEO_CLEANUP_INTERVAL", 10*time.Minute),
        MaxCacheSize:    getIntEnv("GEO_MAX_CACHE_SIZE", 10000),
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
    "log"
    "os"
    "os/signal"
    "time"
    "github.com/gofiber/fiber/v2"
    "github.com/gofiber/fiber/v2/middleware/cors"
    "github.com/gofiber/fiber/v2/middleware/logger"
    "github.com/gofiber/fiber/v2/middleware/recover"
    "your-project/config"
    "your-project/geohelper"
    "your-project/middleware"
)

func main() {
    // Load configuration
    geoConfig := config.LoadGeoConfig()

    // Create Fiber app
    app := fiber.New(fiber.Config{
        Prefork:       false,
        CaseSensitive: true,
        StrictRouting: false,
        ServerHeader:  "Fiber",
        AppName:       "Geolocation App v1.0.0",
    })

    // Built-in middleware
    app.Use(logger.New())
    app.Use(recover.New())
    app.Use(cors.New())

    // Geolocation middleware
    if geoConfig.CacheTTL > 0 {
        app.Use(middleware.CachedGeoLocationMiddleware())
        middleware.StartCacheCleanup(geoConfig.CleanupInterval)
    } else {
        app.Use(middleware.GeoLocationMiddleware())
    }

    // Analytics middleware
    if geoConfig.LogAnalytics {
        app.Use(middleware.GeoAnalyticsMiddleware())
    }

    // Setup routes
    setupRoutes(app)

    // Start server in a goroutine
    go func() {
        if err := app.Listen(":8080"); err != nil {
            log.Printf("Server startup error: %v", err)
        }
    }()

    // Wait for interrupt signal to gracefully shutdown the server
    c := make(chan os.Signal, 1)
    signal.Notify(c, os.Interrupt)
    <-c

    log.Println("Gracefully shutting down...")
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    _ = app.ShutdownWithContext(ctx)
}

func setupRoutes(app *fiber.App) {
    // Health check
    app.Get("/health", func(c *fiber.Ctx) error {
        return c.JSON(fiber.Map{
            "status": "healthy",
            "time":   time.Now(),
        })
    })

    // Main routes
    app.Get("/", homeHandler)
    app.Get("/geo", geoInfoHandler)

    // API routes
    api := app.Group("/api")
    api.Get("/location", locationAPIHandler)
    api.Get("/device", deviceAPIHandler)
    api.Get("/language", languageAPIHandler)
    api.Get("/full", fullGeoAPIHandler)

    // Static files
    app.Static("/", "./public")
}

func homeHandler(c *fiber.Ctx) error {
    geoInfo := geohelper.GetGeoInfo(c)
    return c.JSON(fiber.Map{
        "message": "Hello from " + geoInfo.CountryCode,
        "country": geoInfo.CountryCode,
        "device":  geoInfo.Device,
        "time":    time.Now(),
    })
}

func geoInfoHandler(c *fiber.Ctx) error {
    return c.JSON(geohelper.GetGeoInfo(c))
}

func locationAPIHandler(c *fiber.Ctx) error {
    location := geohelper.GetLocation(c)
    return c.JSON(location)
}

func deviceAPIHandler(c *fiber.Ctx) error {
    client := geohelper.GetClient(c)
    return c.JSON(client)
}

func languageAPIHandler(c *fiber.Ctx) error {
    language := geohelper.GetLanguage(c)
    return c.JSON(language)
}

func fullGeoAPIHandler(c *fiber.Ctx) error {
    geoInfo := geohelper.GetGeoInfo(c)
    location := geohelper.GetLocation(c)
    client := geohelper.GetClient(c)
    language := geohelper.GetLanguage(c)

    return c.JSON(fiber.Map{
        "geo_info": geoInfo,
        "location": location,
        "client":   client,
        "language": language,
        "metadata": fiber.Map{
            "timestamp": time.Now(),
            "ip":        c.IP(),
            "user_agent": c.Get("User-Agent"),
        },
    })
}
```

## Next Steps

- **[Configuration Guide](configuration)** - Advanced configuration options
- **[Production Deployment](production)** - Production setup and optimization
- **[Multi-language Websites](multilang-websites)** - Building multi-language sites
- **[Analytics Integration](analytics)** - Advanced analytics and tracking
- **[API Reference](api-reference)** - Complete API documentation
