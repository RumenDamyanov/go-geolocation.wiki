# Troubleshooting Guide

Common issues and solutions when using go-geolocation in development and production environments.

## Common Issues

### No Country Detected

**Problem:** `location.Country` returns empty string

**Possible Causes:**

1. **Development Environment**: Cloudflare headers not present locally
2. **Missing Cloudflare**: Not using Cloudflare or incorrect configuration
3. **Proxy Issues**: Headers stripped by proxy/load balancer
4. **Testing Tools**: Request from testing tools without proper headers

**Solutions:**

```go
func handleMissingCountry(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    if location.Country == "" {
        if geolocation.IsLocalDevelopment(r) {
            // Development: Use simulation
            fmt.Fprintf(w, "Development mode - using simulation")
            simulatedReq := geolocation.Simulate("US", nil)
            location = geolocation.FromRequest(simulatedReq)
        } else {
            // Production: Fallback strategy
            fmt.Fprintf(w, "Country detection unavailable")
            location.Country = determineCountryFallback(r)
        }
    }

    fmt.Fprintf(w, "Country: %s", location.Country)
}

func determineCountryFallback(r *http.Request) string {
    // Fallback 1: GeoIP lookup by IP
    if country := geoIPLookup(r.RemoteAddr); country != "" {
        return country
    }

    // Fallback 2: Accept-Language header
    if country := guessCountryFromLanguage(r); country != "" {
        return country
    }

    // Fallback 3: Default
    return "US"
}

func geoIPLookup(ip string) string {
    // Implement GeoIP lookup using a service like MaxMind
    // This is just a placeholder
    return ""
}

func guessCountryFromLanguage(r *http.Request) string {
    langInfo := geolocation.ParseLanguageInfo(r)

    langToCountry := map[string]string{
        "en-US": "US", "en-GB": "GB", "en-CA": "CA",
        "fr-FR": "FR", "fr-CA": "CA",
        "de-DE": "DE", "de-AT": "AT", "de-CH": "CH",
        "es-ES": "ES", "es-MX": "MX",
        "ja-JP": "JP", "zh-CN": "CN",
    }

    for _, lang := range langInfo.Supported {
        if country, exists := langToCountry[lang]; exists {
            return country
        }
    }

    return ""
}
```

### Browser Detection Not Working

**Problem:** `clientInfo.BrowserName` returns "Unknown" or incorrect browser

**Possible Causes:**

1. **Modified User-Agent**: User or extension modified the User-Agent string
2. **Bot Traffic**: Requests from crawlers/bots with non-standard User-Agents
3. **Old User-Agent Patterns**: Outdated detection logic
4. **Custom Applications**: Native apps with custom User-Agent strings

**Solutions:**

```go
func robustBrowserDetection(w http.ResponseWriter, r *http.Request) {
    clientInfo := geolocation.ParseClientInfo(r)

    if clientInfo.BrowserName == "" || clientInfo.BrowserName == "Unknown" {
        // Enhanced detection
        enhanced := enhancedBrowserDetection(r)
        if enhanced.BrowserName != "" {
            clientInfo = enhanced
        }
    }

    // Always provide fallback
    if clientInfo.BrowserName == "" {
        clientInfo.BrowserName = "Unknown Browser"
    }

    fmt.Fprintf(w, "Browser: %s %s", clientInfo.BrowserName, clientInfo.BrowserVersion)
    fmt.Fprintf(w, "\nUser-Agent: %s", clientInfo.UserAgent)
}

func enhancedBrowserDetection(r *http.Request) *geolocation.ClientInfo {
    userAgent := r.Header.Get("User-Agent")

    // Custom detection logic for edge cases
    if strings.Contains(userAgent, "bot") || strings.Contains(userAgent, "crawler") {
        return &geolocation.ClientInfo{
            BrowserName: "Bot/Crawler",
            Device:      "Server",
            OS:          "Unknown",
        }
    }

    // Check for mobile app patterns
    if strings.Contains(userAgent, "Mobile App") {
        return &geolocation.ClientInfo{
            BrowserName: "Mobile App",
            Device:      "Mobile",
            OS:          extractOSFromUA(userAgent),
        }
    }

    return &geolocation.ClientInfo{}
}

func extractOSFromUA(userAgent string) string {
    if strings.Contains(userAgent, "iPhone") {
        return "iOS"
    }
    if strings.Contains(userAgent, "Android") {
        return "Android"
    }
    if strings.Contains(userAgent, "Windows") {
        return "Windows"
    }
    return "Unknown"
}
```

