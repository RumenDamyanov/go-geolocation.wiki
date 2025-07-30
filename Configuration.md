# Configuration Guide

Comprehensive guide for configuring go-geolocation in different environments and use cases.

## Table of Contents

- [Basic Configuration](#basic-configuration)
- [Environment Variables](#environment-variables)
- [Framework-Specific Configuration](#framework-specific-configuration)
- [Production Configuration](#production-configuration)
- [Development Configuration](#development-configuration)
- [Security Configuration](#security-configuration)
- [Performance Configuration](#performance-configuration)
- [Logging Configuration](#logging-configuration)
- [Country Blocking](#country-blocking)
- [Caching Configuration](#caching-configuration)
- [Custom Headers](#custom-headers)
- [Error Handling Configuration](#error-handling-configuration)

## Basic Configuration

### Default Settings

The library works out of the box with sensible defaults:

```go
package main

import (
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        // Uses default configuration
        location := geolocation.FromRequest(r)
        w.Write([]byte("Country: " + location.Country))
    })

    http.ListenAndServe(":8080", nil)
}
```

### Configuration Structure

```go
type Config struct {
    // Basic settings
    EnableSimulation bool   `json:"enable_simulation" yaml:"enable_simulation"`
    DefaultCountry   string `json:"default_country" yaml:"default_country"`

    // Headers
    AddResponseHeaders bool     `json:"add_response_headers" yaml:"add_response_headers"`
    CustomHeaders      []string `json:"custom_headers" yaml:"custom_headers"`

    // Blocking
    EnableBlocking   bool     `json:"enable_blocking" yaml:"enable_blocking"`
    BlockedCountries []string `json:"blocked_countries" yaml:"blocked_countries"`
    AllowedCountries []string `json:"allowed_countries" yaml:"allowed_countries"`

    // Caching
    EnableCaching   bool          `json:"enable_caching" yaml:"enable_caching"`
    CacheTTL        time.Duration `json:"cache_ttl" yaml:"cache_ttl"`
    MaxCacheSize    int           `json:"max_cache_size" yaml:"max_cache_size"`
    CleanupInterval time.Duration `json:"cleanup_interval" yaml:"cleanup_interval"`

    // Logging
    EnableLogging  bool   `json:"enable_logging" yaml:"enable_logging"`
    LogLevel       string `json:"log_level" yaml:"log_level"`
    LogFormat      string `json:"log_format" yaml:"log_format"`
    LogAnalytics   bool   `json:"log_analytics" yaml:"log_analytics"`

    // Performance
    Timeout         time.Duration `json:"timeout" yaml:"timeout"`
    MaxConcurrency  int           `json:"max_concurrency" yaml:"max_concurrency"`

    // Development
    Debug           bool `json:"debug" yaml:"debug"`
    MockData        bool `json:"mock_data" yaml:"mock_data"`
}
```

## Environment Variables

### Standard Environment Variables

```bash
# Basic configuration
GEO_ENABLE_SIMULATION=true
GEO_DEFAULT_COUNTRY=US
GEO_DEBUG=false

# Headers
GEO_ADD_HEADERS=true
GEO_CUSTOM_HEADERS=X-Custom-Country,X-Custom-Device

# Blocking
GEO_ENABLE_BLOCKING=false
GEO_BLOCKED_COUNTRIES=XX,YY,ZZ
GEO_ALLOWED_COUNTRIES=US,CA,GB,DE,FR

# Caching
GEO_ENABLE_CACHING=true
GEO_CACHE_TTL=5m
GEO_MAX_CACHE_SIZE=10000
GEO_CLEANUP_INTERVAL=10m

# Logging
GEO_ENABLE_LOGGING=true
GEO_LOG_LEVEL=info
GEO_LOG_FORMAT=json
GEO_LOG_ANALYTICS=false

# Performance
GEO_TIMEOUT=30s
GEO_MAX_CONCURRENCY=100
```

### Loading Configuration from Environment

```go
package config

import (
    "os"
    "strconv"
    "strings"
    "time"
)

type GeoConfig struct {
    EnableSimulation   bool
    DefaultCountry     string
    AddResponseHeaders bool
    CustomHeaders      []string
    EnableBlocking     bool
    BlockedCountries   []string
    AllowedCountries   []string
    EnableCaching      bool
    CacheTTL           time.Duration
    MaxCacheSize       int
    CleanupInterval    time.Duration
    EnableLogging      bool
    LogLevel           string
    LogFormat          string
    LogAnalytics       bool
    Timeout            time.Duration
    MaxConcurrency     int
    Debug              bool
}

func LoadFromEnv() *GeoConfig {
    return &GeoConfig{
        EnableSimulation:   getBoolEnv("GEO_ENABLE_SIMULATION", true),
        DefaultCountry:     getStringEnv("GEO_DEFAULT_COUNTRY", "US"),
        AddResponseHeaders: getBoolEnv("GEO_ADD_HEADERS", true),
        CustomHeaders:      getStringSliceEnv("GEO_CUSTOM_HEADERS", []string{}),
        EnableBlocking:     getBoolEnv("GEO_ENABLE_BLOCKING", false),
        BlockedCountries:   getStringSliceEnv("GEO_BLOCKED_COUNTRIES", []string{}),
        AllowedCountries:   getStringSliceEnv("GEO_ALLOWED_COUNTRIES", []string{}),
        EnableCaching:      getBoolEnv("GEO_ENABLE_CACHING", true),
        CacheTTL:           getDurationEnv("GEO_CACHE_TTL", 5*time.Minute),
        MaxCacheSize:       getIntEnv("GEO_MAX_CACHE_SIZE", 10000),
        CleanupInterval:    getDurationEnv("GEO_CLEANUP_INTERVAL", 10*time.Minute),
        EnableLogging:      getBoolEnv("GEO_ENABLE_LOGGING", true),
        LogLevel:           getStringEnv("GEO_LOG_LEVEL", "info"),
        LogFormat:          getStringEnv("GEO_LOG_FORMAT", "json"),
        LogAnalytics:       getBoolEnv("GEO_LOG_ANALYTICS", false),
        Timeout:            getDurationEnv("GEO_TIMEOUT", 30*time.Second),
        MaxConcurrency:     getIntEnv("GEO_MAX_CONCURRENCY", 100),
        Debug:              getBoolEnv("GEO_DEBUG", false),
    }
}

// Helper functions
func getStringEnv(key, defaultValue string) string {
    if value := os.Getenv(key); value != "" {
        return value
    }
    return defaultValue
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

func getStringSliceEnv(key string, defaultValue []string) []string {
    if value := os.Getenv(key); value != "" {
        return strings.Split(value, ",")
    }
    return defaultValue
}
```

## Framework-Specific Configuration

### Gin Configuration

```go
package main

import (
    "github.com/gin-gonic/gin"
    "your-project/config"
    "your-project/middleware"
)

func main() {
    // Load configuration
    cfg := config.LoadFromEnv()

    r := gin.Default()

    // Configure geolocation middleware for Gin
    geoConfig := middleware.GeoConfig{
        Skipper: func(c *gin.Context) bool {
            return c.Request.URL.Path == "/health"
        },
        AddHeaders:       cfg.AddResponseHeaders,
        EnableBlocking:   cfg.EnableBlocking,
        BlockedCountries: cfg.BlockedCountries,
        AllowedCountries: cfg.AllowedCountries,
    }

    r.Use(middleware.GeoLocationWithConfig(geoConfig))

    // Routes
    r.GET("/", homeHandler)

    r.Run(":8080")
}
```

### Echo Configuration

```go
package main

import (
    "github.com/labstack/echo/v4"
    "your-project/config"
    "your-project/middleware"
)

func main() {
    // Load configuration
    cfg := config.LoadFromEnv()

    e := echo.New()

    // Configure geolocation middleware for Echo
    geoConfig := middleware.GeoConfig{
        Skipper: func(c echo.Context) bool {
            return c.Request().URL.Path == "/health"
        },
        AddHeaders:       cfg.AddResponseHeaders,
        EnableBlocking:   cfg.EnableBlocking,
        BlockedCountries: cfg.BlockedCountries,
        AllowedCountries: cfg.AllowedCountries,
    }

    e.Use(middleware.GeoLocationWithConfig(geoConfig))

    // Routes
    e.GET("/", homeHandler)

    e.Logger.Fatal(e.Start(":8080"))
}
```

### Fiber Configuration

```go
package main

import (
    "github.com/gofiber/fiber/v2"
    "your-project/config"
    "your-project/middleware"
)

func main() {
    // Load configuration
    cfg := config.LoadFromEnv()

    app := fiber.New()

    // Configure geolocation middleware for Fiber
    geoConfig := middleware.GeoConfig{
        Skip: func(c *fiber.Ctx) bool {
            return c.Path() == "/health"
        },
        AddHeaders:       cfg.AddResponseHeaders,
        EnableBlocking:   cfg.EnableBlocking,
        BlockedCountries: cfg.BlockedCountries,
        AllowedCountries: cfg.AllowedCountries,
    }

    app.Use(middleware.GeoLocationWithConfig(geoConfig))

    // Routes
    app.Get("/", homeHandler)

    app.Listen(":8080")
}
```

## Production Configuration

### Production Environment Variables

```bash
# Production settings
GEO_ENABLE_SIMULATION=false
GEO_DEFAULT_COUNTRY=US
GEO_DEBUG=false

# Security
GEO_ENABLE_BLOCKING=true
GEO_BLOCKED_COUNTRIES=XX,YY
GEO_ALLOWED_COUNTRIES=

# Performance
GEO_ENABLE_CACHING=true
GEO_CACHE_TTL=10m
GEO_MAX_CACHE_SIZE=50000
GEO_CLEANUP_INTERVAL=5m
GEO_TIMEOUT=10s
GEO_MAX_CONCURRENCY=500

# Logging
GEO_ENABLE_LOGGING=true
GEO_LOG_LEVEL=warn
GEO_LOG_FORMAT=json
GEO_LOG_ANALYTICS=true

# Headers (minimal in production)
GEO_ADD_HEADERS=false
```

### Production Configuration File

```yaml
# config/production.yaml
geolocation:
  enable_simulation: false
  default_country: "US"
  debug: false

  headers:
    add_response_headers: false
    custom_headers: []

  blocking:
    enable_blocking: true
    blocked_countries: ["XX", "YY"]
    allowed_countries: []

  caching:
    enable_caching: true
    cache_ttl: "10m"
    max_cache_size: 50000
    cleanup_interval: "5m"

  logging:
    enable_logging: true
    log_level: "warn"
    log_format: "json"
    log_analytics: true

  performance:
    timeout: "10s"
    max_concurrency: 500
```

### Loading YAML Configuration

```go
package config

import (
    "io/ioutil"
    "gopkg.in/yaml.v2"
)

type YAMLConfig struct {
    Geolocation GeoConfig `yaml:"geolocation"`
}

func LoadFromYAML(filename string) (*GeoConfig, error) {
    data, err := ioutil.ReadFile(filename)
    if err != nil {
        return nil, err
    }

    var config YAMLConfig
    err = yaml.Unmarshal(data, &config)
    if err != nil {
        return nil, err
    }

    return &config.Geolocation, nil
}

// Merge environment variables with YAML config
func LoadConfig(yamlFile string) (*GeoConfig, error) {
    // Load from YAML first
    config, err := LoadFromYAML(yamlFile)
    if err != nil {
        // Fall back to environment variables
        config = LoadFromEnv()
    }

    // Override with environment variables if they exist
    if os.Getenv("GEO_ENABLE_SIMULATION") != "" {
        config.EnableSimulation = getBoolEnv("GEO_ENABLE_SIMULATION", config.EnableSimulation)
    }
    if os.Getenv("GEO_DEFAULT_COUNTRY") != "" {
        config.DefaultCountry = getStringEnv("GEO_DEFAULT_COUNTRY", config.DefaultCountry)
    }
    // ... continue for all fields

    return config, nil
}
```

## Development Configuration

### Development Environment Variables

```bash
# Development settings
GEO_ENABLE_SIMULATION=true
GEO_DEFAULT_COUNTRY=US
GEO_DEBUG=true

# No blocking in development
GEO_ENABLE_BLOCKING=false

# Minimal caching in development
GEO_ENABLE_CACHING=false
GEO_CACHE_TTL=1m

# Verbose logging
GEO_ENABLE_LOGGING=true
GEO_LOG_LEVEL=debug
GEO_LOG_FORMAT=text
GEO_LOG_ANALYTICS=true

# Headers enabled for debugging
GEO_ADD_HEADERS=true
GEO_CUSTOM_HEADERS=X-Debug-Country,X-Debug-Device
```

### Development Helper Functions

```go
package config

import (
    "log"
    "os"
)

func LoadDevelopmentConfig() *GeoConfig {
    config := &GeoConfig{
        EnableSimulation:   true,
        DefaultCountry:     "US",
        AddResponseHeaders: true,
        CustomHeaders:      []string{"X-Debug-Country", "X-Debug-Device", "X-Debug-Language"},
        EnableBlocking:     false,
        BlockedCountries:   []string{},
        AllowedCountries:   []string{},
        EnableCaching:      false,
        CacheTTL:           1 * time.Minute,
        MaxCacheSize:       100,
        CleanupInterval:    1 * time.Minute,
        EnableLogging:      true,
        LogLevel:           "debug",
        LogFormat:          "text",
        LogAnalytics:       true,
        Timeout:            30 * time.Second,
        MaxConcurrency:     10,
        Debug:              true,
    }

    return config
}

func LoadConfigForEnvironment() *GeoConfig {
    env := os.Getenv("GO_ENV")

    switch env {
    case "production":
        return LoadProductionConfig()
    case "staging":
        return LoadStagingConfig()
    case "development":
        return LoadDevelopmentConfig()
    default:
        log.Printf("Unknown environment '%s', using development config", env)
        return LoadDevelopmentConfig()
    }
}

func LoadProductionConfig() *GeoConfig {
    config, err := LoadFromYAML("config/production.yaml")
    if err != nil {
        log.Printf("Failed to load production config: %v, using environment variables", err)
        return LoadFromEnv()
    }
    return config
}

func LoadStagingConfig() *GeoConfig {
    config, err := LoadFromYAML("config/staging.yaml")
    if err != nil {
        log.Printf("Failed to load staging config: %v, using environment variables", err)
        return LoadFromEnv()
    }
    return config
}
```

## Security Configuration

### Secure Headers Configuration

```go
package middleware

import (
    "crypto/rand"
    "encoding/hex"
    "net/http"
)

type SecurityConfig struct {
    // IP Security
    TrustedProxies   []string `json:"trusted_proxies"`
    AllowPrivateIPs  bool     `json:"allow_private_ips"`

    // Header Security
    SecureHeaders    bool     `json:"secure_headers"`
    RemoveSensitive  bool     `json:"remove_sensitive"`

    // Rate Limiting
    EnableRateLimit  bool     `json:"enable_rate_limit"`
    RequestsPerMinute int     `json:"requests_per_minute"`

    // CSRF Protection
    EnableCSRF       bool     `json:"enable_csrf"`
    CSRFSecret       string   `json:"csrf_secret"`
}

func SecurityMiddleware(config SecurityConfig) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Add security headers
            if config.SecureHeaders {
                addSecurityHeaders(w)
            }

            // Remove sensitive headers from response
            if config.RemoveSensitive {
                removeSensitiveHeaders(w)
            }

            // Validate IP
            if !config.AllowPrivateIPs && isPrivateIP(r.RemoteAddr) {
                http.Error(w, "Private IPs not allowed", http.StatusForbidden)
                return
            }

            next.ServeHTTP(w, r)
        })
    }
}

func addSecurityHeaders(w http.ResponseWriter) {
    w.Header().Set("X-Content-Type-Options", "nosniff")
    w.Header().Set("X-Frame-Options", "DENY")
    w.Header().Set("X-XSS-Protection", "1; mode=block")
    w.Header().Set("Referrer-Policy", "strict-origin-when-cross-origin")
    w.Header().Set("Content-Security-Policy", "default-src 'self'")
}

func removeSensitiveHeaders(w http.ResponseWriter) {
    // Remove headers that might leak server information
    w.Header().Del("Server")
    w.Header().Del("X-Powered-By")
}

func generateCSRFToken() string {
    bytes := make([]byte, 32)
    rand.Read(bytes)
    return hex.EncodeToString(bytes)
}

func isPrivateIP(ip string) bool {
    // Implement private IP range checking
    // 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
    return false // Simplified for example
}
```

### Environment-specific Security

```bash
# Production security
GEO_TRUSTED_PROXIES=10.0.0.0/8,172.16.0.0/12
GEO_ALLOW_PRIVATE_IPS=false
GEO_SECURE_HEADERS=true
GEO_REMOVE_SENSITIVE=true
GEO_ENABLE_RATE_LIMIT=true
GEO_REQUESTS_PER_MINUTE=60

# Development security (relaxed)
GEO_TRUSTED_PROXIES=
GEO_ALLOW_PRIVATE_IPS=true
GEO_SECURE_HEADERS=false
GEO_REMOVE_SENSITIVE=false
GEO_ENABLE_RATE_LIMIT=false
```

## Performance Configuration

### High-Performance Settings

```go
package config

type PerformanceConfig struct {
    // Caching
    EnableCaching     bool          `json:"enable_caching"`
    CacheTTL          time.Duration `json:"cache_ttl"`
    MaxCacheSize      int           `json:"max_cache_size"`
    CacheShards       int           `json:"cache_shards"`

    // Connection Pooling
    MaxIdleConns      int           `json:"max_idle_conns"`
    MaxOpenConns      int           `json:"max_open_conns"`
    ConnMaxLifetime   time.Duration `json:"conn_max_lifetime"`

    // Timeouts
    ReadTimeout       time.Duration `json:"read_timeout"`
    WriteTimeout      time.Duration `json:"write_timeout"`
    IdleTimeout       time.Duration `json:"idle_timeout"`

    // Concurrency
    MaxConcurrency    int           `json:"max_concurrency"`
    WorkerPoolSize    int           `json:"worker_pool_size"`

    // Compression
    EnableCompression bool          `json:"enable_compression"`
    CompressionLevel  int           `json:"compression_level"`
}

func OptimizedPerformanceConfig() *PerformanceConfig {
    return &PerformanceConfig{
        EnableCaching:     true,
        CacheTTL:          10 * time.Minute,
        MaxCacheSize:      100000,
        CacheShards:       16,
        MaxIdleConns:      100,
        MaxOpenConns:      1000,
        ConnMaxLifetime:   time.Hour,
        ReadTimeout:       5 * time.Second,
        WriteTimeout:      5 * time.Second,
        IdleTimeout:       60 * time.Second,
        MaxConcurrency:    1000,
        WorkerPoolSize:    runtime.NumCPU() * 2,
        EnableCompression: true,
        CompressionLevel:  6,
    }
}
```

### Memory-Optimized Settings

```bash
# Memory-optimized configuration
GEO_ENABLE_CACHING=true
GEO_CACHE_TTL=5m
GEO_MAX_CACHE_SIZE=10000
GEO_CLEANUP_INTERVAL=2m
GEO_MAX_CONCURRENCY=100
GEO_WORKER_POOL_SIZE=4
```

## Logging Configuration

### Structured Logging Configuration

```go
package config

import (
    "github.com/sirupsen/logrus"
    "os"
)

type LogConfig struct {
    Level      string `json:"level"`
    Format     string `json:"format"`
    Output     string `json:"output"`
    Analytics  bool   `json:"analytics"`
    Structured bool   `json:"structured"`
}

func SetupLogging(config LogConfig) *logrus.Logger {
    logger := logrus.New()

    // Set log level
    level, err := logrus.ParseLevel(config.Level)
    if err != nil {
        level = logrus.InfoLevel
    }
    logger.SetLevel(level)

    // Set format
    if config.Format == "json" || config.Structured {
        logger.SetFormatter(&logrus.JSONFormatter{
            TimestampFormat: "2006-01-02T15:04:05.000Z07:00",
        })
    } else {
        logger.SetFormatter(&logrus.TextFormatter{
            FullTimestamp: true,
        })
    }

    // Set output
    switch config.Output {
    case "stdout":
        logger.SetOutput(os.Stdout)
    case "stderr":
        logger.SetOutput(os.Stderr)
    default:
        if config.Output != "" {
            file, err := os.OpenFile(config.Output, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0666)
            if err == nil {
                logger.SetOutput(file)
            }
        }
    }

    return logger
}
```

### Log Levels and Formats

```bash
# Logging configuration
GEO_LOG_LEVEL=info        # debug, info, warn, error
GEO_LOG_FORMAT=json       # json, text
GEO_LOG_OUTPUT=stdout     # stdout, stderr, /path/to/file
GEO_LOG_ANALYTICS=true
GEO_LOG_STRUCTURED=true
```

## Country Blocking

### Advanced Blocking Configuration

```go
package config

import (
    "regexp"
    "strings"
)

type BlockingConfig struct {
    EnableBlocking    bool     `json:"enable_blocking"`
    BlockedCountries  []string `json:"blocked_countries"`
    AllowedCountries  []string `json:"allowed_countries"`
    BlockedRegions    []string `json:"blocked_regions"`

    // Advanced rules
    BlockingRules     []BlockingRule `json:"blocking_rules"`
    WhitelistIPs      []string       `json:"whitelist_ips"`
    BlacklistIPs      []string       `json:"blacklist_ips"`

    // Custom messages
    BlockedMessage    string `json:"blocked_message"`
    CustomErrorPage   string `json:"custom_error_page"`
}

type BlockingRule struct {
    Name        string   `json:"name"`
    Countries   []string `json:"countries"`
    UserAgents  []string `json:"user_agents"`
    IPRanges    []string `json:"ip_ranges"`
    Action      string   `json:"action"` // block, allow, redirect
    Target      string   `json:"target"` // for redirects
}

func (bc *BlockingConfig) IsBlocked(country, userAgent, ip string) (bool, string) {
    // Check whitelist first
    if bc.isWhitelisted(ip) {
        return false, ""
    }

    // Check blacklist
    if bc.isBlacklisted(ip) {
        return true, "IP blacklisted"
    }

    // Check country blocking
    if bc.EnableBlocking {
        if len(bc.AllowedCountries) > 0 {
            if !contains(bc.AllowedCountries, country) {
                return true, "Country not allowed"
            }
        }

        if contains(bc.BlockedCountries, country) {
            return true, "Country blocked"
        }
    }

    // Check custom rules
    for _, rule := range bc.BlockingRules {
        if bc.matchesRule(rule, country, userAgent, ip) {
            if rule.Action == "block" {
                return true, "Blocked by rule: " + rule.Name
            }
        }
    }

    return false, ""
}

func (bc *BlockingConfig) isWhitelisted(ip string) bool {
    return contains(bc.WhitelistIPs, ip)
}

func (bc *BlockingConfig) isBlacklisted(ip string) bool {
    return contains(bc.BlacklistIPs, ip)
}

func (bc *BlockingConfig) matchesRule(rule BlockingRule, country, userAgent, ip string) bool {
    // Check country
    if len(rule.Countries) > 0 && !contains(rule.Countries, country) {
        return false
    }

    // Check user agent patterns
    if len(rule.UserAgents) > 0 {
        matched := false
        for _, pattern := range rule.UserAgents {
            if matched, _ := regexp.MatchString(pattern, userAgent); matched {
                matched = true
                break
            }
        }
        if !matched {
            return false
        }
    }

    // Check IP ranges (simplified)
    if len(rule.IPRanges) > 0 {
        // Implement CIDR matching here
    }

    return true
}

func contains(slice []string, item string) bool {
    for _, s := range slice {
        if strings.EqualFold(s, item) {
            return true
        }
    }
    return false
}
```

### Blocking Configuration Examples

```yaml
# config/blocking.yaml
blocking:
  enable_blocking: true
  blocked_countries: ["XX", "YY"]
  allowed_countries: []
  blocked_regions: []

  blocking_rules:
    - name: "Block specific bots"
      countries: []
      user_agents: [".*bot.*", ".*crawler.*"]
      action: "block"

    - name: "Redirect EU users"
      countries: ["DE", "FR", "IT", "ES"]
      action: "redirect"
      target: "https://eu.example.com"

  whitelist_ips: ["192.168.1.0/24", "10.0.0.0/8"]
  blacklist_ips: []

  blocked_message: "Access denied from your location"
  custom_error_page: "/blocked.html"
```

## Caching Configuration

### Advanced Caching

```go
package cache

import (
    "sync"
    "time"
    "github.com/rumendamyanov/go-geolocation"
)

type CacheConfig struct {
    Enabled         bool          `json:"enabled"`
    TTL             time.Duration `json:"ttl"`
    MaxSize         int           `json:"max_size"`
    Shards          int           `json:"shards"`
    CleanupInterval time.Duration `json:"cleanup_interval"`

    // Cache strategies
    Strategy        string        `json:"strategy"` // lru, lfu, ttl
    EvictionPolicy  string        `json:"eviction_policy"`

    // Persistence
    Persistent      bool          `json:"persistent"`
    StoragePath     string        `json:"storage_path"`

    // Metrics
    EnableMetrics   bool          `json:"enable_metrics"`
}

type ShardedCache struct {
    shards   []*CacheShard
    config   CacheConfig
    metrics  *CacheMetrics
}

type CacheShard struct {
    data    map[string]*CacheEntry
    mutex   sync.RWMutex
    lastCleanup time.Time
}

type CacheEntry struct {
    Data      *geolocation.GeoInfo
    Timestamp time.Time
    Hits      int64
    LastAccess time.Time
}

type CacheMetrics struct {
    Hits        int64
    Misses      int64
    Evictions   int64
    Size        int64
    mutex       sync.RWMutex
}

func NewShardedCache(config CacheConfig) *ShardedCache {
    shards := make([]*CacheShard, config.Shards)
    for i := range shards {
        shards[i] = &CacheShard{
            data: make(map[string]*CacheEntry),
        }
    }

    cache := &ShardedCache{
        shards:  shards,
        config:  config,
        metrics: &CacheMetrics{},
    }

    // Start cleanup goroutine
    if config.CleanupInterval > 0 {
        go cache.startCleanup()
    }

    return cache
}

func (sc *ShardedCache) Get(key string) (*geolocation.GeoInfo, bool) {
    shard := sc.getShard(key)
    shard.mutex.RLock()
    defer shard.mutex.RUnlock()

    entry, exists := shard.data[key]
    if !exists {
        sc.metrics.recordMiss()
        return nil, false
    }

    // Check TTL
    if time.Since(entry.Timestamp) > sc.config.TTL {
        sc.metrics.recordMiss()
        return nil, false
    }

    // Update access info
    entry.Hits++
    entry.LastAccess = time.Now()

    sc.metrics.recordHit()
    return entry.Data, true
}

func (sc *ShardedCache) Set(key string, data *geolocation.GeoInfo) {
    shard := sc.getShard(key)
    shard.mutex.Lock()
    defer shard.mutex.Unlock()

    entry := &CacheEntry{
        Data:       data,
        Timestamp:  time.Now(),
        Hits:       0,
        LastAccess: time.Now(),
    }

    shard.data[key] = entry

    // Check size limits
    if len(shard.data) > sc.config.MaxSize/sc.config.Shards {
        sc.evict(shard)
    }
}

func (sc *ShardedCache) getShard(key string) *CacheShard {
    hash := sc.hash(key)
    return sc.shards[hash%len(sc.shards)]
}

func (sc *ShardedCache) hash(key string) int {
    h := 0
    for _, c := range key {
        h = 31*h + int(c)
    }
    if h < 0 {
        h = -h
    }
    return h
}

func (sc *ShardedCache) evict(shard *CacheShard) {
    // Implement eviction strategy (LRU, LFU, etc.)
    switch sc.config.Strategy {
    case "lru":
        sc.evictLRU(shard)
    case "lfu":
        sc.evictLFU(shard)
    default:
        sc.evictOldest(shard)
    }
}

func (sc *ShardedCache) evictLRU(shard *CacheShard) {
    var oldestKey string
    var oldestTime time.Time = time.Now()

    for key, entry := range shard.data {
        if entry.LastAccess.Before(oldestTime) {
            oldestTime = entry.LastAccess
            oldestKey = key
        }
    }

    if oldestKey != "" {
        delete(shard.data, oldestKey)
        sc.metrics.recordEviction()
    }
}

func (sc *ShardedCache) startCleanup() {
    ticker := time.NewTicker(sc.config.CleanupInterval)
    defer ticker.Stop()

    for range ticker.C {
        sc.cleanup()
    }
}

func (sc *ShardedCache) cleanup() {
    now := time.Now()

    for _, shard := range sc.shards {
        shard.mutex.Lock()
        for key, entry := range shard.data {
            if now.Sub(entry.Timestamp) > sc.config.TTL {
                delete(shard.data, key)
                sc.metrics.recordEviction()
            }
        }
        shard.mutex.Unlock()
    }
}

func (cm *CacheMetrics) recordHit() {
    cm.mutex.Lock()
    cm.Hits++
    cm.mutex.Unlock()
}

func (cm *CacheMetrics) recordMiss() {
    cm.mutex.Lock()
    cm.Misses++
    cm.mutex.Unlock()
}

func (cm *CacheMetrics) recordEviction() {
    cm.mutex.Lock()
    cm.Evictions++
    cm.mutex.Unlock()
}

func (cm *CacheMetrics) GetStats() (hits, misses, evictions int64, hitRate float64) {
    cm.mutex.RLock()
    hits = cm.Hits
    misses = cm.Misses
    evictions = cm.Evictions
    cm.mutex.RUnlock()

    total := hits + misses
    if total > 0 {
        hitRate = float64(hits) / float64(total)
    }

    return
}
```

## Custom Headers

### Header Configuration

```go
package config

type HeaderConfig struct {
    AddResponseHeaders bool              `json:"add_response_headers"`
    CustomHeaders      map[string]string `json:"custom_headers"`

    // Security headers
    SecurityHeaders    bool              `json:"security_headers"`
    CORSHeaders        bool              `json:"cors_headers"`

    // Information headers
    CountryHeader      string            `json:"country_header"`
    IPHeader           string            `json:"ip_header"`
    DeviceHeader       string            `json:"device_header"`
    LanguageHeader     string            `json:"language_header"`

    // Custom header templates
    HeaderTemplates    map[string]string `json:"header_templates"`
}

func DefaultHeaderConfig() HeaderConfig {
    return HeaderConfig{
        AddResponseHeaders: true,
        CustomHeaders:      make(map[string]string),
        SecurityHeaders:    true,
        CORSHeaders:        false,
        CountryHeader:      "X-User-Country",
        IPHeader:           "X-User-IP",
        DeviceHeader:       "X-User-Device",
        LanguageHeader:     "X-User-Language",
        HeaderTemplates: map[string]string{
            "X-Geo-Info": "Country:{{.Country}} Device:{{.Device}} Lang:{{.Language}}",
            "X-Location": "{{.Country}}-{{.IP}}",
        },
    }
}
```

## Error Handling Configuration

### Error Configuration

```go
package config

type ErrorConfig struct {
    EnableCustomErrors bool              `json:"enable_custom_errors"`
    ErrorTemplates     map[string]string `json:"error_templates"`
    ErrorPages         map[string]string `json:"error_pages"`

    // Logging
    LogErrors          bool              `json:"log_errors"`
    LogLevel           string            `json:"log_level"`

    // Fallback behavior
    FallbackCountry    string            `json:"fallback_country"`
    FallbackBehavior   string            `json:"fallback_behavior"`

    // Retry configuration
    EnableRetry        bool              `json:"enable_retry"`
    MaxRetries         int               `json:"max_retries"`
    RetryDelay         time.Duration     `json:"retry_delay"`
}

func DefaultErrorConfig() ErrorConfig {
    return ErrorConfig{
        EnableCustomErrors: true,
        ErrorTemplates: map[string]string{
            "blocked":      "Access denied from {{.Country}}",
            "unavailable":  "Service unavailable in {{.Country}}",
            "invalid":      "Invalid request from {{.IP}}",
        },
        ErrorPages: map[string]string{
            "blocked":      "/error/blocked.html",
            "unavailable":  "/error/unavailable.html",
        },
        LogErrors:       true,
        LogLevel:        "warn",
        FallbackCountry: "US",
        FallbackBehavior: "allow",
        EnableRetry:     true,
        MaxRetries:      3,
        RetryDelay:      100 * time.Millisecond,
    }
}
```

## Complete Configuration Example

### Full Configuration File

```yaml
# config/app.yaml
app:
  name: "geolocation-service"
  version: "1.0.0"
  environment: "production"

geolocation:
  # Basic settings
  enable_simulation: false
  default_country: "US"
  debug: false

  # Headers
  headers:
    add_response_headers: true
    custom_headers:
      X-Service-Version: "1.0.0"
      X-Service-Name: "geo-service"
    security_headers: true
    cors_headers: false
    country_header: "X-User-Country"
    ip_header: "X-User-IP"
    device_header: "X-User-Device"
    language_header: "X-User-Language"

  # Blocking
  blocking:
    enable_blocking: true
    blocked_countries: ["XX", "YY"]
    allowed_countries: []
    blocking_rules:
      - name: "Block bots"
        user_agents: [".*bot.*"]
        action: "block"
    whitelist_ips: ["192.168.1.0/24"]
    blocked_message: "Access denied"

  # Caching
  caching:
    enabled: true
    ttl: "10m"
    max_size: 50000
    shards: 16
    cleanup_interval: "5m"
    strategy: "lru"
    persistent: false
    enable_metrics: true

  # Logging
  logging:
    enable_logging: true
    log_level: "info"
    log_format: "json"
    log_output: "stdout"
    log_analytics: true
    structured: true

  # Performance
  performance:
    timeout: "10s"
    max_concurrency: 1000
    enable_compression: true
    compression_level: 6

  # Security
  security:
    trusted_proxies: ["10.0.0.0/8"]
    allow_private_ips: false
    secure_headers: true
    remove_sensitive: true
    enable_rate_limit: true
    requests_per_minute: 60

  # Error handling
  errors:
    enable_custom_errors: true
    log_errors: true
    log_level: "warn"
    fallback_country: "US"
    fallback_behavior: "allow"
    enable_retry: true
    max_retries: 3
    retry_delay: "100ms"
```

## Next Steps

- **[Cloudflare Setup](cloudflare-setup)** - Configure Cloudflare for optimal geolocation
- **[Production Deployment](production)** - Deploy in production environments
- **[Error Handling](error-handling)** - Advanced error handling strategies
- **[API Reference](api-reference)** - Complete API documentation
