# API Reference

Complete reference documentation for all functions, types, and configuration options in the go-geolocation module.

## Core Functions

### Location Extraction

#### `FromRequest(r *http.Request) *Location`

Extracts geolocation information from an HTTP request using Cloudflare headers.

**Parameters:**
- `r *http.Request`: The HTTP request containing Cloudflare headers

**Returns:**
- `*Location`: Location information including country and IP

**Example:**
```go
location := geolocation.FromRequest(r)
fmt.Printf("Country: %s, IP: %s", location.Country, location.IP)
```

#### `GetGeoInfo(r *http.Request) *GeoInfo`

Extracts comprehensive geolocation and client information from an HTTP request.

**Parameters:**
- `r *http.Request`: The HTTP request to analyze

**Returns:**
- `*GeoInfo`: Complete geolocation information including location, client details, and languages

**Example:**
```go
info := geolocation.GetGeoInfo(r)
fmt.Printf("Country: %s, Browser: %s, Device: %s",
    info.CountryCode, info.Browser, info.Device)
```

### Client Information

#### `ParseClientInfo(r *http.Request) *ClientInfo`

Parses browser, OS, and device information from HTTP headers.

**Parameters:**
- `r *http.Request`: The HTTP request containing User-Agent and other headers

**Returns:**
- `*ClientInfo`: Client information including browser, OS, and device type

**Example:**
```go
client := geolocation.ParseClientInfo(r)
fmt.Printf("Browser: %s %s, OS: %s, Device: %s",
    client.BrowserName, client.BrowserVersion, client.OS, client.Device)
```

### Language Information

#### `ParseLanguageInfo(r *http.Request) *LanguageInfo`

Parses language preferences from Accept-Language headers.

**Parameters:**
- `r *http.Request`: The HTTP request containing Accept-Language header

**Returns:**
- `*LanguageInfo`: Language preferences including default and all supported languages

**Example:**
```go
lang := geolocation.ParseLanguageInfo(r)
fmt.Printf("Preferred: %s, All: %v", lang.Default, lang.Supported)
```

#### `GetLanguageForCountry(r *http.Request, config *Config, country string, availableLanguages []string) string`

Performs advanced language negotiation based on browser preferences, country languages, and available site languages.

**Parameters:**
- `r *http.Request`: The HTTP request
- `config *Config`: Configuration with country-to-language mappings
- `country string`: The user's country code
- `availableLanguages []string`: Languages supported by your application

**Returns:**
- `string`: The best matching language for the user

**Example:**
```go
config := &geolocation.Config{
    DefaultLanguage: "en",
    CountryToLanguageMap: map[string][]string{
        "CA": {"en", "fr"},
        "CH": {"de", "fr", "it"},
    },
}
bestLang := geolocation.GetLanguageForCountry(r, config, "CA", []string{"en", "fr", "de"})
```

### Screen Resolution

#### `GetResolution(r *http.Request) Resolution`

Extracts screen resolution from client-side headers.

**Parameters:**
- `r *http.Request`: The HTTP request with X-Screen-Width and X-Screen-Height headers

**Returns:**
- `Resolution`: Screen width and height

**Example:**
```go
resolution := geolocation.GetResolution(r)
fmt.Printf("Screen: %dx%d", resolution.Width, resolution.Height)
```

## Simulation Functions

### Local Development Detection

#### `IsLocalDevelopment(r *http.Request) bool`

Detects if the request is from a local development environment.

**Parameters:**
- `r *http.Request`: The HTTP request to check

**Returns:**
- `bool`: True if request is from local development environment

**Detection Criteria:**
- Localhost IPs (127.0.0.1, ::1)
- Private IP ranges (192.168.x.x, 10.x.x.x, 172.16-31.x.x)
- Missing Cloudflare headers
- Origin contains "localhost"

**Example:**
```go
if geolocation.IsLocalDevelopment(r) {
    fmt.Println("Running in development mode")
}
```

### Country Simulation

#### `Simulate(country string, options *SimulationOptions) *http.Request`

Creates a simulated HTTP request for a specific country with realistic headers.

**Parameters:**
- `country string`: Two-letter country code (US, CA, GB, DE, FR, JP, AU, BR)
- `options *SimulationOptions`: Optional customization parameters

**Returns:**
- `*http.Request`: Simulated request with appropriate headers

**Example:**
```go
// Basic simulation
req := geolocation.Simulate("DE", nil)

// Custom simulation
options := &geolocation.SimulationOptions{
    UserAgent: "Custom User Agent",
    Languages: []string{"de", "en"},
    IP:        "192.168.1.100",
}
req := geolocation.Simulate("DE", options)
```

