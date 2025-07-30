# Quick Start Guide

Get up and running with go-geolocation in just a few minutes. This guide covers the essential steps to integrate geolocation functionality into your Go application.

## Installation

Install the module using Go modules:

```sh
go get github.com/rumendamyanov/go-geolocation
```

## Basic Usage

### 1. Import the Package

```go
import "github.com/rumendamyanov/go-geolocation"
```

### 2. Simple HTTP Handler

Here's a minimal example that extracts and displays geolocation information:

```go
package main

import (
    "fmt"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

func geoHandler(w http.ResponseWriter, r *http.Request) {
    // Extract geolocation data
    location := geolocation.FromRequest(r)

    // Display basic information
    fmt.Fprintf(w, "Your IP: %s\n", location.IP)
    fmt.Fprintf(w, "Your Country: %s\n", location.Country)
}

func main() {
    http.HandleFunc("/geo", geoHandler)
    fmt.Println("Server starting on :8080")
    http.ListenAndServe(":8080", nil)
}
```

### 3. Enhanced Information

Get comprehensive client information including browser, OS, and device details:

```go
func enhancedHandler(w http.ResponseWriter, r *http.Request) {
    // Get all available information
    location := geolocation.FromRequest(r)
    clientInfo := geolocation.ParseClientInfo(r)
    languageInfo := geolocation.ParseLanguageInfo(r)

    // Display comprehensive information
    fmt.Fprintf(w, "=== Geolocation Info ===\n")
    fmt.Fprintf(w, "IP: %s\n", location.IP)
    fmt.Fprintf(w, "Country: %s\n", location.Country)

    fmt.Fprintf(w, "\n=== Client Info ===\n")
    fmt.Fprintf(w, "Browser: %s %s\n", clientInfo.BrowserName, clientInfo.BrowserVersion)
    fmt.Fprintf(w, "OS: %s\n", clientInfo.OS)
    fmt.Fprintf(w, "Device: %s\n", clientInfo.Device)

    fmt.Fprintf(w, "\n=== Language Info ===\n")
    fmt.Fprintf(w, "Preferred Language: %s\n", languageInfo.Default)
    fmt.Fprintf(w, "All Languages: %v\n", languageInfo.Supported)
}
```

## Local Development

When developing locally (without Cloudflare), you can simulate different countries:

```go
func developmentHandler(w http.ResponseWriter, r *http.Request) {
    // Check if running in local development
    if geolocation.IsLocalDevelopment(r) {
        fmt.Fprintf(w, "🚧 Local Development Mode\n\n")

        // Simulate a German user for testing
        simulatedRequest := geolocation.Simulate("DE", nil)
        location := geolocation.FromRequest(simulatedRequest)

        fmt.Fprintf(w, "Simulated Location:\n")
        fmt.Fprintf(w, "Country: %s\n", location.Country)
        fmt.Fprintf(w, "IP: %s\n", location.IP)
    } else {
        // Production mode with real Cloudflare data
        location := geolocation.FromRequest(r)
        fmt.Fprintf(w, "Real Location: %s\n", location.Country)
    }
}
```

## Complete Example Server

Here's a complete example that demonstrates all basic features:

```go
package main

import (
    "encoding/json"
    "fmt"
    "log"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

// Response structure for JSON output
type GeoResponse struct {
    Location *geolocation.Location     `json:"location"`
    Client   *geolocation.ClientInfo   `json:"client"`
    Language *geolocation.LanguageInfo `json:"language"`
    Mode     string                    `json:"mode"`
}

func main() {
    // HTML endpoint
    http.HandleFunc("/", htmlHandler)

    // JSON API endpoint
    http.HandleFunc("/api/geo", jsonHandler)

    // Development simulation endpoint
    http.HandleFunc("/simulate", simulateHandler)

    fmt.Println("🌍 Geolocation server starting...")
    fmt.Println("📱 Visit: http://localhost:8080")
    fmt.Println("🔗 API: http://localhost:8080/api/geo")
    fmt.Println("🧪 Simulate: http://localhost:8080/simulate")

    log.Fatal(http.ListenAndServe(":8080", nil))
}

func htmlHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)
    client := geolocation.ParseClientInfo(r)
    language := geolocation.ParseLanguageInfo(r)

    mode := "Production"
    if geolocation.IsLocalDevelopment(r) {
        mode = "Local Development"
    }

    w.Header().Set("Content-Type", "text/html; charset=utf-8")
    fmt.Fprintf(w, `
