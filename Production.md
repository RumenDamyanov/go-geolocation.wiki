# Production Deployment Guide

Comprehensive guide for deploying go-geolocation applications in production environments with optimal performance, security, and reliability.

## Table of Contents

- [Production Checklist](#production-checklist)
- [Infrastructure Setup](#infrastructure-setup)
- [Performance Optimization](#performance-optimization)
- [Security Hardening](#security-hardening)
- [Monitoring and Observability](#monitoring-and-observability)
- [Scaling Strategies](#scaling-strategies)
- [Deployment Strategies](#deployment-strategies)
- [Disaster Recovery](#disaster-recovery)
- [Maintenance and Updates](#maintenance-and-updates)

## Production Checklist

### Pre-Deployment Checklist

- [ ] **Cloudflare Configuration**
  - [ ] DNS records configured with orange cloud
  - [ ] SSL/TLS certificates valid
  - [ ] Geolocation headers enabled
  - [ ] Security rules configured

- [ ] **Application Configuration**
  - [ ] Environment variables set
  - [ ] Configuration files validated
  - [ ] Secrets properly managed
  - [ ] Logging configured for production

- [ ] **Performance**
  - [ ] Caching strategies implemented
  - [ ] Database connections optimized
  - [ ] Memory usage profiled
  - [ ] Load testing completed

- [ ] **Security**
  - [ ] Input validation implemented
  - [ ] Rate limiting configured
  - [ ] Security headers added
  - [ ] Vulnerability scanning completed

- [ ] **Monitoring**
  - [ ] Health checks implemented
  - [ ] Metrics collection configured
  - [ ] Alerting rules defined
  - [ ] Log aggregation setup

### Post-Deployment Checklist

- [ ] **Verification**
  - [ ] Health check endpoints responding
  - [ ] Geolocation data accurate
  - [ ] Performance within SLA
  - [ ] Error rates acceptable

- [ ] **Monitoring**
  - [ ] Dashboards displaying data
  - [ ] Alerts properly configured
  - [ ] Log retention configured
  - [ ] Backup systems verified

## Infrastructure Setup

### Recommended Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Cloudflare    │────│  Load Balancer  │────│   App Servers   │
│                 │    │                 │    │                 │
│ - SSL/TLS       │    │ - Health Checks │    │ - go-geolocation│
│ - DDoS Guard    │    │ - Sticky Sess.  │    │ - Redis Cache   │
│ - Geo Headers   │    │ - SSL Term.     │    │ - Database      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Docker Configuration

#### Production Dockerfile

```dockerfile
# Build stage
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Production stage
FROM alpine:latest

RUN apk --no-cache add ca-certificates tzdata
WORKDIR /root/

# Copy binary
COPY --from=builder /app/main .

# Create non-root user
RUN addgroup -g 1001 -S appgroup && \
    adduser -u 1001 -S appuser -G appgroup

USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/health || exit 1

EXPOSE 8080
CMD ["./main"]
```

#### Docker Compose for Production

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - GO_ENV=production
      - GEO_ENABLE_CACHING=true
      - GEO_CACHE_TTL=10m
      - GEO_LOG_LEVEL=warn
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
      - postgres
    restart: unless-stopped
    deploy:
      replicas: 3
      resources:
        limits:
          memory: 512M
          cpus: '0.5'
        reservations:
          memory: 256M
          cpus: '0.25'

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 256M
          cpus: '0.25'

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: geoapp
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: '0.5'

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - app
    restart: unless-stopped

volumes:
  redis_data:
  postgres_data:
```

### Kubernetes Deployment

#### Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: geo-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: geo-app
  template:
    metadata:
      labels:
        app: geo-app
    spec:
      containers:
      - name: geo-app
        image: your-registry/geo-app:latest
        ports:
        - containerPort: 8080
        env:
        - name: GO_ENV
          value: "production"
        - name: GEO_ENABLE_CACHING
          value: "true"
        - name: GEO_CACHE_TTL
          value: "10m"
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: geo-secrets
              key: redis-url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
```

#### Service and Ingress

```yaml
apiVersion: v1
kind: Service
metadata:
  name: geo-app-service
spec:
  selector:
    app: geo-app
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: geo-app-ingress
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  tls:
  - hosts:
    - api.yourdomain.com
    secretName: geo-app-tls
  rules:
  - host: api.yourdomain.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: geo-app-service
            port:
              number: 80
```

## Performance Optimization

### Application Performance

#### Optimized Main Application

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "runtime"
    "syscall"
    "time"

    "github.com/rumendamyanov/go-geolocation"
    "your-app/cache"
    "your-app/config"
    "your-app/middleware"
    "your-app/monitoring"
)

func main() {
    // Set GOMAXPROCS to container limit
    runtime.GOMAXPROCS(runtime.NumCPU())

    // Load configuration
    cfg := config.LoadProductionConfig()

    // Initialize caching
    geoCache := cache.NewRedisCache(cfg.Redis.URL, cfg.Cache.TTL)
    defer geoCache.Close()

    // Initialize monitoring
    metrics := monitoring.NewMetrics()

    // Setup middleware stack
    middlewares := []func(http.Handler) http.Handler{
        middleware.Logging(cfg.Log.Level),
        middleware.Metrics(metrics),
        middleware.RateLimit(cfg.Security.RateLimit),
        middleware.Security(cfg.Security),
        middleware.GeoLocation(geoCache),
        middleware.Recovery(),
    }

    // Create server
    server := &http.Server{
        Addr:           ":8080",
        Handler:        setupRoutes(middlewares),
        ReadTimeout:    10 * time.Second,
        WriteTimeout:   10 * time.Second,
        IdleTimeout:    120 * time.Second,
        MaxHeaderBytes: 1 << 20, // 1MB
    }

    // Start server
    go func() {
        log.Printf("Server starting on %s", server.Addr)
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatal("Server failed to start:", err)
        }
    }()

    // Graceful shutdown
    gracefulShutdown(server)
}

func gracefulShutdown(server *http.Server) {
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    log.Println("Shutting down server...")

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Fatal("Server forced to shutdown:", err)
    }

    log.Println("Server exited")
}
```

#### Redis Cache Implementation

```go
package cache

import (
    "encoding/json"
    "time"

    "github.com/go-redis/redis/v8"
    "github.com/rumendamyanov/go-geolocation"
)

type RedisCache struct {
    client *redis.Client
    ttl    time.Duration
}

func NewRedisCache(url string, ttl time.Duration) *RedisCache {
    opt, err := redis.ParseURL(url)
    if err != nil {
        panic(err)
    }

    // Production optimizations
    opt.PoolSize = 20
    opt.MinIdleConns = 5
    opt.MaxRetries = 3
    opt.DialTimeout = 5 * time.Second
    opt.ReadTimeout = 3 * time.Second
    opt.WriteTimeout = 3 * time.Second

    client := redis.NewClient(opt)

    return &RedisCache{
        client: client,
        ttl:    ttl,
    }
}

func (r *RedisCache) Get(ctx context.Context, ip string) (*geolocation.GeoInfo, error) {
    key := "geo:" + ip

    val, err := r.client.Get(ctx, key).Result()
    if err != nil {
        return nil, err
    }

    var geoInfo geolocation.GeoInfo
    err = json.Unmarshal([]byte(val), &geoInfo)
    return &geoInfo, err
}

func (r *RedisCache) Set(ctx context.Context, ip string, geoInfo *geolocation.GeoInfo) error {
    key := "geo:" + ip

    data, err := json.Marshal(geoInfo)
    if err != nil {
        return err
    }

    return r.client.Set(ctx, key, data, r.ttl).Err()
}

func (r *RedisCache) Close() error {
    return r.client.Close()
}
```

### Database Optimization

#### Connection Pool Configuration

```go
package database

import (
    "database/sql"
    "time"

    _ "github.com/lib/pq"
)

func NewDatabase(dsn string) (*sql.DB, error) {
    db, err := sql.Open("postgres", dsn)
    if err != nil {
        return nil, err
    }

    // Production optimizations
    db.SetMaxOpenConns(25)
    db.SetMaxIdleConns(10)
    db.SetConnMaxLifetime(5 * time.Minute)
    db.SetConnMaxIdleTime(30 * time.Second)

    return db, db.Ping()
}
```

#### Query Optimization

```go
package repository

import (
    "context"
    "database/sql"
    "time"
)

type GeoRepository struct {
    db *sql.DB
}

func (r *GeoRepository) LogGeoEvent(ctx context.Context, event GeoEvent) error {
    // Use prepared statements for better performance
    query := `
        INSERT INTO geo_events (ip, country, device, browser, timestamp)
        VALUES ($1, $2, $3, $4, $5)
    `

    _, err := r.db.ExecContext(ctx, query,
        event.IP, event.Country, event.Device, event.Browser, time.Now())

    return err
}

func (r *GeoRepository) GetCountryStats(ctx context.Context) ([]CountryStats, error) {
    // Optimized query with proper indexing
    query := `
        SELECT country, COUNT(*) as requests,
               COUNT(DISTINCT ip) as unique_visitors
        FROM geo_events
        WHERE timestamp > NOW() - INTERVAL '24 hours'
        GROUP BY country
        ORDER BY requests DESC
        LIMIT 50
    `

    rows, err := r.db.QueryContext(ctx, query)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var stats []CountryStats
    for rows.Next() {
        var stat CountryStats
        err := rows.Scan(&stat.Country, &stat.Requests, &stat.UniqueVisitors)
        if err != nil {
            return nil, err
        }
        stats = append(stats, stat)
    }

    return stats, rows.Err()
}
```

## Security Hardening

### Application Security

#### Security Middleware

```go
package middleware

import (
    "net/http"
    "strings"
    "time"

    "golang.org/x/time/rate"
)

type SecurityConfig struct {
    RateLimit       *rate.Limiter
    TrustedProxies  []string
    AllowedOrigins  []string
    CSPPolicy       string
}

func Security(config SecurityConfig) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Rate limiting
            if !config.RateLimit.Allow() {
                http.Error(w, "Rate limit exceeded", http.StatusTooManyRequests)
                return
            }

            // Security headers
            w.Header().Set("X-Content-Type-Options", "nosniff")
            w.Header().Set("X-Frame-Options", "DENY")
            w.Header().Set("X-XSS-Protection", "1; mode=block")
            w.Header().Set("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
            w.Header().Set("Referrer-Policy", "strict-origin-when-cross-origin")

            if config.CSPPolicy != "" {
                w.Header().Set("Content-Security-Policy", config.CSPPolicy)
            }

            // CORS handling
            origin := r.Header.Get("Origin")
            if origin != "" && isAllowedOrigin(origin, config.AllowedOrigins) {
                w.Header().Set("Access-Control-Allow-Origin", origin)
                w.Header().Set("Access-Control-Allow-Credentials", "true")
            }

            // Validate proxy chain
            if !isValidProxyChain(r, config.TrustedProxies) {
                http.Error(w, "Invalid proxy chain", http.StatusForbidden)
                return
            }

            next.ServeHTTP(w, r)
        })
    }
}

func isAllowedOrigin(origin string, allowed []string) bool {
    for _, allowedOrigin := range allowed {
        if origin == allowedOrigin {
            return true
        }
    }
    return false
}

func isValidProxyChain(r *http.Request, trustedProxies []string) bool {
    // Implement proxy validation logic
    // Check X-Forwarded-For chain against trusted proxies
    return true // Simplified for example
}
```

#### Input Validation

```go
package validation

import (
    "fmt"
    "net"
    "regexp"
    "strings"
)

var (
    countryCodeRegex = regexp.MustCompile(`^[A-Z]{2}$`)
    ipRegex         = regexp.MustCompile(`^(?:\d{1,3}\.){3}\d{1,3}$`)
)

type ValidationError struct {
    Field   string
    Message string
}

func (e ValidationError) Error() string {
    return fmt.Sprintf("%s: %s", e.Field, e.Message)
}

func ValidateCountryCode(country string) error {
    if country == "" {
        return ValidationError{"country", "cannot be empty"}
    }

    if !countryCodeRegex.MatchString(country) {
        return ValidationError{"country", "must be a valid ISO 3166-1 alpha-2 code"}
    }

    return nil
}

func ValidateIPAddress(ip string) error {
    if ip == "" {
        return ValidationError{"ip", "cannot be empty"}
    }

    if net.ParseIP(ip) == nil {
        return ValidationError{"ip", "must be a valid IP address"}
    }

    return nil
}

func SanitizeUserAgent(userAgent string) string {
    // Remove potentially dangerous characters
    userAgent = strings.ReplaceAll(userAgent, "<", "")
    userAgent = strings.ReplaceAll(userAgent, ">", "")
    userAgent = strings.ReplaceAll(userAgent, "\"", "")

    // Limit length
    if len(userAgent) > 500 {
        userAgent = userAgent[:500]
    }

    return userAgent
}
```

### Infrastructure Security

#### Firewall Rules

```bash
#!/bin/bash
# production-firewall.sh

# Allow SSH (restrict to management IPs)
ufw allow from 203.0.113.0/24 to any port 22

# Allow HTTP/HTTPS
ufw allow 80/tcp
ufw allow 443/tcp

# Allow application port (internal only)
ufw allow from 10.0.0.0/8 to any port 8080

# Allow Redis (internal only)
ufw allow from 10.0.0.0/8 to any port 6379

# Allow PostgreSQL (internal only)
ufw allow from 10.0.0.0/8 to any port 5432

# Enable firewall
ufw --force enable
```

#### SSL/TLS Configuration

```nginx
# nginx-ssl.conf
server {
    listen 443 ssl http2;
    server_name api.yourdomain.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/api.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.yourdomain.com/privkey.pem;

    # SSL Security
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Proxy to application
    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name api.yourdomain.com;
    return 301 https://$server_name$request_uri;
}
```

## Monitoring and Observability

### Health Checks

```go
package health

import (
    "context"
    "encoding/json"
    "net/http"
    "time"

    "github.com/rumendamyanov/go-geolocation"
)

type HealthChecker struct {
    cache    Cache
    database Database
}

type HealthStatus struct {
    Status    string            `json:"status"`
    Timestamp time.Time         `json:"timestamp"`
    Version   string            `json:"version"`
    Checks    map[string]Check  `json:"checks"`
}

type Check struct {
    Status   string        `json:"status"`
    Duration time.Duration `json:"duration"`
    Error    string        `json:"error,omitempty"`
}

func (h *HealthChecker) HealthHandler(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
    defer cancel()

    status := HealthStatus{
        Status:    "healthy",
        Timestamp: time.Now(),
        Version:   "1.0.0",
        Checks:    make(map[string]Check),
    }

    // Check cache
    cacheStart := time.Now()
    if err := h.checkCache(ctx); err != nil {
        status.Checks["cache"] = Check{
            Status:   "unhealthy",
            Duration: time.Since(cacheStart),
            Error:    err.Error(),
        }
        status.Status = "unhealthy"
    } else {
        status.Checks["cache"] = Check{
            Status:   "healthy",
            Duration: time.Since(cacheStart),
        }
    }

    // Check database
    dbStart := time.Now()
    if err := h.checkDatabase(ctx); err != nil {
        status.Checks["database"] = Check{
            Status:   "unhealthy",
            Duration: time.Since(dbStart),
            Error:    err.Error(),
        }
        status.Status = "unhealthy"
    } else {
        status.Checks["database"] = Check{
            Status:   "healthy",
            Duration: time.Since(dbStart),
        }
    }

    // Check geolocation functionality
    geoStart := time.Now()
    if err := h.checkGeolocation(r); err != nil {
        status.Checks["geolocation"] = Check{
            Status:   "unhealthy",
            Duration: time.Since(geoStart),
            Error:    err.Error(),
        }
        status.Status = "unhealthy"
    } else {
        status.Checks["geolocation"] = Check{
            Status:   "healthy",
            Duration: time.Since(geoStart),
        }
    }

    // Set response status
    if status.Status == "unhealthy" {
        w.WriteHeader(http.StatusServiceUnavailable)
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(status)
}

func (h *HealthChecker) checkCache(ctx context.Context) error {
    return h.cache.Ping(ctx)
}

func (h *HealthChecker) checkDatabase(ctx context.Context) error {
    return h.database.Ping(ctx)
}

func (h *HealthChecker) checkGeolocation(r *http.Request) error {
    location := geolocation.FromRequest(r)
    if location == nil {
        return fmt.Errorf("geolocation returned nil")
    }
    return nil
}

func (h *HealthChecker) ReadinessHandler(w http.ResponseWriter, r *http.Request) {
    // Quick readiness check
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]interface{}{
        "status": "ready",
        "time":   time.Now(),
    })
}
```

### Metrics Collection

```go
package monitoring

import (
    "context"
    "net/http"
    "strconv"
    "time"

    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

type Metrics struct {
    requestsTotal     *prometheus.CounterVec
    requestDuration   *prometheus.HistogramVec
    activeConnections prometheus.Gauge
    cacheHitRate      *prometheus.CounterVec
    geoErrors         *prometheus.CounterVec
}

func NewMetrics() *Metrics {
    m := &Metrics{
        requestsTotal: prometheus.NewCounterVec(
            prometheus.CounterOpts{
                Name: "http_requests_total",
                Help: "Total number of HTTP requests",
            },
            []string{"method", "path", "status", "country"},
        ),
        requestDuration: prometheus.NewHistogramVec(
            prometheus.HistogramOpts{
                Name:    "http_request_duration_seconds",
                Help:    "HTTP request duration in seconds",
                Buckets: prometheus.DefBuckets,
            },
            []string{"method", "path", "country"},
        ),
        activeConnections: prometheus.NewGauge(
            prometheus.GaugeOpts{
                Name: "http_active_connections",
                Help: "Number of active HTTP connections",
            },
        ),
        cacheHitRate: prometheus.NewCounterVec(
            prometheus.CounterOpts{
                Name: "cache_operations_total",
                Help: "Total cache operations",
            },
            []string{"operation", "result"},
        ),
        geoErrors: prometheus.NewCounterVec(
            prometheus.CounterOpts{
                Name: "geolocation_errors_total",
                Help: "Total geolocation errors",
            },
            []string{"type", "country"},
        ),
    }

    prometheus.MustRegister(
        m.requestsTotal,
        m.requestDuration,
        m.activeConnections,
        m.cacheHitRate,
        m.geoErrors,
    )

    return m
}

func (m *Metrics) Middleware() func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()

            // Increment active connections
            m.activeConnections.Inc()
            defer m.activeConnections.Dec()

            // Wrap response writer to capture status
            wrapped := &responseWriter{ResponseWriter: w, statusCode: 200}

            // Get country for metrics
            country := r.Header.Get("CF-IPCountry")
            if country == "" {
                country = "unknown"
            }

            // Process request
            next.ServeHTTP(wrapped, r)

            // Record metrics
            duration := time.Since(start).Seconds()
            status := strconv.Itoa(wrapped.statusCode)

            m.requestsTotal.WithLabelValues(
                r.Method,
                r.URL.Path,
                status,
                country,
            ).Inc()

            m.requestDuration.WithLabelValues(
                r.Method,
                r.URL.Path,
                country,
            ).Observe(duration)
        })
    }
}