#### `RandomCountry() string`

Returns a random country code from the available simulation countries.

**Returns:**
- `string`: Random country code

**Example:**
```go
country := geolocation.RandomCountry()
req := geolocation.Simulate(country, nil)
```

#### `GetAvailableCountries() []string`

Returns all available countries for simulation.

**Returns:**
- `[]string`: List of supported country codes

**Example:**
```go
countries := geolocation.GetAvailableCountries()
// Returns: ["US", "CA", "GB", "DE", "FR", "JP", "AU", "BR"]
```

## Cookie Management

#### `ShouldSetLanguage(r *http.Request, cookieName string) bool`

Checks if a language cookie should be set (i.e., cookie doesn't exist).

**Parameters:**
- `r *http.Request`: The HTTP request
- `cookieName string`: Name of the language cookie

**Returns:**
- `bool`: True if cookie should be set

**Example:**
```go
if geolocation.ShouldSetLanguage(r, "lang") {
    // Set language cookie
}
```

#### `SetCookie(w http.ResponseWriter, name, value string, cookie *http.Cookie) error`

Sets a cookie with the specified parameters.

**Parameters:**
- `w http.ResponseWriter`: The response writer
- `name string`: Cookie name
- `value string`: Cookie value
- `cookie *http.Cookie`: Cookie configuration (path, domain, expiry, etc.)

**Returns:**
- `error`: Error if cookie setting fails

**Example:**
```go
cookie := &http.Cookie{
    Path:   "/",
    MaxAge: 86400 * 30, // 30 days
}
err := geolocation.SetCookie(w, "lang", "en", cookie)
```

## Types

### Location

Represents basic geolocation information.

```go
type Location struct {
    IP      string `json:"ip"`
    Country string `json:"country"`
}
```

**Fields:**
- `IP string`: The user's IP address (from CF-Connecting-IP or RemoteAddr)
- `Country string`: Two-letter country code (from CF-IPCountry)

### GeoInfo

Comprehensive geolocation and client information.

```go
type GeoInfo struct {
    CountryCode     string     `json:"country_code"`
    IP              string     `json:"ip"`
    Browser         string     `json:"browser"`
    BrowserVersion  string     `json:"browser_version"`
    OS              string     `json:"os"`
    Device          string     `json:"device"`
    DefaultLanguage string     `json:"default_language"`
    AllLanguages    []string   `json:"all_languages"`
    Resolution      Resolution `json:"resolution"`
}
```

**Fields:**
- `CountryCode string`: Two-letter country code
- `IP string`: User's IP address
- `Browser string`: Browser name (Chrome, Firefox, Safari, etc.)
- `BrowserVersion string`: Browser version
- `OS string`: Operating system
- `Device string`: Device type (Desktop, Mobile, Tablet)
- `DefaultLanguage string`: User's preferred language
- `AllLanguages []string`: All user's language preferences
- `Resolution Resolution`: Screen resolution

### ClientInfo

Browser, OS, and device information.

```go
type ClientInfo struct {
    BrowserName    string `json:"browser_name"`
    BrowserVersion string `json:"browser_version"`
    OS             string `json:"os"`
    Device         string `json:"device"`
    UserAgent      string `json:"user_agent"`
}
```

**Fields:**
- `BrowserName string`: Browser name
- `BrowserVersion string`: Browser version
- `OS string`: Operating system
- `Device string`: Device type (Desktop, Mobile, Tablet)
- `UserAgent string`: Full User-Agent string

### LanguageInfo

Language preferences and quality scores.

```go
type LanguageInfo struct {
    Default   string             `json:"default"`
    Supported []string           `json:"supported"`
    Quality   map[string]float64 `json:"quality"`
}
```

**Fields:**
- `Default string`: Most preferred language
- `Supported []string`: All supported languages in preference order
- `Quality map[string]float64`: Quality scores for each language (0.0-1.0)

### Resolution

Screen resolution information.

```go
type Resolution struct {
    Width  int `json:"width"`
    Height int `json:"height"`
}
```

**Fields:**
- `Width int`: Screen width in pixels
- `Height int`: Screen height in pixels

### Config

Configuration for language negotiation.

```go
type Config struct {
    DefaultLanguage      string              `json:"default_language"`
    CountryToLanguageMap map[string][]string `json:"country_to_language_map"`
}
```

**Fields:**
- `DefaultLanguage string`: Fallback language when no matches found
- `CountryToLanguageMap map[string][]string`: Maps country codes to their official languages

**Example:**
```go
config := &geolocation.Config{
    DefaultLanguage: "en",
    CountryToLanguageMap: map[string][]string{
        "CA": {"en", "fr"},           // Canada: English, French
        "CH": {"de", "fr", "it"},     // Switzerland: German, French, Italian
        "BE": {"nl", "fr", "de"},     // Belgium: Dutch, French, German
        "IN": {"hi", "en"},           // India: Hindi, English
    },
}
```

### SimulationOptions

Options for customizing country simulation.

```go
type SimulationOptions struct {
    UserAgent string   `json:"user_agent,omitempty"`
    Languages []string `json:"languages,omitempty"`
    IP        string   `json:"ip,omitempty"`
}
```

**Fields:**
- `UserAgent string`: Custom User-Agent string
- `Languages []string`: Custom Accept-Language values
- `IP string`: Custom IP address

**Example:**
```go
options := &geolocation.SimulationOptions{
    UserAgent: "Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X)",
    Languages: []string{"fr-CA", "en"},
    IP:        "198.51.100.42",
}
```

## Constants

### Device Types

```go
const (
    DeviceDesktop = "Desktop"
    DeviceMobile  = "Mobile"
    DeviceTablet  = "Tablet"
)
```

### Header Names

```go
const (
    HeaderCFIPCountry    = "CF-IPCountry"
    HeaderCFConnectingIP = "CF-Connecting-IP"
    HeaderUserAgent      = "User-Agent"
    HeaderAcceptLanguage = "Accept-Language"
    HeaderScreenWidth    = "X-Screen-Width"
    HeaderScreenHeight   = "X-Screen-Height"
)
```

## Error Handling

The module is designed to be fault-tolerant and returns sensible defaults when data is unavailable:

- **Missing Country**: Returns empty string
- **Missing IP**: Uses `RemoteAddr` or returns empty string
- **Invalid User-Agent**: Returns "Unknown" for browser/OS/device
- **No Language Header**: Returns empty language info
- **Missing Resolution**: Returns 0x0 resolution

**Example Error-Safe Usage:**
```go
func safeHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    // Always check for empty values
    country := location.Country
    if country == "" {
        country = "Unknown"
    }

    clientInfo := geolocation.ParseClientInfo(r)
    browser := clientInfo.BrowserName
    if browser == "" {
        browser = "Unknown Browser"
    }

    fmt.Fprintf(w, "Country: %s, Browser: %s", country, browser)
}
```

## Configuration Loading

### File-based Configuration

The module supports loading configuration from JSON or YAML files:

```go
// Load from JSON
config, err := geolocation.LoadConfig("config.json")

// Load from YAML
config, err := geolocation.LoadConfig("config.yaml")
```

**JSON Configuration Example:**
```json
{
    "default_language": "en",
    "country_to_language_map": {
        "CA": ["en", "fr"],
        "CH": ["de", "fr", "it"],
        "BE": ["nl", "fr", "de"]
    }
}
```

**YAML Configuration Example:**
```yaml
default_language: en
country_to_language_map:
  CA: [en, fr]
  CH: [de, fr, it]
  BE: [nl, fr, de]
```

## Performance Considerations

### Caching

For high-traffic applications, consider caching parsed results:

```go
type CachedParser struct {
    cache map[string]*ClientInfo
    mutex sync.RWMutex
}

func (cp *CachedParser) ParseClientInfo(r *http.Request) *ClientInfo {
    userAgent := r.Header.Get("User-Agent")

    cp.mutex.RLock()
    if cached, exists := cp.cache[userAgent]; exists {
        cp.mutex.RUnlock()
        return cached
    }
    cp.mutex.RUnlock()

    // Parse and cache
    result := geolocation.ParseClientInfo(r)

    cp.mutex.Lock()
    cp.cache[userAgent] = result
    cp.mutex.Unlock()

    return result
}
```

### Memory Usage

The module is designed to be lightweight with minimal memory allocations. All parsing is done on-demand without global state.

## Thread Safety

All functions in the go-geolocation module are thread-safe and can be called concurrently from multiple goroutines without additional synchronization.

## Compatibility

- **Go Version**: Requires Go 1.16 or later
- **HTTP Package**: Compatible with standard `net/http` and frameworks built on it
- **Headers**: Works with any reverse proxy that forwards appropriate headers

## Next Steps

- [Quick Start Guide](quick-start) - Get started quickly
- [Framework Integration](nethttp-integration) - Integration examples
- [Configuration Reference](config-reference) - Detailed configuration options
- [Troubleshooting](troubleshooting) - Common issues and solutions
