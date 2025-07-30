# Basic Usage Examples

Simple, practical examples to help you understand and implement the core functionality of go-geolocation.

## Getting Started

### Minimal Example

The simplest way to get geolocation information:

```go
package main

import (
    "fmt"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

func handler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)
    fmt.Fprintf(w, "Hello from %s!", location.Country)
}

func main() {
    http.HandleFunc("/", handler)
    http.ListenAndServe(":8080", nil)
}
```

### Basic Information Extraction

Extract all basic geolocation information:

```go
func basicInfoHandler(w http.ResponseWriter, r *http.Request) {
    // Get location
    location := geolocation.FromRequest(r)

    // Get client information
    client := geolocation.ParseClientInfo(r)

    // Get language preferences
    language := geolocation.ParseLanguageInfo(r)

    // Display information
    fmt.Fprintf(w, "Location: %s (IP: %s)\n", location.Country, location.IP)
    fmt.Fprintf(w, "Browser: %s %s\n", client.BrowserName, client.BrowserVersion)
    fmt.Fprintf(w, "Device: %s\n", client.Device)
    fmt.Fprintf(w, "OS: %s\n", client.OS)
    fmt.Fprintf(w, "Language: %s\n", language.Default)
}
```

## Core Functions

### Location Detection

```go
func locationExample(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    fmt.Fprintf(w, "Country Code: %s\n", location.Country)
    fmt.Fprintf(w, "IP Address: %s\n", location.IP)

    // Handle empty country (development or missing headers)
    if location.Country == "" {
        fmt.Fprintf(w, "Country not detected - using simulation\n")

        // Use simulation for testing
        simulatedReq := geolocation.Simulate("US", nil)
        simulatedLocation := geolocation.FromRequest(simulatedReq)
        fmt.Fprintf(w, "Simulated Country: %s\n", simulatedLocation.Country)
    }
}
```

### Browser and Device Detection

```go
func deviceDetectionExample(w http.ResponseWriter, r *http.Request) {
    client := geolocation.ParseClientInfo(r)

    fmt.Fprintf(w, "=== Device Information ===\n")
    fmt.Fprintf(w, "Browser: %s\n", client.BrowserName)
    fmt.Fprintf(w, "Browser Version: %s\n", client.BrowserVersion)
    fmt.Fprintf(w, "Operating System: %s\n", client.OS)
    fmt.Fprintf(w, "Device Type: %s\n", client.Device)
    fmt.Fprintf(w, "User Agent: %s\n", client.UserAgent)

    // Device-specific logic
    switch client.Device {
    case "Mobile":
        fmt.Fprintf(w, "\n📱 Mobile-optimized experience")
    case "Tablet":
        fmt.Fprintf(w, "\n📱 Tablet-optimized experience")
    case "Desktop":
        fmt.Fprintf(w, "\n🖥️ Desktop experience")
    default:
        fmt.Fprintf(w, "\n🌐 Standard experience")
    }
}
```

### Language Preferences

```go
func languageExample(w http.ResponseWriter, r *http.Request) {
    language := geolocation.ParseLanguageInfo(r)

    fmt.Fprintf(w, "=== Language Preferences ===\n")
    fmt.Fprintf(w, "Primary Language: %s\n", language.Default)
    fmt.Fprintf(w, "All Languages: %v\n", language.Supported)
    fmt.Fprintf(w, "Quality Scores: %v\n", language.Quality)

    // Use language for content selection
    if language.Default != "" {
        content := getContentInLanguage(language.Default)
        fmt.Fprintf(w, "\nContent in %s: %s\n", language.Default, content)
    }
}

func getContentInLanguage(lang string) string {
    content := map[string]string{
        "en":    "Welcome to our website!",
        "fr":    "Bienvenue sur notre site web!",
        "de":    "Willkommen auf unserer Website!",
        "es":    "¡Bienvenido a nuestro sitio web!",
        "ja":    "私たちのウェブサイトへようこそ！",
    }

    // Try exact match first
    if text, exists := content[lang]; exists {
        return text
    }

    // Try language prefix (e.g., "en" for "en-US")
    if len(lang) >= 2 {
        if text, exists := content[lang[:2]]; exists {
            return text
        }
    }

    return content["en"] // Default to English
}
```