func (m *Metrics) RecordCacheHit(operation, result string) {
    m.cacheHitRate.WithLabelValues(operation, result).Inc()
}

func (m *Metrics) RecordGeoError(errorType, country string) {
    m.geoErrors.WithLabelValues(errorType, country).Inc()
}

func (m *Metrics) Handler() http.Handler {
    return promhttp.Handler()
}

type responseWriter struct {
    http.ResponseWriter
    statusCode int
}

func (rw *responseWriter) WriteHeader(code int) {
    rw.statusCode = code
    rw.ResponseWriter.WriteHeader(code)
}
```

### Logging Configuration

```go
package logging

import (
    "os"
    "time"

    "github.com/sirupsen/logrus"
)

func NewProductionLogger() *logrus.Logger {
    logger := logrus.New()

    // JSON formatting for production
    logger.SetFormatter(&logrus.JSONFormatter{
        TimestampFormat: time.RFC3339Nano,
        FieldMap: logrus.FieldMap{
            logrus.FieldKeyTime:  "timestamp",
            logrus.FieldKeyLevel: "level",
            logrus.FieldKeyMsg:   "message",
        },
    })

    // Set log level
    level, err := logrus.ParseLevel(os.Getenv("LOG_LEVEL"))
    if err != nil {
        level = logrus.InfoLevel
    }
    logger.SetLevel(level)

    // Output to stdout for container logging
    logger.SetOutput(os.Stdout)

    return logger
}