### Language Negotiation Issues

**Problem:** Language negotiation returns unexpected results

**Possible Causes:**

1. **Complex Accept-Language**: Multiple languages with quality values
2. **Regional Variants**: en-US vs en-GB handling
3. **Missing Configuration**: Incomplete country-to-language mapping
4. **Browser Defaults**: Browser sending unexpected language preferences

**Solutions:**

```go
func debugLanguageNegotiation(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)
    langInfo := geolocation.ParseLanguageInfo(r)

    config := &geolocation.Config{
        DefaultLanguage: "en",
        CountryToLanguageMap: map[string][]string{
            "CA": {"en", "fr"},
            "CH": {"de", "fr", "it"},
        },
    }

    availableLanguages := []string{"en", "fr", "de", "es"}
    result := geolocation.GetLanguageForCountry(r, config, location.Country, availableLanguages)

    // Debug output
    fmt.Fprintf(w, "🔍 Language Negotiation Debug:\n")
    fmt.Fprintf(w, "Country: %s\n", location.Country)
    fmt.Fprintf(w, "Browser Languages: %v\n", langInfo.Supported)
    fmt.Fprintf(w, "Quality Scores: %v\n", langInfo.Quality)
    fmt.Fprintf(w, "Country Languages: %v\n", config.CountryToLanguageMap[location.Country])
    fmt.Fprintf(w, "Available Languages: %v\n", availableLanguages)
    fmt.Fprintf(w, "Selected Language: %s\n", result)

    // Show selection reasoning
    reasoning := explainLanguageSelection(langInfo, config, location.Country, availableLanguages, result)
    fmt.Fprintf(w, "Reasoning: %s\n", reasoning)
}

func explainLanguageSelection(langInfo *geolocation.LanguageInfo, config *geolocation.Config, country string, available []string, selected string) string {
    // Check if it's a direct browser match
    for _, browserLang := range langInfo.Supported {
        if browserLang == selected {
            return "Direct match with browser preference"
        }
        // Check prefix match (e.g., "en" matches "en-US")
        if len(browserLang) >= 2 && browserLang[:2] == selected {
            return "Prefix match with browser preference"
        }
    }

    // Check if it's a country language
    if countryLangs, exists := config.CountryToLanguageMap[country]; exists {
        for _, countryLang := range countryLangs {
            if countryLang == selected {
                return "Default language for country"
            }
        }
    }

    // Must be the default
    return "Fallback to default language"
}
```

### Screen Resolution Not Detected

**Problem:** Resolution returns 0x0

**Possible Causes:**

1. **Missing JavaScript**: Client-side script not setting headers
2. **Header Stripping**: Proxy removing custom headers
3. **CORS Issues**: Browser blocking header setting
4. **Timing Issues**: Headers set after initial request

**Solutions:**

```go
func handleMissingResolution(w http.ResponseWriter, r *http.Request) {
    resolution := geolocation.GetResolution(r)

    if resolution.Width == 0 || resolution.Height == 0 {
        fmt.Fprintf(w, "❌ Screen resolution not detected\n")
        fmt.Fprintf(w, "Add this JavaScript to your pages:\n\n")

        // Provide JavaScript solution
        fmt.Fprintf(w, `<script>
