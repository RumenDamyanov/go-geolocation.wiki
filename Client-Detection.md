# Client Information Detection

The go-geolocation module provides comprehensive client information detection, extracting detailed browser, operating system, device type, and screen resolution data from HTTP headers. This information is essential for analytics, responsive design decisions, and user experience optimization.

## Overview

Client detection capabilities include:

- **Browser Detection**: Name, version, and rendering engine
- **Operating System**: Detailed OS information including version
- **Device Type**: Desktop, Mobile, Tablet with specific device detection
- **Screen Resolution**: Width and height from client-side headers
- **User Agent Parsing**: Comprehensive user agent string analysis
- **Simulation Support**: Test with realistic user agents in development

## Basic Client Information

### Simple Client Detection

Extract basic client information from any HTTP request:

```go
func clientInfoHandler(w http.ResponseWriter, r *http.Request) {
    clientInfo := geolocation.ParseClientInfo(r)

    fmt.Fprintf(w, "🖥️ Client Information:\n")
    fmt.Fprintf(w, "Browser: %s %s\n", clientInfo.BrowserName, clientInfo.BrowserVersion)
    fmt.Fprintf(w, "OS: %s\n", clientInfo.OS)
    fmt.Fprintf(w, "Device: %s\n", clientInfo.Device)
    fmt.Fprintf(w, "User Agent: %s\n", clientInfo.UserAgent)
}
```

### Comprehensive Information

Get all available client and geolocation data:

```go
func comprehensiveInfoHandler(w http.ResponseWriter, r *http.Request) {
    // Get complete information
    geoInfo := geolocation.GetGeoInfo(r)

    fmt.Fprintf(w, "🌍 Complete User Information:\n\n")

    fmt.Fprintf(w, "📍 Location:\n")
    fmt.Fprintf(w, "  Country: %s\n", geoInfo.CountryCode)
    fmt.Fprintf(w, "  IP: %s\n", geoInfo.IP)

    fmt.Fprintf(w, "\n💻 Device:\n")
    fmt.Fprintf(w, "  Browser: %s %s\n", geoInfo.Browser, geoInfo.BrowserVersion)
    fmt.Fprintf(w, "  OS: %s\n", geoInfo.OS)
    fmt.Fprintf(w, "  Device Type: %s\n", geoInfo.Device)

    fmt.Fprintf(w, "\n🗣️ Languages:\n")
    fmt.Fprintf(w, "  Preferred: %s\n", geoInfo.DefaultLanguage)
    fmt.Fprintf(w, "  All: %v\n", geoInfo.AllLanguages)

    fmt.Fprintf(w, "\n📱 Screen:\n")
    fmt.Fprintf(w, "  Resolution: %dx%d\n", geoInfo.Resolution.Width, geoInfo.Resolution.Height)
}
```

## Browser Detection

### Detailed Browser Information

Detect specific browsers and their capabilities:

```go
func browserAnalysisHandler(w http.ResponseWriter, r *http.Request) {
    clientInfo := geolocation.ParseClientInfo(r)

    fmt.Fprintf(w, "🌐 Browser Analysis:\n")
    fmt.Fprintf(w, "Name: %s\n", clientInfo.BrowserName)
    fmt.Fprintf(w, "Version: %s\n", clientInfo.BrowserVersion)
    fmt.Fprintf(w, "Full User Agent: %s\n", clientInfo.UserAgent)

    // Analyze browser capabilities
    capabilities := analyzeBrowserCapabilities(clientInfo)

    fmt.Fprintf(w, "\n✨ Capabilities:\n")
    for feature, supported := range capabilities {
        status := "❌"
        if supported {
            status = "✅"
        }
        fmt.Fprintf(w, "%s %s\n", status, feature)
    }

    // Recommend optimizations
    recommendations := getOptimizationRecommendations(clientInfo)
    if len(recommendations) > 0 {
        fmt.Fprintf(w, "\n💡 Recommendations:\n")
        for _, rec := range recommendations {
            fmt.Fprintf(w, "- %s\n", rec)
        }
    }
}

func analyzeBrowserCapabilities(client *geolocation.ClientInfo) map[string]bool {
    capabilities := make(map[string]bool)

    browser := strings.ToLower(client.BrowserName)
    version := client.BrowserVersion

    // Modern browser features
    capabilities["WebP Support"] = isModernBrowser(browser, version)
    capabilities["ES6 Support"] = isModernBrowser(browser, version)
    capabilities["CSS Grid"] = isModernBrowser(browser, version)
    capabilities["Service Workers"] = isModernBrowser(browser, version)
    capabilities["WebAssembly"] = isModernBrowser(browser, version)

    // Browser-specific features
    switch browser {
    case "chrome", "chromium":
        capabilities["WebP Support"] = true
        capabilities["Brotli Compression"] = true
        capabilities["HTTP/3"] = isVersionOrHigher(version, "90")
    case "firefox":
        capabilities["WebP Support"] = isVersionOrHigher(version, "65")
        capabilities["Brotli Compression"] = true
    case "safari":
        capabilities["WebP Support"] = isVersionOrHigher(version, "14")
        capabilities["Safari-specific APIs"] = true
    case "edge":
        capabilities["WebP Support"] = true
        capabilities["Brotli Compression"] = true
    }

    return capabilities
}

func isModernBrowser(browser, version string) bool {
    modernVersions := map[string]string{
        "chrome":   "80",
        "firefox":  "75",
        "safari":   "13",
        "edge":     "80",
        "opera":    "70",
    }

    if minVersion, exists := modernVersions[browser]; exists {
        return isVersionOrHigher(version, minVersion)
    }

    return false
}

func isVersionOrHigher(version, minVersion string) bool {
    // Simplified version comparison
    // In production, use a proper version comparison library
    return version >= minVersion
}

func getOptimizationRecommendations(client *geolocation.ClientInfo) []string {
    var recommendations []string

    browser := strings.ToLower(client.BrowserName)
    device := strings.ToLower(client.Device)

    if device == "mobile" {
        recommendations = append(recommendations, "Optimize for mobile: compress images, minimize JS")
        recommendations = append(recommendations, "Use responsive design breakpoints")
    }

    if !isModernBrowser(browser, client.BrowserVersion) {
        recommendations = append(recommendations, "Legacy browser detected: provide polyfills")
        recommendations = append(recommendations, "Avoid modern JS features without transpilation")
    }

    if browser == "safari" {
        recommendations = append(recommendations, "Test on actual Safari: webkit prefixes may be needed")
    }

    return recommendations
}
```

## Device Type Detection

### Mobile vs Desktop vs Tablet

Accurately detect device types for responsive design:

```go
func deviceTypeHandler(w http.ResponseWriter, r *http.Request) {
    clientInfo := geolocation.ParseClientInfo(r)

    fmt.Fprintf(w, "📱 Device Type Analysis:\n")
    fmt.Fprintf(w, "Device: %s\n", clientInfo.Device)
    fmt.Fprintf(w, "OS: %s\n", clientInfo.OS)

    // Get detailed device analysis
    analysis := analyzeDevice(clientInfo)

    fmt.Fprintf(w, "\n🔍 Detailed Analysis:\n")
    fmt.Fprintf(w, "Category: %s\n", analysis.Category)
    fmt.Fprintf(w, "Form Factor: %s\n", analysis.FormFactor)
    fmt.Fprintf(w, "Touch Capable: %t\n", analysis.TouchCapable)
    fmt.Fprintf(w, "Screen Size: %s\n", analysis.ScreenSize)

    // Provide layout recommendations
    layoutRec := getLayoutRecommendations(analysis)
    fmt.Fprintf(w, "\n🎨 Layout Recommendations:\n")
    for _, rec := range layoutRec {
        fmt.Fprintf(w, "- %s\n", rec)
    }
}

type DeviceAnalysis struct {
    Category     string // mobile, tablet, desktop
    FormFactor   string // phone, tablet, laptop, desktop
    TouchCapable bool
    ScreenSize   string // small, medium, large, extra-large
}

func analyzeDevice(client *geolocation.ClientInfo) DeviceAnalysis {
    analysis := DeviceAnalysis{}

    device := strings.ToLower(client.Device)
    os := strings.ToLower(client.OS)
    userAgent := strings.ToLower(client.UserAgent)

    // Basic categorization
    analysis.Category = device

    // Detailed form factor detection
    if strings.Contains(userAgent, "iphone") {
        analysis.FormFactor = "phone"
        analysis.TouchCapable = true
        analysis.ScreenSize = "small"
    } else if strings.Contains(userAgent, "ipad") {
        analysis.FormFactor = "tablet"
        analysis.TouchCapable = true
        analysis.ScreenSize = "medium"
    } else if strings.Contains(userAgent, "android") {
        if strings.Contains(userAgent, "mobile") {
            analysis.FormFactor = "phone"
            analysis.ScreenSize = "small"
        } else {
            analysis.FormFactor = "tablet"
            analysis.ScreenSize = "medium"
        }
        analysis.TouchCapable = true
    } else if device == "desktop" {
        if strings.Contains(os, "windows") || strings.Contains(os, "mac") || strings.Contains(os, "linux") {
            analysis.FormFactor = "desktop"
            analysis.TouchCapable = false
            analysis.ScreenSize = "large"
        }
    }

    // Touch capability detection
    if strings.Contains(userAgent, "touch") ||
       strings.Contains(os, "ios") ||
       strings.Contains(os, "android") {
        analysis.TouchCapable = true
    }

    return analysis
}

func getLayoutRecommendations(analysis DeviceAnalysis) []string {
    var recommendations []string

    switch analysis.Category {
    case "mobile":
        recommendations = append(recommendations, "Use single-column layout")
        recommendations = append(recommendations, "Increase button sizes for touch")
        recommendations = append(recommendations, "Optimize for portrait orientation")
        recommendations = append(recommendations, "Minimize content above the fold")

    case "tablet":
        recommendations = append(recommendations, "Use adaptive two-column layout")
        recommendations = append(recommendations, "Support both orientations")
        recommendations = append(recommendations, "Optimize for touch and swipe gestures")

    case "desktop":
        recommendations = append(recommendations, "Use multi-column layout")
        recommendations = append(recommendations, "Optimize for mouse interactions")
        recommendations = append(recommendations, "Take advantage of larger screen space")
        recommendations = append(recommendations, "Consider keyboard shortcuts")
    }

    if analysis.TouchCapable {
        recommendations = append(recommendations, "Ensure touch targets are at least 44px")
        recommendations = append(recommendations, "Add swipe gestures where appropriate")
    }

    return recommendations
}
```