func LoggingMiddleware(logger *logrus.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()

            wrapped := &responseWriter{ResponseWriter: w, statusCode: 200}
            next.ServeHTTP(wrapped, r)

            duration := time.Since(start)

            logger.WithFields(logrus.Fields{
                "method":     r.Method,
                "path":       r.URL.Path,
                "status":     wrapped.statusCode,
                "duration":   duration.Milliseconds(),
                "ip":         r.Header.Get("CF-Connecting-IP"),
                "country":    r.Header.Get("CF-IPCountry"),
                "user_agent": r.Header.Get("User-Agent"),
                "cf_ray":     r.Header.Get("CF-Ray"),
            }).Info("HTTP request processed")
        })
    }
}
```

## Scaling Strategies

### Horizontal Scaling

#### Load Balancer Configuration

```nginx
# nginx-load-balancer.conf
upstream geo_app {
    least_conn;
    server app1:8080 max_fails=3 fail_timeout=30s;
    server app2:8080 max_fails=3 fail_timeout=30s;
    server app3:8080 max_fails=3 fail_timeout=30s;

    # Health checks
    keepalive 32;
}

server {
    listen 80;

    location / {
        proxy_pass http://geo_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Connection pooling
        proxy_http_version 1.1;
        proxy_set_header Connection "";

        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
    }

    location /health {
        access_log off;
        proxy_pass http://geo_app;
    }
}
```

#### Auto-Scaling Configuration

```yaml
# kubernetes-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: geo-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: geo-app
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
```

### Vertical Scaling

#### Resource Optimization

```go
package config