function sendResolution() {
    fetch('/api/resolution', {
        method: 'POST',
        headers: {
            'X-Screen-Width': screen.width,
            'X-Screen-Height': screen.height
        }
    });
}
window.addEventListener('load', sendResolution);
</script>`)

        // Provide fallback based on device type
        clientInfo := geolocation.ParseClientInfo(r)
        fallback := estimateResolution(clientInfo.Device)
        fmt.Fprintf(w, "\nEstimated resolution: %dx%d", fallback.Width, fallback.Height)
    } else {
        fmt.Fprintf(w, "✅ Resolution: %dx%d", resolution.Width, resolution.Height)
    }
}

func estimateResolution(device string) geolocation.Resolution {
    switch strings.ToLower(device) {
    case "mobile":
        return geolocation.Resolution{Width: 375, Height: 667} // iPhone-like
    case "tablet":
        return geolocation.Resolution{Width: 768, Height: 1024} // iPad-like
    default:
        return geolocation.Resolution{Width: 1920, Height: 1080} // Desktop
    }
}
```

## Production Issues

### Performance Problems

**Problem:** High latency when processing geolocation data

**Solutions:**

```go
// 1. Cache parsed User-Agent data
type UserAgentCache struct {
    cache map[string]*geolocation.ClientInfo
    mutex sync.RWMutex
    maxSize int
}

func NewUserAgentCache(maxSize int) *UserAgentCache {
    return &UserAgentCache{
        cache: make(map[string]*geolocation.ClientInfo),
        maxSize: maxSize,
    }
}

func (uac *UserAgentCache) GetClientInfo(r *http.Request) *geolocation.ClientInfo {
    userAgent := r.Header.Get("User-Agent")

    uac.mutex.RLock()
    if cached, exists := uac.cache[userAgent]; exists {
        uac.mutex.RUnlock()
        return cached
    }
    uac.mutex.RUnlock()

    // Parse and cache
    info := geolocation.ParseClientInfo(r)

    uac.mutex.Lock()
    if len(uac.cache) >= uac.maxSize {
        // Simple cleanup: remove random entry
        for k := range uac.cache {
            delete(uac.cache, k)
            break
        }
    }
    uac.cache[userAgent] = info
    uac.mutex.Unlock()

    return info
}

// 2. Async processing for non-critical data
func asyncGeoHandler(w http.ResponseWriter, r *http.Request) {
    // Get critical data synchronously
    location := geolocation.FromRequest(r)

    // Process non-critical data asynchronously
    go func() {
        clientInfo := geolocation.ParseClientInfo(r)
        langInfo := geolocation.ParseLanguageInfo(r)

        // Log or store analytics data
        logAnalytics(location, clientInfo, langInfo)
    }()

    // Respond immediately with critical data
    fmt.Fprintf(w, "Country: %s", location.Country)
}

func logAnalytics(location *geolocation.Location, client *geolocation.ClientInfo, lang *geolocation.LanguageInfo) {
    // Implement your analytics logging
    log.Printf("Analytics: Country=%s, Browser=%s, Device=%s",
        location.Country, client.BrowserName, client.Device)
}
```

### Cloudflare Configuration Issues

**Problem:** Cloudflare not setting expected headers

**Debugging Steps:**

```go
func debugCloudflareHeaders(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "🔍 Cloudflare Headers Debug:\n\n")

    // Check for Cloudflare headers
    cfCountry := r.Header.Get("CF-IPCountry")
    cfIP := r.Header.Get("CF-Connecting-IP")
    cfRay := r.Header.Get("CF-Ray")

    fmt.Fprintf(w, "CF-IPCountry: %s\n", cfCountry)
    fmt.Fprintf(w, "CF-Connecting-IP: %s\n", cfIP)
    fmt.Fprintf(w, "CF-Ray: %s\n", cfRay)

    if cfRay == "" {
        fmt.Fprintf(w, "\n❌ CF-Ray missing - request not from Cloudflare\n")
        fmt.Fprintf(w, "Possible issues:\n")
        fmt.Fprintf(w, "- DNS not pointing to Cloudflare\n")
        fmt.Fprintf(w, "- Cloudflare proxy disabled (grey cloud)\n")
        fmt.Fprintf(w, "- Direct IP access bypassing Cloudflare\n")
    }

    if cfCountry == "" && cfRay != "" {
        fmt.Fprintf(w, "\n⚠️ Cloudflare detected but no country header\n")
        fmt.Fprintf(w, "Check Cloudflare dashboard settings\n")
    }

    // Show all headers for debugging
    fmt.Fprintf(w, "\n📋 All Headers:\n")
    for name, values := range r.Header {
        for _, value := range values {
            fmt.Fprintf(w, "%s: %s\n", name, value)
        }
    }
}
```