## Screen Resolution Detection

### Client-Side Resolution Tracking

Get screen resolution from client-side JavaScript:

```go
func resolutionHandler(w http.ResponseWriter, r *http.Request) {
    // Get resolution from headers (set by client-side JS)
    resolution := geolocation.GetResolution(r)
    clientInfo := geolocation.ParseClientInfo(r)

    fmt.Fprintf(w, "📏 Screen Information:\n")
    fmt.Fprintf(w, "Resolution: %dx%d\n", resolution.Width, resolution.Height)
    fmt.Fprintf(w, "Device: %s\n", clientInfo.Device)

    // Analyze screen characteristics
    screenAnalysis := analyzeScreen(resolution, clientInfo)

    fmt.Fprintf(w, "\n📊 Screen Analysis:\n")
    fmt.Fprintf(w, "Category: %s\n", screenAnalysis.Category)
    fmt.Fprintf(w, "Density: %s\n", screenAnalysis.Density)
    fmt.Fprintf(w, "Aspect Ratio: %s\n", screenAnalysis.AspectRatio)

    // Provide responsive design suggestions
    suggestions := getResponsiveSuggestions(screenAnalysis)
    fmt.Fprintf(w, "\n💡 Responsive Design Suggestions:\n")
    for _, suggestion := range suggestions {
        fmt.Fprintf(w, "- %s\n", suggestion)
    }
}

type ScreenAnalysis struct {
    Category    string // mobile, tablet, desktop, large-desktop
    Density     string // standard, high, retina
    AspectRatio string // square, standard, widescreen, ultrawide
}

func analyzeScreen(resolution geolocation.Resolution, client *geolocation.ClientInfo) ScreenAnalysis {
    analysis := ScreenAnalysis{}

    width, height := resolution.Width, resolution.Height

    // Screen category based on width
    if width <= 768 {
        analysis.Category = "mobile"
    } else if width <= 1024 {
        analysis.Category = "tablet"
    } else if width <= 1920 {
        analysis.Category = "desktop"
    } else {
        analysis.Category = "large-desktop"
    }

    // Density estimation
    totalPixels := width * height
    if totalPixels > 2073600 { // > 1920x1080
        analysis.Density = "high"
    } else if totalPixels > 8294400 { // > 3840x2160
        analysis.Density = "retina"
    } else {
        analysis.Density = "standard"
    }

    // Aspect ratio calculation
    if width > 0 && height > 0 {
        ratio := float64(width) / float64(height)
        if ratio < 1.2 {
            analysis.AspectRatio = "square"
        } else if ratio < 1.7 {
            analysis.AspectRatio = "standard"
        } else if ratio < 2.1 {
            analysis.AspectRatio = "widescreen"
        } else {
            analysis.AspectRatio = "ultrawide"
        }
    }

    return analysis
}

func getResponsiveSuggestions(analysis ScreenAnalysis) []string {
    var suggestions []string

    switch analysis.Category {
    case "mobile":
        suggestions = append(suggestions, "Use mobile-first responsive design")
        suggestions = append(suggestions, "Stack elements vertically")
        suggestions = append(suggestions, "Use 100% width containers")

    case "tablet":
        suggestions = append(suggestions, "Use flexible grid layouts")
        suggestions = append(suggestions, "Support portrait and landscape")

    case "desktop":
        suggestions = append(suggestions, "Use multi-column layouts")
        suggestions = append(suggestions, "Optimize for 1920x1080 as baseline")

    case "large-desktop":
        suggestions = append(suggestions, "Consider max-width containers")
        suggestions = append(suggestions, "Use extra space for sidebars or whitespace")
    }

    if analysis.Density == "high" || analysis.Density == "retina" {
        suggestions = append(suggestions, "Provide high-DPI images")
        suggestions = append(suggestions, "Use vector graphics where possible")
    }

    if analysis.AspectRatio == "ultrawide" {
        suggestions = append(suggestions, "Consider three-column layouts")
        suggestions = append(suggestions, "Avoid full-width content blocks")
    }

    return suggestions
}
```

