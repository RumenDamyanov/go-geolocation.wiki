# API Development Patterns

Best practices and patterns for building RESTful APIs with geolocation data, including endpoint design, response formatting, and integration strategies.

## Table of Contents

- [Overview](#overview)
- [API Design Principles](#api-design-principles)
- [Endpoint Patterns](#endpoint-patterns)
- [Response Formatting](#response-formatting)
- [Authentication and Authorization](#authentication-and-authorization)
- [Rate Limiting and Throttling](#rate-limiting-and-throttling)
- [Caching Strategies](#caching-strategies)
- [Error Handling](#error-handling)
- [API Documentation](#api-documentation)
- [Testing Strategies](#testing-strategies)

## Overview

Building robust APIs with geolocation capabilities requires careful consideration of endpoint design, response formatting, security, and performance. This guide covers best practices and proven patterns for creating RESTful APIs that leverage geographic data effectively.

### Key Design Principles

- **Location-Aware Responses**: Adapt API responses based on user location
- **Regional Compliance**: Handle different regulatory requirements by region
- **Performance Optimization**: Implement caching and regional routing
- **Security**: Protect against location-based attacks and data exposure
- **Consistency**: Maintain consistent API behavior across different regions

### API Categories

- **Geolocation APIs**: Core endpoints for location detection and data
- **Content APIs**: Location-aware content delivery endpoints
- **Analytics APIs**: Geographic data and insights endpoints
- **Admin APIs**: Management and configuration endpoints
- **Health APIs**: Monitoring and status endpoints

## API Design Principles

### RESTful Endpoint Structure

```
/api/v1/geo/location              # GET: Current user location
/api/v1/geo/location/{ip}         # GET: Location for specific IP
/api/v1/geo/countries             # GET: Supported countries
/api/v1/geo/countries/{code}      # GET: Country details
/api/v1/content/localized         # GET: Location-aware content
/api/v1/analytics/geo/summary     # GET: Geographic analytics
/api/v1/admin/geo/config          # GET/PUT: Configuration
```

### Location-Aware API Design

```go
package api

import (
    "encoding/json"
    "net/http"

    "github.com/rumendamyanov/go-geolocation"
)

type GeoAPI struct {
    analytics *analytics.Collector
    content   *content.Manager
}

// Standard geolocation response format
type LocationResponse struct {
    Success   bool                   `json:"success"`
    Data      *LocationData          `json:"data,omitempty"`
    Meta      *ResponseMeta          `json:"meta,omitempty"`
    Error     *APIError              `json:"error,omitempty"`
}

type LocationData struct {
    IP          string                 `json:"ip"`
    Country     string                 `json:"country"`
    CountryName string                 `json:"country_name"`
    Region      string                 `json:"region,omitempty"`
    City        string                 `json:"city,omitempty"`
    Timezone    string                 `json:"timezone,omitempty"`
    Currency    string                 `json:"currency,omitempty"`
    Language    string                 `json:"language,omitempty"`
    Coordinates *Coordinates           `json:"coordinates,omitempty"`
    ISP         string                 `json:"isp,omitempty"`
    Confidence  float64                `json:"confidence,omitempty"`
    Extra       map[string]interface{} `json:"extra,omitempty"`
}

type Coordinates struct {
    Latitude  float64 `json:"latitude"`
    Longitude float64 `json:"longitude"`
    Accuracy  string  `json:"accuracy,omitempty"`
}

type ResponseMeta struct {
    RequestID string `json:"request_id"`
    Timestamp string `json:"timestamp"`
    Version   string `json:"version"`
    RateLimit *RateLimit `json:"rate_limit,omitempty"`
    Region    string `json:"region,omitempty"`
}

type RateLimit struct {
    Limit     int `json:"limit"`
    Remaining int `json:"remaining"`
    Reset     int `json:"reset"`
}

type APIError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
    Details string `json:"details,omitempty"`
}

func NewGeoAPI(analytics *analytics.Collector, content *content.Manager) *GeoAPI {
    return &GeoAPI{
        analytics: analytics,
        content:   content,
    }
}

// GET /api/v1/geo/location
func (api *GeoAPI) GetCurrentLocation(w http.ResponseWriter, r *http.Request) {
    requestID := generateRequestID()

    // Get location from request
    location := geolocation.FromRequest(r)
    if location == nil {
        api.writeErrorResponse(w, requestID, "GEO_001", "Unable to determine location", http.StatusBadRequest)
        return
    }

    // Enhance with additional data
    locationData := api.enhanceLocationData(location, r)

    // Track API usage
    api.analytics.TrackEvent(r, "api_geo_location", map[string]interface{}{
        "request_id": requestID,
        "endpoint":   "/api/v1/geo/location",
    })

    response := LocationResponse{
        Success: true,
        Data:    locationData,
        Meta: &ResponseMeta{
            RequestID: requestID,
            Timestamp: time.Now().UTC().Format(time.RFC3339),
            Version:   "1.0",
            Region:    api.getRegionFromCountry(location.Country),
        },
    }

    api.writeJSONResponse(w, response, http.StatusOK)
}

// GET /api/v1/geo/location/{ip}
func (api *GeoAPI) GetLocationByIP(w http.ResponseWriter, r *http.Request) {
    requestID := generateRequestID()

    // Extract IP from URL path
    ip := extractIPFromPath(r.URL.Path)
    if ip == "" {
        api.writeErrorResponse(w, requestID, "GEO_002", "Invalid IP address", http.StatusBadRequest)
        return
    }

    // Validate IP address
    if !isValidIP(ip) {
        api.writeErrorResponse(w, requestID, "GEO_003", "Malformed IP address", http.StatusBadRequest)
        return
    }

    // Create mock request with the IP
    mockReq := &http.Request{
        Header: make(http.Header),
    }
    mockReq.Header.Set("CF-Connecting-IP", ip)

    location := geolocation.FromRequest(mockReq)
    if location == nil {
        api.writeErrorResponse(w, requestID, "GEO_004", "Location not found for IP", http.StatusNotFound)
        return
    }

    locationData := api.enhanceLocationData(location, r)
    locationData.IP = ip

    api.analytics.TrackEvent(r, "api_geo_location_by_ip", map[string]interface{}{
        "request_id": requestID,
        "target_ip":  ip,
    })

    response := LocationResponse{
        Success: true,
        Data:    locationData,
        Meta: &ResponseMeta{
            RequestID: requestID,
            Timestamp: time.Now().UTC().Format(time.RFC3339),
            Version:   "1.0",
        },
    }

    api.writeJSONResponse(w, response, http.StatusOK)
}

func (api *GeoAPI) enhanceLocationData(location *geolocation.GeoInfo, r *http.Request) *LocationData {
    data := &LocationData{
        Country:     location.Country,
        CountryName: getCountryName(location.Country),
        Region:      r.Header.Get("CF-Region"),
        City:        r.Header.Get("CF-IPCity"),
        Timezone:    r.Header.Get("CF-Timezone"),
        Currency:    getCurrencyForCountry(location.Country),
        Language:    getLanguageForCountry(location.Country),
        ISP:         r.Header.Get("CF-ASN"),
        Confidence:  0.95, // Based on Cloudflare accuracy
    }

    // Add coordinates if available
    if lat := r.Header.Get("CF-IPLatitude"); lat != "" {
        if lng := r.Header.Get("CF-IPLongitude"); lng != "" {
            data.Coordinates = &Coordinates{
                Latitude:  parseFloat(lat),
                Longitude: parseFloat(lng),
                Accuracy:  "city",
            }
        }
    }

    return data
}
```

### Consistent Error Handling

```go
func (api *GeoAPI) writeErrorResponse(w http.ResponseWriter, requestID, code, message string, statusCode int) {
    response := LocationResponse{
        Success: false,
        Error: &APIError{
            Code:    code,
            Message: message,
        },
        Meta: &ResponseMeta{
            RequestID: requestID,
            Timestamp: time.Now().UTC().Format(time.RFC3339),
            Version:   "1.0",
        },
    }

    api.writeJSONResponse(w, response, statusCode)
}

func (api *GeoAPI) writeJSONResponse(w http.ResponseWriter, data interface{}, statusCode int) {
    w.Header().Set("Content-Type", "application/json")
    w.Header().Set("Cache-Control", "public, max-age=300") // 5 minutes
    w.WriteHeader(statusCode)

    json.NewEncoder(w).Encode(data)
}
```

## Endpoint Patterns

### Content-Aware Endpoints

```go
package api

// GET /api/v1/content/localized
func (api *GeoAPI) GetLocalizedContent(w http.ResponseWriter, r *http.Request) {
    requestID := generateRequestID()
    location := geolocation.FromRequest(r)

    contentType := r.URL.Query().Get("type")
    if contentType == "" {
        contentType = "general"
    }

    var content interface{}
    var err error

    switch contentType {
    case "products":
        content, err = api.content.GetLocalizedProducts(location, r)
    case "promotions":
        content, err = api.content.GetLocalizedPromotions(location, r)
    case "legal":
        content, err = api.content.GetLegalContent(location, r)
    default:
        content, err = api.content.GetGeneralContent(location, r)
    }

    if err != nil {
        api.writeErrorResponse(w, requestID, "CONTENT_001", "Content not available", http.StatusNotFound)
        return
    }

    response := ContentResponse{
        Success: true,
        Data:    content,
        Meta: &ResponseMeta{
            RequestID: requestID,
            Timestamp: time.Now().UTC().Format(time.RFC3339),
            Version:   "1.0",
            Region:    api.getRegionFromCountry(location.Country),
        },
    }

    // Set appropriate cache headers based on content type
    cacheControl := api.getCacheControlForContent(contentType)
    w.Header().Set("Cache-Control", cacheControl)

    api.writeJSONResponse(w, response, http.StatusOK)
}

type ContentResponse struct {
    Success bool                   `json:"success"`
    Data    interface{}            `json:"data,omitempty"`
    Meta    *ResponseMeta          `json:"meta,omitempty"`
    Error   *APIError              `json:"error,omitempty"`
}

func (api *GeoAPI) getCacheControlForContent(contentType string) string {
    cacheSettings := map[string]string{
        "products":   "public, max-age=1800",    // 30 minutes
        "promotions": "public, max-age=300",     // 5 minutes
        "legal":      "public, max-age=86400",   // 24 hours
        "general":    "public, max-age=3600",    // 1 hour
    }

    if cache, exists := cacheSettings[contentType]; exists {
        return cache
    }
    return "public, max-age=600" // 10 minutes default
}
```

### Analytics Endpoints

```go
// GET /api/v1/analytics/geo/summary
func (api *GeoAPI) GetGeoAnalyticsSummary(w http.ResponseWriter, r *http.Request) {
    requestID := generateRequestID()

    // Parse query parameters
    startDate, endDate, err := parseDateRange(r)
    if err != nil {
        api.writeErrorResponse(w, requestID, "ANALYTICS_001", "Invalid date range", http.StatusBadRequest)
        return
    }

    groupBy := r.URL.Query().Get("group_by")
    if groupBy == "" {
        groupBy = "country"
    }

    var data interface{}

    switch groupBy {
    case "country":
        data, err = api.analytics.GetCountryMetrics(r.Context(), startDate, endDate, 50)
    case "region":
        data, err = api.analytics.GetRegionMetrics(r.Context(), startDate, endDate)
    case "city":
        country := r.URL.Query().Get("country")
        if country == "" {
            api.writeErrorResponse(w, requestID, "ANALYTICS_002", "Country required for city grouping", http.StatusBadRequest)
            return
        }
        data, err = api.analytics.GetCityMetrics(r.Context(), country, startDate, endDate)
    default:
        api.writeErrorResponse(w, requestID, "ANALYTICS_003", "Invalid group_by parameter", http.StatusBadRequest)
        return
    }

    if err != nil {
        api.writeErrorResponse(w, requestID, "ANALYTICS_004", "Analytics data unavailable", http.StatusInternalServerError)
        return
    }

    response := AnalyticsResponse{
        Success: true,
        Data:    data,
        Meta: &ResponseMeta{
            RequestID: requestID,
            Timestamp: time.Now().UTC().Format(time.RFC3339),
            Version:   "1.0",
        },
        Filters: AnalyticsFilters{
            StartDate: startDate.Format("2006-01-02"),
            EndDate:   endDate.Format("2006-01-02"),
            GroupBy:   groupBy,
        },
    }

    api.writeJSONResponse(w, response, http.StatusOK)
}

type AnalyticsResponse struct {
    Success bool              `json:"success"`
    Data    interface{}       `json:"data,omitempty"`
    Meta    *ResponseMeta     `json:"meta,omitempty"`
    Filters AnalyticsFilters  `json:"filters"`
    Error   *APIError         `json:"error,omitempty"`
}

type AnalyticsFilters struct {
    StartDate string `json:"start_date"`
    EndDate   string `json:"end_date"`
    GroupBy   string `json:"group_by"`
    Country   string `json:"country,omitempty"`
}
```

### Health Check Endpoints

```go
// GET /api/v1/health
func (api *GeoAPI) HealthCheck(w http.ResponseWriter, r *http.Request) {
    health := api.checkSystemHealth(r.Context())

    response := HealthResponse{
        Status:    health.Status,
        Timestamp: time.Now().UTC().Format(time.RFC3339),
        Version:   "1.0",
        Checks:    health.Checks,
        Uptime:    health.Uptime,
    }

    statusCode := http.StatusOK
    if health.Status == "unhealthy" {
        statusCode = http.StatusServiceUnavailable
    }

    api.writeJSONResponse(w, response, statusCode)
}

// GET /api/v1/health/geo
func (api *GeoAPI) GeoHealthCheck(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    health := GeoHealthResponse{
        Status:         "healthy",
        Timestamp:      time.Now().UTC().Format(time.RFC3339),
        LocationActive: location != nil,
        Headers:        make(map[string]string),
    }

    // Check geolocation headers
    geoHeaders := []string{
        "CF-IPCountry", "CF-Region", "CF-IPCity",
        "CF-Timezone", "CF-Connecting-IP",
    }

    for _, header := range geoHeaders {
        if value := r.Header.Get(header); value != "" {
            health.Headers[header] = value
        }
    }

    if !health.LocationActive {
        health.Status = "degraded"
        health.Message = "Geolocation data not available"
    }

    statusCode := http.StatusOK
    if health.Status == "unhealthy" {
        statusCode = http.StatusServiceUnavailable
    }

    api.writeJSONResponse(w, health, statusCode)
}

type HealthResponse struct {
    Status    string                 `json:"status"`
    Timestamp string                 `json:"timestamp"`
    Version   string                 `json:"version"`
    Checks    map[string]HealthCheck `json:"checks"`
    Uptime    string                 `json:"uptime"`
}

type HealthCheck struct {
    Status   string        `json:"status"`
    Duration time.Duration `json:"duration_ms"`
    Message  string        `json:"message,omitempty"`
}

type GeoHealthResponse struct {
    Status         string            `json:"status"`
    Timestamp      string            `json:"timestamp"`
    LocationActive bool              `json:"location_active"`
    Headers        map[string]string `json:"headers"`
    Message        string            `json:"message,omitempty"`
}
```

### Batch Operations

```go
// POST /api/v1/geo/batch/lookup
func (api *GeoAPI) BatchLocationLookup(w http.ResponseWriter, r *http.Request) {
    requestID := generateRequestID()

    var batchRequest BatchLocationRequest
    if err := json.NewDecoder(r.Body).Decode(&batchRequest); err != nil {
        api.writeErrorResponse(w, requestID, "BATCH_001", "Invalid request body", http.StatusBadRequest)
        return
    }

    // Validate batch size
    if len(batchRequest.IPs) > 100 {
        api.writeErrorResponse(w, requestID, "BATCH_002", "Batch size exceeds limit (100)", http.StatusBadRequest)
        return
    }

    results := make([]BatchLocationResult, 0, len(batchRequest.IPs))

    for _, ip := range batchRequest.IPs {
        result := BatchLocationResult{IP: ip}

        if !isValidIP(ip) {
            result.Error = &APIError{
                Code:    "BATCH_003",
                Message: "Invalid IP address",
            }
        } else {
            // Create mock request for IP lookup
            mockReq := &http.Request{Header: make(http.Header)}
            mockReq.Header.Set("CF-Connecting-IP", ip)

            if location := geolocation.FromRequest(mockReq); location != nil {
                result.Location = api.enhanceLocationData(location, r)
                result.Success = true
            } else {
                result.Error = &APIError{
                    Code:    "BATCH_004",
                    Message: "Location not found",
                }
            }
        }

        results = append(results, result)
    }

    response := BatchLocationResponse{
        Success:   true,
        RequestID: requestID,
        Timestamp: time.Now().UTC().Format(time.RFC3339),
        Results:   results,
        Count:     len(results),
    }

    api.writeJSONResponse(w, response, http.StatusOK)
}

type BatchLocationRequest struct {
    IPs []string `json:"ips"`
}

type BatchLocationResponse struct {
    Success   bool                   `json:"success"`
    RequestID string                 `json:"request_id"`
    Timestamp string                 `json:"timestamp"`
    Results   []BatchLocationResult  `json:"results"`
    Count     int                    `json:"count"`
}

type BatchLocationResult struct {
    IP       string        `json:"ip"`
    Success  bool          `json:"success"`
    Location *LocationData `json:"location,omitempty"`
    Error    *APIError     `json:"error,omitempty"`
}
```

## Response Formatting

*Content coming soon...*

## Authentication and Authorization

*Content coming soon...*

## Rate Limiting and Throttling

*Content coming soon...*

## Caching Strategies

*Content coming soon...*

## Error Handling

*Content coming soon...*

## API Documentation

*Content coming soon...*

## Testing Strategies

*Content coming soon...*

## Next Steps

- **[Configuration Reference](config-reference)** - Complete configuration options
- **[Error Handling](error-handling)** - Comprehensive error handling patterns
- **[Analytics & Tracking](analytics)** - User analytics and geographic insights

## Additional Resources

- [REST API Design Best Practices](https://restfulapi.net/)
- [OpenAPI Specification](https://swagger.io/specification/)
- [API Security Checklist](https://github.com/shieldfy/API-Security-Checklist)