### Memory Leaks

**Problem:** Memory usage growing over time

**Solutions:**

```go
// 1. Limit cache sizes
type BoundedCache struct {
    data     map[string]interface{}
    keys     []string
    maxSize  int
    mutex    sync.RWMutex
}

func NewBoundedCache(maxSize int) *BoundedCache {
    return &BoundedCache{
        data:    make(map[string]interface{}),
        keys:    make([]string, 0, maxSize),
        maxSize: maxSize,
    }
}

func (bc *BoundedCache) Set(key string, value interface{}) {
    bc.mutex.Lock()
    defer bc.mutex.Unlock()

    if len(bc.data) >= bc.maxSize {
        // Remove oldest entry
        oldestKey := bc.keys[0]
        delete(bc.data, oldestKey)
        bc.keys = bc.keys[1:]
    }

    bc.data[key] = value
    bc.keys = append(bc.keys, key)
}

// 2. Periodic cleanup
func startPeriodicCleanup(cache map[string]interface{}, interval time.Duration) {
    ticker := time.NewTicker(interval)
    go func() {
        for range ticker.C {
            // Clear cache periodically
            for k := range cache {
                delete(cache, k)
            }
        }
    }()
}
```

## Development Issues

### Testing Challenges

**Problem:** Difficult to test geolocation features locally

**Solutions:**

```go
// 1. Environment-based testing
func TestGeoFeatures(t *testing.T) {
    testCases := []struct {
        country  string
        expected string
    }{
        {"US", "en"},
        {"FR", "fr"},
        {"DE", "de"},
    }

    for _, tc := range testCases {
        t.Run(tc.country, func(t *testing.T) {
            // Use simulation for testing
            req := geolocation.Simulate(tc.country, nil)

            result := determineLanguage(req)

            if result != tc.expected {
                t.Errorf("Expected %s, got %s", tc.expected, result)
            }
        })
    }
}

// 2. Mock testing
type MockGeoProvider struct {
    country string
    ip      string
}

func (m *MockGeoProvider) FromRequest(r *http.Request) *geolocation.Location {
    return &geolocation.Location{
        Country: m.country,
        IP:      m.ip,
    }
}

func TestWithMocks(t *testing.T) {
    mock := &MockGeoProvider{country: "DE", ip: "192.168.1.1"}

    // Test your logic with mock
    result := processWithGeo(mock)

    if result != "Expected result for DE" {
        t.Errorf("Unexpected result: %s", result)
    }
}

func processWithGeo(provider interface{ FromRequest(*http.Request) *geolocation.Location }) string {
    // Your business logic that accepts any geo provider
    return "Expected result for DE"
}
```

### Integration Testing

**Problem:** Testing with different browsers and devices

**Solutions:**

```go
func TestUserAgentParsing(t *testing.T) {
    testCases := []struct {
        name        string
        userAgent   string
        expectedBrowser string
        expectedDevice  string
        expectedOS     string
    }{
        {
            name:        "iPhone Safari",
            userAgent:   "Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X) AppleWebKit/605.1.15",
            expectedBrowser: "Safari",
            expectedDevice:  "Mobile",
            expectedOS:     "iOS",
        },
        {
            name:        "Android Chrome",
            userAgent:   "Mozilla/5.0 (Linux; Android 12; SM-G991B) AppleWebKit/537.36",
            expectedBrowser: "Chrome",
            expectedDevice:  "Mobile",
            expectedOS:     "Android",
        },
        {
            name:        "Desktop Chrome",
            userAgent:   "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
            expectedBrowser: "Chrome",
            expectedDevice:  "Desktop",
            expectedOS:     "Windows",
        },
    }

    for _, tc := range testCases {
        t.Run(tc.name, func(t *testing.T) {
            req := httptest.NewRequest("GET", "/", nil)
            req.Header.Set("User-Agent", tc.userAgent)

            clientInfo := geolocation.ParseClientInfo(req)

            if !strings.Contains(clientInfo.BrowserName, tc.expectedBrowser) {
                t.Errorf("Expected browser %s, got %s", tc.expectedBrowser, clientInfo.BrowserName)
            }

            if clientInfo.Device != tc.expectedDevice {
                t.Errorf("Expected device %s, got %s", tc.expectedDevice, clientInfo.Device)
            }

            if !strings.Contains(clientInfo.OS, tc.expectedOS) {
                t.Errorf("Expected OS %s, got %s", tc.expectedOS, clientInfo.OS)
            }
        })
    }
}
```