<!DOCTYPE html>
<html>
<head>
    <title>Geolocation Demo</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        .section { margin: 20px 0; padding: 15px; border: 1px solid #ddd; border-radius: 5px; }
        .mode { color: %s; font-weight: bold; }
    </style>
</head>
<body>
    <h1>🌍 Geolocation Information</h1>

    <div class="section">
        <h2>Mode</h2>
        <p class="mode">%s</p>
    </div>

    <div class="section">
        <h2>📍 Location</h2>
        <p><strong>IP:</strong> %s</p>
        <p><strong>Country:</strong> %s</p>
    </div>

    <div class="section">
        <h2>💻 Client Information</h2>
        <p><strong>Browser:</strong> %s %s</p>
        <p><strong>OS:</strong> %s</p>
        <p><strong>Device:</strong> %s</p>
    </div>

    <div class="section">
        <h2>🗣️ Language Preferences</h2>
        <p><strong>Preferred:</strong> %s</p>
        <p><strong>All Languages:</strong> %v</p>
    </div>

    <div class="section">
        <h2>🔗 API Links</h2>
        <p><a href="/api/geo">JSON API</a> | <a href="/simulate">Simulate Countries</a></p>
    </div>
</body>
</html>`,
        func() string { if mode == "Local Development" { return "#ff6600" } else { return "#00aa00" } }(),
        mode,
        location.IP,
        location.Country,
        client.BrowserName, client.BrowserVersion,
        client.OS,
        client.Device,
        language.Default,
        language.Supported,
    )
}

func jsonHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)
    client := geolocation.ParseClientInfo(r)
    language := geolocation.ParseLanguageInfo(r)

    mode := "production"
    if geolocation.IsLocalDevelopment(r) {
        mode = "development"
    }

    response := GeoResponse{
        Location: location,
        Client:   client,
        Language: language,
        Mode:     mode,
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}

func simulateHandler(w http.ResponseWriter, r *http.Request) {
    countries := geolocation.GetAvailableCountries()

    w.Header().Set("Content-Type", "text/html; charset=utf-8")
    fmt.Fprintf(w, `
<!DOCTYPE html>
<html>
<head>
    <title>Country Simulation</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        .country { margin: 10px 0; padding: 10px; border: 1px solid #ddd; border-radius: 3px; }
    </style>
</head>
<body>
    <h1>🧪 Country Simulation</h1>
    <p>Available countries for simulation:</p>`)

    for _, country := range countries {
        req := geolocation.Simulate(country, nil)
        location := geolocation.FromRequest(req)
        client := geolocation.ParseClientInfo(req)

        fmt.Fprintf(w, `
    <div class="country">
        <h3>%s</h3>
        <p><strong>IP:</strong> %s</p>
        <p><strong>Browser:</strong> %s</p>
        <p><strong>Device:</strong> %s</p>
    </div>`, country, location.IP, client.BrowserName, client.Device)
    }

    fmt.Fprintf(w, `
    <p><a href="/">← Back to Main Demo</a></p>
</body>
</html>`)
}
```

## Next Steps

Now that you have the basics working, explore these advanced topics:

1. **[Framework Integration](../wiki/)** - Integrate with Gin, Echo, or Fiber
2. **[Local Development Simulation](simulation)** - Advanced testing capabilities
3. **[Language Negotiation](language-negotiation)** - Multi-language support
4. **[Production Setup](production)** - Deploy with Cloudflare

## Common Issues

### No Country Detected
If you're getting empty country codes:
- In development: Use simulation features
- In production: Ensure Cloudflare is properly configured
- Check [troubleshooting guide](troubleshooting) for detailed solutions

### Missing Client Information
If browser/OS detection isn't working:
- Verify User-Agent headers are being sent
- Check for proxy/CDN header modifications
- See [client detection guide](client-detection) for details

## Need Help?

- 📖 [Complete API Reference](api-reference)
- 🐛 [Troubleshooting Guide](troubleshooting)
- 💬 [GitHub Issues](https://github.com/RumenDamyanov/go-geolocation/issues)
- 📧 [Security Issues](../blob/master/SECURITY.md)