### Client-Side JavaScript Integration

Add this JavaScript to your pages to send resolution data:

```go
func resolutionJavaScriptHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "text/html; charset=utf-8")

    fmt.Fprintf(w, `
<!DOCTYPE html>
<html>
<head>
    <title>Resolution Detection</title>
    <script>
        // Send screen resolution to server
        function sendResolution() {
            const width = window.screen.width;
            const height = window.screen.height;

            // Set headers for future requests
            fetch('/api/resolution', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'X-Screen-Width': width.toString(),
                    'X-Screen-Height': height.toString()
                },
                body: JSON.stringify({
                    width: width,
                    height: height,
                    devicePixelRatio: window.devicePixelRatio || 1,
                    colorDepth: window.screen.colorDepth,
                    orientation: window.screen.orientation?.type || 'unknown'
                })
            });
        }

        // Send resolution on page load
        window.addEventListener('load', sendResolution);

        // Send resolution on orientation change
        window.addEventListener('orientationchange', function() {
            setTimeout(sendResolution, 100); // Wait for orientation to settle
        });
    </script>
</head>
<body>
    <h1>Screen Resolution Detection</h1>
    <p>Your screen resolution will be detected and sent to the server.</p>
    <div id="info"></div>

    <script>
        // Display current resolution
        document.getElementById('info').innerHTML =
            'Screen: ' + window.screen.width + 'x' + window.screen.height + '<br>' +
            'Viewport: ' + window.innerWidth + 'x' + window.innerHeight + '<br>' +
            'Device Pixel Ratio: ' + (window.devicePixelRatio || 1);
    </script>
</body>
</html>`)
}
```

## Operating System Detection

### Detailed OS Information

Extract comprehensive operating system details:

```go
func osAnalysisHandler(w http.ResponseWriter, r *http.Request) {
    clientInfo := geolocation.ParseClientInfo(r)

    fmt.Fprintf(w, "🖥️ Operating System Analysis:\n")
    fmt.Fprintf(w, "OS: %s\n", clientInfo.OS)
    fmt.Fprintf(w, "User Agent: %s\n", clientInfo.UserAgent)

    // Parse detailed OS information
    osInfo := parseDetailedOS(clientInfo.OS, clientInfo.UserAgent)

    fmt.Fprintf(w, "\n📋 Detailed OS Information:\n")
    fmt.Fprintf(w, "Family: %s\n", osInfo.Family)
    fmt.Fprintf(w, "Version: %s\n", osInfo.Version)
    fmt.Fprintf(w, "Architecture: %s\n", osInfo.Architecture)
    fmt.Fprintf(w, "Platform: %s\n", osInfo.Platform)

    // OS-specific recommendations
    recommendations := getOSRecommendations(osInfo)
    if len(recommendations) > 0 {
        fmt.Fprintf(w, "\n💡 OS-Specific Recommendations:\n")
        for _, rec := range recommendations {
            fmt.Fprintf(w, "- %s\n", rec)
        }
    }
}

type OSInfo struct {
    Family       string // Windows, macOS, Linux, iOS, Android
    Version      string // 10, 11, Monterey, etc.
    Architecture string // x64, ARM, etc.
    Platform     string // desktop, mobile
}

func parseDetailedOS(osString, userAgent string) OSInfo {
    info := OSInfo{}

    osLower := strings.ToLower(osString)
    uaLower := strings.ToLower(userAgent)

    // Windows detection
    if strings.Contains(osLower, "windows") {
        info.Family = "Windows"
        info.Platform = "desktop"

        if strings.Contains(uaLower, "windows nt 10.0") {
            info.Version = "10/11"
        } else if strings.Contains(uaLower, "windows nt 6.3") {
            info.Version = "8.1"
        } else if strings.Contains(uaLower, "windows nt 6.1") {
            info.Version = "7"
        }

        if strings.Contains(uaLower, "win64") || strings.Contains(uaLower, "x64") {
            info.Architecture = "x64"
        } else {
            info.Architecture = "x86"
        }
    }

    // macOS detection
    if strings.Contains(osLower, "mac") || strings.Contains(uaLower, "darwin") {
        info.Family = "macOS"
        info.Platform = "desktop"
        info.Architecture = "x64" // Assume Intel, could be ARM for M1

        if strings.Contains(uaLower, "mac os x 10_15") {
            info.Version = "Catalina"
        } else if strings.Contains(uaLower, "mac os x 11") {
            info.Version = "Big Sur"
        } else if strings.Contains(uaLower, "mac os x 12") {
            info.Version = "Monterey"
        }
    }

    // iOS detection
    if strings.Contains(uaLower, "iphone") || strings.Contains(uaLower, "ipad") {
        info.Family = "iOS"
        info.Platform = "mobile"
        info.Architecture = "ARM"

        // Extract iOS version
        if matches := regexp.MustCompile(`os (\d+)_(\d+)`).FindStringSubmatch(uaLower); len(matches) > 2 {
            info.Version = matches[1] + "." + matches[2]
        }
    }

    // Android detection
    if strings.Contains(uaLower, "android") {
        info.Family = "Android"
        info.Platform = "mobile"
        info.Architecture = "ARM"

        // Extract Android version
        if matches := regexp.MustCompile(`android (\d+\.?\d*)`).FindStringSubmatch(uaLower); len(matches) > 1 {
            info.Version = matches[1]
        }
    }

    // Linux detection
    if strings.Contains(osLower, "linux") && !strings.Contains(uaLower, "android") {
        info.Family = "Linux"
        info.Platform = "desktop"

        if strings.Contains(uaLower, "x86_64") {
            info.Architecture = "x64"
        } else if strings.Contains(uaLower, "i686") {
            info.Architecture = "x86"
        }
    }

    return info
}

func getOSRecommendations(osInfo OSInfo) []string {
    var recommendations []string

    switch osInfo.Family {
    case "Windows":
        recommendations = append(recommendations, "Test with Edge and Chrome browsers")
        recommendations = append(recommendations, "Consider Windows-specific fonts")
        if osInfo.Version == "7" {
            recommendations = append(recommendations, "Legacy OS: provide compatibility warnings")
        }

    case "macOS":
        recommendations = append(recommendations, "Test with Safari browser")
        recommendations = append(recommendations, "Use system fonts: -apple-system")
        recommendations = append(recommendations, "Consider retina display optimizations")

    case "iOS":
        recommendations = append(recommendations, "Optimize for touch interactions")
        recommendations = append(recommendations, "Test with Safari Mobile")
        recommendations = append(recommendations, "Consider iOS-specific PWA features")

    case "Android":
        recommendations = append(recommendations, "Test with Chrome Mobile")
        recommendations = append(recommendations, "Consider Android-specific features")
        recommendations = append(recommendations, "Optimize for various screen densities")

    case "Linux":
        recommendations = append(recommendations, "Test with Firefox and Chrome")
        recommendations = append(recommendations, "Consider open-source font alternatives")
    }

    return recommendations
}
```

## Analytics and Tracking

### User Analytics Collection

Collect comprehensive user analytics:

```go
func analyticsHandler(w http.ResponseWriter, r *http.Request) {
    // Collect all available information
    geoInfo := geolocation.GetGeoInfo(r)

    // Create analytics record
    analytics := UserAnalytics{
        Timestamp:       time.Now(),
        IP:              geoInfo.IP,
        Country:         geoInfo.CountryCode,
        Browser:         geoInfo.Browser,
        BrowserVersion:  geoInfo.BrowserVersion,
        OS:              geoInfo.OS,
        Device:          geoInfo.Device,
        ScreenWidth:     geoInfo.Resolution.Width,
        ScreenHeight:    geoInfo.Resolution.Height,
        Languages:       geoInfo.AllLanguages,
        PreferredLang:   geoInfo.DefaultLanguage,
        UserAgent:       r.Header.Get("User-Agent"),
        Referrer:        r.Header.Get("Referer"),
        URL:             r.URL.String(),
    }

    // Store analytics (implement your storage logic)
    storeAnalytics(analytics)

    // Return analytics summary
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(analytics)
}

type UserAnalytics struct {
    Timestamp      time.Time `json:"timestamp"`
    IP             string    `json:"ip"`
    Country        string    `json:"country"`
    Browser        string    `json:"browser"`
    BrowserVersion string    `json:"browser_version"`
    OS             string    `json:"os"`
    Device         string    `json:"device"`
    ScreenWidth    int       `json:"screen_width"`
    ScreenHeight   int       `json:"screen_height"`
    Languages      []string  `json:"languages"`
    PreferredLang  string    `json:"preferred_language"`
    UserAgent      string    `json:"user_agent"`
    Referrer       string    `json:"referrer"`
    URL            string    `json:"url"`
}

func storeAnalytics(analytics UserAnalytics) {
    // Implement your analytics storage
    // Could be database, file, analytics service, etc.
    log.Printf("Analytics: %+v", analytics)
}
```

## Testing Client Detection

### Simulation with Different Devices

Test client detection with various device types:

```go
func testClientDetection(t *testing.T) {
    testCases := []struct {
        name           string
        userAgent      string
        expectedDevice string
        expectedOS     string
        expectedBrowser string
    }{
        {
            name:           "iPhone",
            userAgent:      "Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X) AppleWebKit/605.1.15",
            expectedDevice: "Mobile",
            expectedOS:     "iOS",
            expectedBrowser: "Safari",
        },
        {
            name:           "Android Phone",
            userAgent:      "Mozilla/5.0 (Linux; Android 12; SM-G991B) AppleWebKit/537.36",
            expectedDevice: "Mobile",
            expectedOS:     "Android",
            expectedBrowser: "Chrome",
        },
        {
            name:           "iPad",
            userAgent:      "Mozilla/5.0 (iPad; CPU OS 15_0 like Mac OS X) AppleWebKit/605.1.15",
            expectedDevice: "Tablet",
            expectedOS:     "iOS",
            expectedBrowser: "Safari",
        },
        {
            name:           "Desktop Chrome",
            userAgent:      "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
            expectedDevice: "Desktop",
            expectedOS:     "Windows",
            expectedBrowser: "Chrome",
        },
    }

    for _, tc := range testCases {
        t.Run(tc.name, func(t *testing.T) {
            // Create request with custom user agent
            req := httptest.NewRequest("GET", "/", nil)
            req.Header.Set("User-Agent", tc.userAgent)

            // Parse client info
            clientInfo := geolocation.ParseClientInfo(req)

            // Verify results
            if clientInfo.Device != tc.expectedDevice {
                t.Errorf("Expected device %s, got %s", tc.expectedDevice, clientInfo.Device)
            }

            if !strings.Contains(clientInfo.OS, tc.expectedOS) {
                t.Errorf("Expected OS to contain %s, got %s", tc.expectedOS, clientInfo.OS)
            }

            if !strings.Contains(clientInfo.BrowserName, tc.expectedBrowser) {
                t.Errorf("Expected browser to contain %s, got %s", tc.expectedBrowser, clientInfo.BrowserName)
            }
        })
    }
}
```

## Best Practices

1. **Combine with Geolocation**: Use client info alongside location data for complete user profiling
2. **Handle Missing Data**: Always provide fallbacks for missing client information
3. **Respect Privacy**: Be transparent about data collection and follow privacy regulations
4. **Test Thoroughly**: Test with various real devices and browsers
5. **Update Regularly**: Keep user agent parsing logic updated for new devices/browsers
6. **Performance Monitoring**: Monitor the impact of client detection on response times
7. **Cache Results**: Cache parsed client information to improve performance

## Next Steps

- [Production Setup](production) - Deploy with real data collection
- [Analytics Patterns](analytics) - Advanced analytics implementation
- [API Reference](api-reference) - Complete function documentation
- [Troubleshooting](troubleshooting) - Common issues and solutions