## Best Practices

### Error Handling

```go
func robustGeoHandler(w http.ResponseWriter, r *http.Request) {
    // Always use defensive programming
    defer func() {
        if r := recover(); r != nil {
            log.Printf("Panic in geo handler: %v", r)
            http.Error(w, "Internal server error", http.StatusInternalServerError)
        }
    }()

    location := geolocation.FromRequest(r)

    // Validate data before using
    if location == nil {
        http.Error(w, "Unable to determine location", http.StatusServiceUnavailable)
        return
    }

    country := location.Country
    if country == "" {
        country = "Unknown"
    }

    // Sanitize output
    country = html.EscapeString(country)

    fmt.Fprintf(w, "Country: %s", country)
}
```

### Logging and Monitoring

```go
func monitoredGeoHandler(w http.ResponseWriter, r *http.Request) {
    start := time.Now()

    // Extract geo data
    location := geolocation.FromRequest(r)
    clientInfo := geolocation.ParseClientInfo(r)

    duration := time.Since(start)

    // Log performance metrics
    log.Printf("Geo processing took %v for country %s", duration, location.Country)

    // Alert on performance issues
    if duration > time.Millisecond*100 {
        log.Printf("SLOW: Geo processing took %v", duration)
    }

    // Alert on suspicious patterns
    if location.Country == "" && !geolocation.IsLocalDevelopment(r) {
        log.Printf("WARNING: No country detected in production for IP %s", location.IP)
    }

    fmt.Fprintf(w, "Country: %s", location.Country)
}
```

## Getting Help

### Debug Information

When reporting issues, include this debug information:

```go
func debugInfo(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "text/plain")

    fmt.Fprintf(w, "=== Debug Information ===\n")
    fmt.Fprintf(w, "Time: %s\n", time.Now().Format(time.RFC3339))
    fmt.Fprintf(w, "Go Version: %s\n", runtime.Version())
    fmt.Fprintf(w, "Module Version: 1.x.x\n") // Replace with actual version

    fmt.Fprintf(w, "\n=== Request Headers ===\n")
    for name, values := range r.Header {
        for _, value := range values {
            fmt.Fprintf(w, "%s: %s\n", name, value)
        }
    }

    fmt.Fprintf(w, "\n=== Geolocation Results ===\n")
    location := geolocation.FromRequest(r)
    fmt.Fprintf(w, "Country: '%s'\n", location.Country)
    fmt.Fprintf(w, "IP: '%s'\n", location.IP)

    clientInfo := geolocation.ParseClientInfo(r)
    fmt.Fprintf(w, "Browser: '%s'\n", clientInfo.BrowserName)
    fmt.Fprintf(w, "Device: '%s'\n", clientInfo.Device)
    fmt.Fprintf(w, "OS: '%s'\n", clientInfo.OS)

    fmt.Fprintf(w, "\n=== Environment ===\n")
    fmt.Fprintf(w, "Is Local Development: %t\n", geolocation.IsLocalDevelopment(r))
    fmt.Fprintf(w, "Remote Addr: %s\n", r.RemoteAddr)
    fmt.Fprintf(w, "Host: %s\n", r.Host)
}
```

### Support Resources

- **GitHub Issues**: [Report bugs and feature requests](https://github.com/RumenDamyanov/go-geolocation/issues)
- **Documentation**: [Complete API reference](api-reference)
- **Examples**: [Integration examples](../blob/master/examples/)
- **Security**: [Report security issues](../blob/master/SECURITY.md)

Remember to search existing issues before creating new ones, and always include debug information when reporting problems.