import (
    "runtime"
    "runtime/debug"
)

func OptimizeRuntime() {
    // Set GOMAXPROCS to available CPUs
    runtime.GOMAXPROCS(runtime.NumCPU())

    // Optimize garbage collection
    debug.SetGCPercent(100)
    debug.SetMemoryLimit(512 * 1024 * 1024) // 512MB

    // Set memory limit for container environments
    if limit := getMemoryLimitFromCGroup(); limit > 0 {
        debug.SetMemoryLimit(int64(float64(limit) * 0.8))
    }
}

func getMemoryLimitFromCGroup() int64 {
    // Implementation to read memory limit from cgroup
    return 0
}
```

## Deployment Strategies

### Blue-Green Deployment

```bash
#!/bin/bash
# blue-green-deploy.sh

BLUE_SERVICE="geo-app-blue"
GREEN_SERVICE="geo-app-green"
CURRENT_SERVICE=$(kubectl get service geo-app-active -o jsonpath='{.spec.selector.version}')

if [ "$CURRENT_SERVICE" = "blue" ]; then
    NEW_SERVICE="green"
    NEW_DEPLOYMENT="geo-app-green"
else
    NEW_SERVICE="blue"
    NEW_DEPLOYMENT="geo-app-blue"
fi

echo "Deploying to $NEW_SERVICE environment..."

