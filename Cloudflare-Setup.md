# Cloudflare Setup Guide

Complete guide for configuring Cloudflare to work optimally with go-geolocation.

## Table of Contents

- [Overview](#overview)
- [Cloudflare Headers](#cloudflare-headers)
- [DNS Configuration](#dns-configuration)
- [Page Rules](#page-rules)
- [Workers Integration](#workers-integration)
- [Security Settings](#security-settings)
- [Performance Optimization](#performance-optimization)
- [Testing Configuration](#testing-configuration)
- [Troubleshooting](#troubleshooting)

## Overview

Cloudflare automatically provides geolocation headers that go-geolocation uses to determine user location and IP information. This guide shows how to configure Cloudflare for optimal performance and reliability.

### What Cloudflare Provides

Cloudflare automatically adds these headers to requests:

- `CF-IPCountry` - Two-letter country code (ISO 3166-1 alpha-2)
- `CF-Connecting-IP` - Original client IP address
- `CF-Ray` - Unique request identifier
- `CF-Visitor` - Protocol information (HTTP/HTTPS)

### Benefits of Using Cloudflare

1. **Global Coverage** - 275+ cities worldwide
2. **High Accuracy** - IP geolocation database updated regularly
3. **Performance** - Headers added at edge, no additional lookups needed
4. **Security** - DDoS protection and WAF included
5. **Reliability** - 99.99% uptime SLA

## Cloudflare Headers

### Required Headers

go-geolocation primarily uses these Cloudflare headers:

```http
CF-IPCountry: US
CF-Connecting-IP: 203.0.113.1
```

### Complete Header Reference

```http
# Geolocation
CF-IPCountry: US               # Country code (primary)
CF-IPContinent: NA             # Continent code
CF-IPCountryName: United States # Full country name

# IP Information
CF-Connecting-IP: 203.0.113.1  # Original client IP
CF-True-Client-IP: 203.0.113.1 # Alternative client IP header

# Request Information
CF-Ray: 6f4c2d7e5f3a2b1c-SJC    # Unique request ID
CF-Visitor: {"scheme":"https"}   # Protocol information
CF-Request-ID: 6f4c2d7e5f3a2b1c # Alternative request ID

# Edge Information
CF-Colo: SJC                    # Cloudflare data center
CF-Metal: premium               # Service tier
```

### Header Verification

Test that headers are being passed correctly:

```go
package main

import (
    "fmt"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

func debugHandler(w http.ResponseWriter, r *http.Request) {
    // Check Cloudflare headers
    country := r.Header.Get("CF-IPCountry")
    ip := r.Header.Get("CF-Connecting-IP")
    ray := r.Header.Get("CF-Ray")

    fmt.Fprintf(w, "=== Cloudflare Headers ===\n")
    fmt.Fprintf(w, "CF-IPCountry: %s\n", country)
    fmt.Fprintf(w, "CF-Connecting-IP: %s\n", ip)
    fmt.Fprintf(w, "CF-Ray: %s\n", ray)

    // Test go-geolocation
    location := geolocation.FromRequest(r)
    fmt.Fprintf(w, "\n=== go-geolocation Results ===\n")
    fmt.Fprintf(w, "Country: %s\n", location.Country)
    fmt.Fprintf(w, "IP: %s\n", location.IP)

    // Show all headers for debugging
    fmt.Fprintf(w, "\n=== All Headers ===\n")
    for name, values := range r.Header {
        for _, value := range values {
            fmt.Fprintf(w, "%s: %s\n", name, value)
        }
    }
}

func main() {
    http.HandleFunc("/debug", debugHandler)
    fmt.Println("Debug server running on :8080")
    http.ListenAndServe(":8080", nil)
}
```

## DNS Configuration

### Basic DNS Setup

1. **Add your domain to Cloudflare**
   ```bash
   # Add domain in Cloudflare dashboard
   # Update nameservers at your registrar
   ```

2. **DNS Records**
   ```
   Type: A
   Name: @
   Value: YOUR_SERVER_IP
   Proxy: Enabled (Orange Cloud)

   Type: CNAME
   Name: www
   Value: yourdomain.com
   Proxy: Enabled (Orange Cloud)
   ```

3. **Subdomain Setup**
   ```
   Type: A
   Name: api
   Value: YOUR_API_SERVER_IP
   Proxy: Enabled

   Type: A
   Name: geo
   Value: YOUR_GEO_SERVER_IP
   Proxy: Enabled
   ```

### SSL/TLS Configuration

Enable SSL/TLS for secure header transmission:

```
SSL/TLS Mode: Full (strict)
Edge Certificates: Enabled
Always Use HTTPS: Enabled
```

### Advanced DNS Settings

```
# Cloudflare dashboard -> DNS -> Settings
DNSSEC: Enabled
CNAME Flattening: Flatten at root
```

## Page Rules

### Geolocation-Specific Page Rules

Create page rules to optimize geolocation functionality:

#### 1. API Endpoints - Bypass Cache

```
URL Pattern: api.yourdomain.com/geo*
Settings:
- Cache Level: Bypass
- Browser Cache TTL: Respect Existing Headers
- Security Level: Medium
```

#### 2. Static Content - Aggressive Cache

```
URL Pattern: yourdomain.com/static/*
Settings:
- Cache Level: Cache Everything
- Edge Cache TTL: 1 month
- Browser Cache TTL: 1 month
```

#### 3. Country-Specific Redirects

```
URL Pattern: yourdomain.com/eu/*
Settings:
- Forwarding URL: 301 redirect to https://eu.yourdomain.com/$1
- Country: Match countries in EU
```

### Page Rule Examples

```go
// Handle country-specific content with page rules
func countryHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    // Page rules will handle redirects, but you can also do it in code
    switch location.Country {
    case "DE", "FR", "IT", "ES":
        if !strings.HasPrefix(r.URL.Path, "/eu/") {
            http.Redirect(w, r, "https://eu.yourdomain.com"+r.URL.Path, 301)
            return
        }
    case "CN":
        if !strings.HasPrefix(r.URL.Path, "/cn/") {
            http.Redirect(w, r, "https://cn.yourdomain.com"+r.URL.Path, 301)
            return
        }
    }

    // Serve content normally
    fmt.Fprintf(w, "Welcome from %s!", location.Country)
}
```

## Workers Integration

### Cloudflare Workers with go-geolocation

Use Cloudflare Workers to enhance geolocation functionality:

#### Worker Script for Enhanced Headers

```javascript
// Cloudflare Worker to add enhanced geolocation headers
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request))
})

async function handleRequest(request) {
  // Get country from Cloudflare
  const country = request.cf.country
  const city = request.cf.city
  const region = request.cf.region
  const timezone = request.cf.timezone
  const asn = request.cf.asn

  // Clone request and add enhanced headers
  const modifiedRequest = new Request(request, {
    headers: {
      ...request.headers,
      'CF-IPCountry': country,
      'CF-IPCity': city,
      'CF-IPRegion': region,
      'CF-Timezone': timezone,
      'CF-ASN': asn.toString(),
      'X-Enhanced-Geo': 'true'
    }
  })

  // Forward to origin
  const response = await fetch(modifiedRequest)

  // Add response headers
  const modifiedResponse = new Response(response.body, response)
  modifiedResponse.headers.set('X-Geo-Enhanced', 'cloudflare-worker')
  modifiedResponse.headers.set('X-User-Country', country)

  return modifiedResponse
}
```

#### Go Handler for Enhanced Data

```go
func enhancedGeoHandler(w http.ResponseWriter, r *http.Request) {
    // Standard geolocation
    location := geolocation.FromRequest(r)

    // Enhanced data from Worker
    city := r.Header.Get("CF-IPCity")
    region := r.Header.Get("CF-IPRegion")
    timezone := r.Header.Get("CF-Timezone")
    asn := r.Header.Get("CF-ASN")

    response := map[string]interface{}{
        "country":  location.Country,
        "ip":       location.IP,
        "city":     city,
        "region":   region,
        "timezone": timezone,
        "asn":      asn,
        "enhanced": r.Header.Get("X-Enhanced-Geo") == "true",
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}
```

### Workers for Country Blocking

```javascript
// Worker script for country blocking
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request))
})

const BLOCKED_COUNTRIES = ['XX', 'YY', 'ZZ']
const ALLOWED_COUNTRIES = ['US', 'CA', 'GB', 'DE', 'FR']

async function handleRequest(request) {
  const country = request.cf.country

  // Check if country is blocked
  if (BLOCKED_COUNTRIES.includes(country)) {
    return new Response('Access denied from your location', {
      status: 403,
      headers: {
        'Content-Type': 'text/plain',
        'X-Blocked-Country': country
      }
    })
  }

  // If allowlist is configured, check it
  if (ALLOWED_COUNTRIES.length > 0 && !ALLOWED_COUNTRIES.includes(country)) {
    return new Response('Service not available in your region', {
      status: 451,
      headers: {
        'Content-Type': 'text/plain',
        'X-Restricted-Country': country
      }
    })
  }

  // Forward to origin
  return fetch(request)
}
```

## Security Settings

### Recommended Security Configuration

#### SSL/TLS Settings
```
SSL/TLS Mode: Full (strict)
Minimum TLS Version: 1.2
TLS 1.3: Enabled
HSTS: Enabled
  - Max Age: 6 months
  - Include Subdomains: Yes
  - Preload: Yes
```

#### Firewall Rules
```go
// Example: Block requests without proper geolocation headers
func securityMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Verify Cloudflare headers are present
        country := r.Header.Get("CF-IPCountry")
        ray := r.Header.Get("CF-Ray")

        if country == "" || ray == "" {
            // Potentially not coming through Cloudflare
            http.Error(w, "Invalid request source", http.StatusForbidden)
            return
        }

        // Verify CF-Ray format (basic check)
        if len(ray) < 16 {
            http.Error(w, "Invalid request identifier", http.StatusForbidden)
            return
        }

        next.ServeHTTP(w, r)
    })
}
```

#### WAF Rules
Create WAF rules in Cloudflare dashboard:

```
Rule 1: Block known bad IPs
Expression: (ip.src in $bad_ips)
Action: Block

Rule 2: Rate limit by country
Expression: (http.request.uri.path eq "/api/geo" and ip.geoip.country ne "US")
Action: Rate limit (10 requests per minute)

Rule 3: Challenge suspicious requests
Expression: (cf.bot_management.score lt 30)
Action: Managed Challenge
```

### IP Allowlisting

```go
func ipAllowlistMiddleware(allowedIPs []string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            clientIP := r.Header.Get("CF-Connecting-IP")
            if clientIP == "" {
                clientIP = r.RemoteAddr
            }

            allowed := false
            for _, allowedIP := range allowedIPs {
                if clientIP == allowedIP {
                    allowed = true
                    break
                }
            }

            if !allowed {
                http.Error(w, "IP not allowed", http.StatusForbidden)
                return
            }

            next.ServeHTTP(w, r)
        })
    }
}
```

## Performance Optimization

### Caching Configuration

#### Cloudflare Cache Rules
```
URL Pattern: yourdomain.com/api/geo
Settings:
- Cache Level: Bypass (dynamic content)
- Browser Cache TTL: 5 minutes

URL Pattern: yourdomain.com/static/*
Settings:
- Cache Level: Cache Everything
- Edge Cache TTL: 1 month
- Browser Cache TTL: 1 month
```

#### Application-Level Caching
```go
package cache

import (
    "sync"
    "time"
    "github.com/rumendamyanov/go-geolocation"
)

type GeoCache struct {
    data map[string]*CacheEntry
    mu   sync.RWMutex
    ttl  time.Duration
}

type CacheEntry struct {
    Location  *geolocation.Location
    Timestamp time.Time
}

func NewGeoCache(ttl time.Duration) *GeoCache {
    return &GeoCache{
        data: make(map[string]*CacheEntry),
        ttl:  ttl,
    }
}

func (gc *GeoCache) Get(ip string) (*geolocation.Location, bool) {
    gc.mu.RLock()
    defer gc.mu.RUnlock()

    entry, exists := gc.data[ip]
    if !exists || time.Since(entry.Timestamp) > gc.ttl {
        return nil, false
    }

    return entry.Location, true
}

func (gc *GeoCache) Set(ip string, location *geolocation.Location) {
    gc.mu.Lock()
    defer gc.mu.Unlock()

    gc.data[ip] = &CacheEntry{
        Location:  location,
        Timestamp: time.Now(),
    }
}

// Middleware with caching
func CachedGeoMiddleware(cache *GeoCache) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            ip := r.Header.Get("CF-Connecting-IP")

            // Try cache first
            if location, found := cache.Get(ip); found {
                r.Header.Set("X-Geo-Cache", "hit")
                // Store in request context or header
                next.ServeHTTP(w, r)
                return
            }

            // Cache miss - get fresh data
            location := geolocation.FromRequest(r)
            cache.Set(ip, location)
            r.Header.Set("X-Geo-Cache", "miss")

            next.ServeHTTP(w, r)
        })
    }
}
```

### Performance Monitoring

```go
package monitoring

import (
    "time"
    "log"
    "net/http"
)

type PerformanceMetrics struct {
    RequestCount    int64
    AverageLatency  time.Duration
    CacheHitRate    float64
    ErrorRate       float64
}

func PerformanceMiddleware() func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()

            // Process request
            next.ServeHTTP(w, r)

            // Record metrics
            duration := time.Since(start)

            // Log slow requests
            if duration > 100*time.Millisecond {
                log.Printf("Slow geolocation request: %v for %s from %s",
                    duration, r.URL.Path, r.Header.Get("CF-Connecting-IP"))
            }

            // Add performance headers
            w.Header().Set("X-Response-Time", duration.String())
            w.Header().Set("X-CF-Ray", r.Header.Get("CF-Ray"))
        })
    }
}
```

## Testing Configuration

### Development Testing

Test your Cloudflare configuration in development:

```go
package main

import (
    "fmt"
    "net/http"
    "net/http/httptest"
    "github.com/rumendamyanov/go-geolocation"
)

func TestCloudflareHeaders(t *testing.T) {
    handler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        location := geolocation.FromRequest(r)
        fmt.Fprintf(w, "Country: %s, IP: %s", location.Country, location.IP)
    })

    // Simulate Cloudflare headers
    req := httptest.NewRequest("GET", "/", nil)
    req.Header.Set("CF-IPCountry", "DE")
    req.Header.Set("CF-Connecting-IP", "203.0.113.1")
    req.Header.Set("CF-Ray", "6f4c2d7e5f3a2b1c-FRA")

    rr := httptest.NewRecorder()
    handler.ServeHTTP(rr, req)

    if rr.Code != http.StatusOK {
        t.Errorf("Expected status 200, got %d", rr.Code)
    }

    body := rr.Body.String()
    if !strings.Contains(body, "Country: DE") {
        t.Errorf("Expected country DE, got %s", body)
    }
}
```

### Production Testing

Test headers in production:

```bash
# Test Cloudflare headers
curl -H "Host: yourdomain.com" -v https://yourdomain.com/debug

# Check specific header
curl -H "Host: yourdomain.com" -s https://yourdomain.com/debug | grep "CF-IPCountry"

# Test from different locations using proxy
curl --proxy proxy.country.com:8080 https://yourdomain.com/debug
```

### Header Validation Script

```bash
#!/bin/bash
# validate-cloudflare.sh

DOMAIN="yourdomain.com"
ENDPOINTS=("/api/geo" "/debug" "/")

echo "Testing Cloudflare headers for $DOMAIN"
echo "========================================="

for endpoint in "${ENDPOINTS[@]}"; do
    echo "Testing: $endpoint"

    response=$(curl -s -I "https://$DOMAIN$endpoint")

    # Check for Cloudflare headers
    if echo "$response" | grep -q "CF-Ray"; then
        echo "✓ CF-Ray header present"
    else
        echo "✗ CF-Ray header missing"
    fi

    if echo "$response" | grep -q "server: cloudflare"; then
        echo "✓ Served by Cloudflare"
    else
        echo "✗ Not served by Cloudflare"
    fi

    echo "---"
done
```

## Troubleshooting

### Common Issues

#### 1. Missing CF-IPCountry Header

**Problem**: `CF-IPCountry` header is empty or missing

**Causes**:
- Request not going through Cloudflare
- Cloudflare proxy disabled (gray cloud)
- Local development without simulation

**Solutions**:
```go
func handleMissingCountry(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    if location.Country == "" {
        // Check if we're in development
        if geolocation.IsLocalDevelopment(r) {
            // Use simulation
            simulatedReq := geolocation.Simulate("US", nil)
            location = geolocation.FromRequest(simulatedReq)
            log.Printf("Using simulated country: %s", location.Country)
        } else {
            // Production fallback
            location.Country = "US" // or your default
            log.Printf("Using fallback country for IP: %s", r.RemoteAddr)
        }
    }

    fmt.Fprintf(w, "Country: %s", location.Country)
}
```

#### 2. Incorrect IP Address

**Problem**: Getting wrong IP address

**Causes**:
- Load balancer or proxy in front of Cloudflare
- `CF-Connecting-IP` header missing
- Multiple proxy layers

**Solutions**:
```go
func getClientIP(r *http.Request) string {
    // Try Cloudflare headers first
    if ip := r.Header.Get("CF-Connecting-IP"); ip != "" {
        return ip
    }

    if ip := r.Header.Get("CF-True-Client-IP"); ip != "" {
        return ip
    }

    // Fallback to standard headers
    if ip := r.Header.Get("X-Forwarded-For"); ip != "" {
        // Take first IP from comma-separated list
        if idx := strings.Index(ip, ","); idx > 0 {
            return strings.TrimSpace(ip[:idx])
        }
        return ip
    }

    if ip := r.Header.Get("X-Real-IP"); ip != "" {
        return ip
    }

    // Last resort
    return r.RemoteAddr
}
```

#### 3. Caching Issues

**Problem**: Stale geolocation data

**Causes**:
- Aggressive caching settings
- Application-level caching not expiring
- CDN caching dynamic content

**Solutions**:
```go
func noCacheHeaders(w http.ResponseWriter, r *http.Request) {
    // Prevent caching of geolocation responses
    w.Header().Set("Cache-Control", "no-cache, no-store, must-revalidate")
    w.Header().Set("Pragma", "no-cache")
    w.Header().Set("Expires", "0")

    location := geolocation.FromRequest(r)

    // Add cache-busting timestamp
    w.Header().Set("X-Geo-Timestamp", time.Now().Format(time.RFC3339))

    json.NewEncoder(w).Encode(location)
}
```

### Debug Tools

#### Cloudflare Debug Script

```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    "time"
    "github.com/rumendamyanov/go-geolocation"
)

type DebugInfo struct {
    Timestamp        time.Time         `json:"timestamp"`
    CloudflareHeaders map[string]string `json:"cloudflare_headers"`
    AllHeaders       map[string]string `json:"all_headers"`
    GeolocationData  interface{}       `json:"geolocation_data"`
    ServerInfo       map[string]string `json:"server_info"`
}

func debugHandler(w http.ResponseWriter, r *http.Request) {
    debug := DebugInfo{
        Timestamp:        time.Now(),
        CloudflareHeaders: make(map[string]string),
        AllHeaders:       make(map[string]string),
        ServerInfo:       make(map[string]string),
    }

    // Extract Cloudflare headers
    cfHeaders := []string{
        "CF-IPCountry", "CF-Connecting-IP", "CF-Ray", "CF-Visitor",
        "CF-IPContinent", "CF-IPCountryName", "CF-Colo",
    }

    for _, header := range cfHeaders {
        if value := r.Header.Get(header); value != "" {
            debug.CloudflareHeaders[header] = value
        }
    }

    // Get all headers
    for name, values := range r.Header {
        if len(values) > 0 {
            debug.AllHeaders[name] = values[0]
        }
    }

    // Get geolocation data
    location := geolocation.FromRequest(r)
    client := geolocation.ParseClientInfo(r)
    language := geolocation.ParseLanguageInfo(r)

    debug.GeolocationData = map[string]interface{}{
        "location": location,
        "client":   client,
        "language": language,
    }

    // Server info
    debug.ServerInfo["remote_addr"] = r.RemoteAddr
    debug.ServerInfo["host"] = r.Host
    debug.ServerInfo["method"] = r.Method
    debug.ServerInfo["url"] = r.URL.String()
    debug.ServerInfo["protocol"] = r.Proto

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(debug)
}

func main() {
    http.HandleFunc("/debug", debugHandler)
    fmt.Println("Debug server running on :8080")
    fmt.Println("Visit: http://localhost:8080/debug")
    http.ListenAndServe(":8080", nil)
}
```

### Monitoring and Alerting

```go
package monitoring

import (
    "log"
    "net/http"
    "time"
)

type CloudflareMonitor struct {
    missingHeaderCount int
    errorThreshold     int
    alertChan          chan string
}

func NewCloudflareMonitor(errorThreshold int) *CloudflareMonitor {
    return &CloudflareMonitor{
        errorThreshold: errorThreshold,
        alertChan:      make(chan string, 100),
    }
}

func (cm *CloudflareMonitor) MonitorMiddleware() func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Check for required Cloudflare headers
            if r.Header.Get("CF-IPCountry") == "" {
                cm.missingHeaderCount++

                if cm.missingHeaderCount > cm.errorThreshold {
                    select {
                    case cm.alertChan <- "High rate of missing CF-IPCountry headers":
                    default:
                    }
                }
            }

            if r.Header.Get("CF-Ray") == "" {
                log.Printf("Warning: Missing CF-Ray header from %s", r.RemoteAddr)
            }

            next.ServeHTTP(w, r)
        })
    }
}

func (cm *CloudflareMonitor) StartAlerting() {
    go func() {
        for alert := range cm.alertChan {
            log.Printf("ALERT: %s", alert)
            // Send to monitoring system, email, Slack, etc.
        }
    }()
}
```

## Next Steps

- **[Production Deployment](production)** - Deploy with Cloudflare in production
- **[Error Handling](error-handling)** - Handle Cloudflare-related errors
- **[Configuration Guide](configuration)** - Advanced configuration options
- **[Troubleshooting](troubleshooting)** - Common issues and solutions

## Additional Resources

- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)
- [Cloudflare Headers Reference](https://developers.cloudflare.com/fundamentals/get-started/reference/http-request-headers/)
- [Cloudflare Cache Configuration](https://developers.cloudflare.com/cache/)
- [Cloudflare Security Center](https://developers.cloudflare.com/security-center/)