## Comprehensive Example

### Complete Information Handler

```go
func completeInfoHandler(w http.ResponseWriter, r *http.Request) {
    // Get comprehensive geolocation info
    geoInfo := geolocation.GetGeoInfo(r)

    w.Header().Set("Content-Type", "text/html; charset=utf-8")

    fmt.Fprintf(w, `
<!DOCTYPE html>
<html>
<head>
    <title>Geolocation Information</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        .info-box { margin: 20px 0; padding: 15px; border: 1px solid #ddd; border-radius: 5px; }
        .country { font-size: 24px; font-weight: bold; color: #0066cc; }
    </style>
</head>
<body>
    <h1>🌍 Your Information</h1>

    <div class="info-box">
        <h2>📍 Location</h2>
        <p class="country">%s</p>
        <p>IP Address: %s</p>
    </div>

    <div class="info-box">
        <h2>💻 Device</h2>
        <p>Browser: %s %s</p>
        <p>Operating System: %s</p>
        <p>Device Type: %s</p>
    </div>

    <div class="info-box">
        <h2>🗣️ Languages</h2>
        <p>Preferred: %s</p>
        <p>All: %v</p>
    </div>

    <div class="info-box">
        <h2>📱 Screen</h2>
        <p>Resolution: %dx%d</p>
    </div>
</body>
</html>`,
        geoInfo.CountryCode,
        geoInfo.IP,
        geoInfo.Browser,
        geoInfo.BrowserVersion,
        geoInfo.OS,
        geoInfo.Device,
        geoInfo.DefaultLanguage,
        geoInfo.AllLanguages,
        geoInfo.Resolution.Width,
        geoInfo.Resolution.Height,
    )
}
```

## JSON API Examples

### Simple JSON Response

```go
func jsonGeoHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    response := map[string]string{
        "country": location.Country,
        "ip":      location.IP,
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}
```

### Comprehensive JSON API

```go
type GeoResponse struct {
    Location *geolocation.Location     `json:"location"`
    Client   *geolocation.ClientInfo   `json:"client"`
    Language *geolocation.LanguageInfo `json:"language"`
    Timestamp time.Time                `json:"timestamp"`
}

func comprehensiveJSONHandler(w http.ResponseWriter, r *http.Request) {
    response := GeoResponse{
        Location:  geolocation.FromRequest(r),
        Client:    geolocation.ParseClientInfo(r),
        Language:  geolocation.ParseLanguageInfo(r),
        Timestamp: time.Now(),
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}
```

## Conditional Content

### Country-Specific Content

```go
func countrySpecificContent(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    switch location.Country {
    case "US":
        fmt.Fprintf(w, "🇺🇸 Welcome to our US site! Prices in USD.")
    case "CA":
        fmt.Fprintf(w, "🇨🇦 Welcome to our Canadian site! Prices in CAD.")
    case "GB":
        fmt.Fprintf(w, "🇬🇧 Welcome to our UK site! Prices in GBP.")
    case "DE":
        fmt.Fprintf(w, "🇩🇪 Willkommen auf unserer deutschen Website! Preise in EUR.")
    case "FR":
        fmt.Fprintf(w, "🇫🇷 Bienvenue sur notre site français! Prix en EUR.")
    case "JP":
        fmt.Fprintf(w, "🇯🇵 日本のサイトへようこそ！価格は円表示です。")
    default:
        fmt.Fprintf(w, "🌍 Welcome to our international site! Prices in USD.")
    }
}
```

### Device-Specific Content

```go
func deviceSpecificContent(w http.ResponseWriter, r *http.Request) {
    client := geolocation.ParseClientInfo(r)

    w.Header().Set("Content-Type", "text/html; charset=utf-8")

    switch client.Device {
    case "Mobile":
        fmt.Fprintf(w, `
        <h1>📱 Mobile Site</h1>
        <p>Optimized for mobile devices</p>
        <button style="font-size: 18px; padding: 15px;">Large Touch Button</button>
        `)
    case "Tablet":
        fmt.Fprintf(w, `
        <h1>📱 Tablet Site</h1>
        <p>Optimized for tablet devices</p>
        <div style="display: grid; grid-template-columns: 1fr 1fr;">
            <div>Left Column</div>
            <div>Right Column</div>
        </div>
        `)
    default:
        fmt.Fprintf(w, `
        <h1>🖥️ Desktop Site</h1>
        <p>Full desktop experience</p>
        <div style="display: grid; grid-template-columns: 1fr 2fr 1fr;">
            <div>Sidebar</div>
            <div>Main Content</div>
            <div>Sidebar</div>
        </div>
        `)
    }
}
```

## Error Handling

### Robust Error Handling

```go
func robustGeoHandler(w http.ResponseWriter, r *http.Request) {
    // Always handle potential nil or empty values
    location := geolocation.FromRequest(r)
    if location == nil {
        http.Error(w, "Unable to determine location", http.StatusServiceUnavailable)
        return
    }

    client := geolocation.ParseClientInfo(r)
    if client == nil {
        client = &geolocation.ClientInfo{
            BrowserName: "Unknown",
            Device:      "Unknown",
            OS:          "Unknown",
        }
    }

    // Provide fallbacks for empty values
    country := location.Country
    if country == "" {
        country = "Unknown"
    }

    ip := location.IP
    if ip == "" {
        ip = "Unknown"
    }

    browser := client.BrowserName
    if browser == "" {
        browser = "Unknown"
    }

    fmt.Fprintf(w, "Country: %s, IP: %s, Browser: %s", country, ip, browser)
}
```

### Development vs Production

```go
func environmentAwareHandler(w http.ResponseWriter, r *http.Request) {
    var location *geolocation.Location
    var mode string

    if geolocation.IsLocalDevelopment(r) {
        // Development: Use simulation
        simulatedReq := geolocation.Simulate("US", nil)
        location = geolocation.FromRequest(simulatedReq)
        mode = "Development (Simulated)"
    } else {
        // Production: Use real data
        location = geolocation.FromRequest(r)
        mode = "Production (Real)"
    }

    fmt.Fprintf(w, "Mode: %s\n", mode)
    fmt.Fprintf(w, "Country: %s\n", location.Country)
    fmt.Fprintf(w, "IP: %s\n", location.IP)
}
```

## Testing Examples

### Simple Testing

```go
func TestBasicGeolocation(t *testing.T) {
    // Test with simulation
    req := geolocation.Simulate("DE", nil)
    location := geolocation.FromRequest(req)

    if location.Country != "DE" {
        t.Errorf("Expected country DE, got %s", location.Country)
    }

    if location.IP == "" {
        t.Error("Expected IP address, got empty string")
    }
}

func TestClientDetection(t *testing.T) {
    // Create test request with specific User-Agent
    req := httptest.NewRequest("GET", "/", nil)
    req.Header.Set("User-Agent", "Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X)")

    client := geolocation.ParseClientInfo(req)

    if client.Device != "Mobile" {
        t.Errorf("Expected Mobile device, got %s", client.Device)
    }
}
```

### HTTP Handler Testing

```go
func TestGeoHandler(t *testing.T) {
    handler := http.HandlerFunc(basicInfoHandler)

    // Create test request
    req := httptest.NewRequest("GET", "/", nil)
    req.Header.Set("User-Agent", "Mozilla/5.0 (test)")

    // Create response recorder
    rr := httptest.NewRecorder()

    // Call handler
    handler.ServeHTTP(rr, req)

    // Check response
    if status := rr.Code; status != http.StatusOK {
        t.Errorf("Handler returned wrong status code: got %v want %v",
            status, http.StatusOK)
    }

    // Check response body contains expected content
    body := rr.Body.String()
    if !strings.Contains(body, "Browser:") {
        t.Error("Response should contain browser information")
    }
}
```

## Complete Server Example

```go
package main

import (
    "encoding/json"
    "fmt"
    "log"
    "net/http"
    "time"
    "github.com/rumendamyanov/go-geolocation"
)

func main() {
    // Setup routes
    http.HandleFunc("/", homeHandler)
    http.HandleFunc("/api/geo", apiHandler)
    http.HandleFunc("/info", infoHandler)
    http.HandleFunc("/health", healthHandler)

    fmt.Println("🌍 Geolocation server starting on :8080")
    fmt.Println("📍 Try: http://localhost:8080")
    fmt.Println("🔗 API: http://localhost:8080/api/geo")
    fmt.Println("ℹ️ Info: http://localhost:8080/info")

    log.Fatal(http.ListenAndServe(":8080", nil))
}

func homeHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    w.Header().Set("Content-Type", "text/html; charset=utf-8")
    fmt.Fprintf(w, `
<!DOCTYPE html>
<html>
<head>
    <title>Geolocation Demo</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
</head>
<body style="font-family: Arial, sans-serif; margin: 40px;">
    <h1>🌍 Hello from %s!</h1>
    <p>Your IP: %s</p>
    <p><a href="/api/geo">View JSON data</a> | <a href="/info">Detailed info</a></p>
</body>
</html>`, location.Country, location.IP)
}

func apiHandler(w http.ResponseWriter, r *http.Request) {
    geoInfo := geolocation.GetGeoInfo(r)

    w.Header().Set("Content-Type", "application/json")
    w.Header().Set("Access-Control-Allow-Origin", "*") // For CORS

    json.NewEncoder(w).Encode(geoInfo)
}

func infoHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)
    client := geolocation.ParseClientInfo(r)
    language := geolocation.ParseLanguageInfo(r)

    w.Header().Set("Content-Type", "text/plain; charset=utf-8")

    fmt.Fprintf(w, "=== Geolocation Information ===\n")
    fmt.Fprintf(w, "Country: %s\n", location.Country)
    fmt.Fprintf(w, "IP: %s\n", location.IP)
    fmt.Fprintf(w, "\n=== Client Information ===\n")
    fmt.Fprintf(w, "Browser: %s %s\n", client.BrowserName, client.BrowserVersion)
    fmt.Fprintf(w, "OS: %s\n", client.OS)
    fmt.Fprintf(w, "Device: %s\n", client.Device)
    fmt.Fprintf(w, "\n=== Language Information ===\n")
    fmt.Fprintf(w, "Preferred: %s\n", language.Default)
    fmt.Fprintf(w, "All: %v\n", language.Supported)

    if geolocation.IsLocalDevelopment(r) {
        fmt.Fprintf(w, "\n=== Development Mode ===\n")
        fmt.Fprintf(w, "Running in local development mode\n")
        fmt.Fprintf(w, "Data may be simulated\n")
    }
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]interface{}{
        "status":    "healthy",
        "timestamp": time.Now(),
        "module":    "go-geolocation",
    })
}
```

## Next Steps

After mastering these basic examples:

1. **[Local Development Simulation](simulation)** - Test with different countries
2. **[Language Negotiation](language-negotiation)** - Advanced multi-language support
3. **[Client Detection](client-detection)** - Detailed browser and device information
4. **[Framework Integration](nethttp-integration)** - Integrate with web frameworks

## Common Patterns

### Middleware Pattern

```go
func geoMiddleware(next http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // Extract geo data once
        location := geolocation.FromRequest(r)

        // Add to request context or headers
        r.Header.Set("X-User-Country", location.Country)

        next(w, r)
    }
}

// Usage
http.HandleFunc("/", geoMiddleware(myHandler))
```

### Caching Pattern

```go
var locationCache = make(map[string]*geolocation.Location)

func cachedLocationHandler(w http.ResponseWriter, r *http.Request) {
    ip := r.RemoteAddr

    if cached, exists := locationCache[ip]; exists {
        fmt.Fprintf(w, "Cached: %s", cached.Country)
        return
    }

    location := geolocation.FromRequest(r)
    locationCache[ip] = location

    fmt.Fprintf(w, "Fresh: %s", location.Country)
}
```