# Deploy new version
kubectl set image deployment/$NEW_DEPLOYMENT app=your-registry/geo-app:$NEW_VERSION

# Wait for rollout
kubectl rollout status deployment/$NEW_DEPLOYMENT

# Health check
echo "Performing health checks..."
for i in {1..10}; do
    if kubectl exec -it deployment/$NEW_DEPLOYMENT -- wget -q --spider http://localhost:8080/health; then
        echo "Health check passed"
        break
    fi
    sleep 10
done

# Switch traffic
echo "Switching traffic to $NEW_SERVICE..."
kubectl patch service geo-app-active -p '{"spec":{"selector":{"version":"'$NEW_SERVICE'"}}}'

echo "Deployment complete!"
```

### Canary Deployment

```yaml
# canary-deployment.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: geo-app-rollout
spec:
  replicas: 5
  strategy:
    canary:
      steps:
      - setWeight: 10
      - pause: {duration: 2m}
      - setWeight: 20
      - pause: {duration: 5m}
      - setWeight: 50
      - pause: {duration: 10m}
      - setWeight: 100
      canaryService: geo-app-canary
      stableService: geo-app-stable
      trafficRouting:
        nginx:
          stableIngress: geo-app-ingress
  selector:
    matchLabels:
      app: geo-app
  template:
    metadata:
      labels:
        app: geo-app
    spec:
      containers:
      - name: geo-app
        image: your-registry/geo-app:latest
```

## Disaster Recovery

### Backup Strategy

```bash
#!/bin/bash
# backup-strategy.sh

# Database backup
pg_dump $DATABASE_URL | gzip > "backup-$(date +%Y%m%d-%H%M%S).sql.gz"

# Redis backup
redis-cli --rdb dump.rdb
gzip dump.rdb

# Configuration backup
tar -czf config-backup-$(date +%Y%m%d).tar.gz /etc/geo-app/

# Upload to S3
aws s3 cp backup-*.sql.gz s3://your-backup-bucket/database/
aws s3 cp dump.rdb.gz s3://your-backup-bucket/redis/
aws s3 cp config-backup-*.tar.gz s3://your-backup-bucket/config/
```

### Recovery Procedures

```bash
#!/bin/bash
# disaster-recovery.sh

echo "Starting disaster recovery..."

# Restore database
latest_backup=$(aws s3 ls s3://your-backup-bucket/database/ | sort | tail -n 1 | awk '{print $4}')
aws s3 cp s3://your-backup-bucket/database/$latest_backup ./
gunzip $latest_backup
psql $DATABASE_URL < ${latest_backup%.gz}

# Restore Redis
aws s3 cp s3://your-backup-bucket/redis/dump.rdb.gz ./
gunzip dump.rdb.gz
redis-cli --rdb dump.rdb

# Restart services
kubectl rollout restart deployment/geo-app

echo "Disaster recovery complete!"
```

## Maintenance and Updates

### Update Strategy

```bash
#!/bin/bash
# update-strategy.sh

# Pre-update checks
echo "Running pre-update checks..."
kubectl get pods -l app=geo-app
kubectl top nodes
kubectl top pods -l app=geo-app

# Create backup
./backup-strategy.sh

# Update application
kubectl set image deployment/geo-app app=your-registry/geo-app:$NEW_VERSION

# Monitor rollout
kubectl rollout status deployment/geo-app --timeout=600s

# Post-update verification
echo "Running post-update verification..."
kubectl exec deployment/geo-app -- wget -q --spider http://localhost:8080/health

# Run integration tests
./run-integration-tests.sh

echo "Update complete!"
```

### Monitoring Dashboard

```yaml
# grafana-dashboard.json
{
  "dashboard": {
    "title": "Go Geolocation Production",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{method}} {{path}}"
          }
        ]
      },
      {
        "title": "Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))",
            "legendFormat": "95th percentile"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "singlestat",
        "targets": [
          {
            "expr": "rate(http_requests_total{status=~\"5..\"}[5m]) / rate(http_requests_total[5m])",
            "legendFormat": "Error Rate"
          }
        ]
      },
      {
        "title": "Cache Hit Rate",
        "type": "singlestat",
        "targets": [
          {
            "expr": "rate(cache_operations_total{result=\"hit\"}[5m]) / rate(cache_operations_total[5m])",
            "legendFormat": "Cache Hit Rate"
          }
        ]
      }
    ]
  }
}
```

## Next Steps

- **[Monitoring Best Practices](analytics)** - Advanced monitoring and analytics
- **[Error Handling](error-handling)** - Production error handling strategies
- **[Configuration Reference](config-reference)** - Complete configuration options
- **[Troubleshooting](troubleshooting)** - Production troubleshooting guide

## Additional Resources

- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)
- [Prometheus Monitoring](https://prometheus.io/docs/practices/naming/)
- [Docker Production Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Go Performance Tuning](https://github.com/dgryski/go-perfbook)
