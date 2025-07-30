# Installation & Setup

Complete guide for installing and setting up the go-geolocation module in your Go project.

## System Requirements

- **Go Version**: 1.16 or later
- **Dependencies**: Standard library only (no external dependencies)
- **Platform**: Cross-platform (Linux, macOS, Windows)

## Installation

### Go Modules (Recommended)

Install using Go modules in your project:

```sh
go get github.com/rumendamyanov/go-geolocation
```

### Verify Installation

Create a simple test file to verify the installation:

```go
package main

import (
    "fmt"
    "github.com/rumendamyanov/go-geolocation"
)

func main() {
    fmt.Println("go-geolocation installed successfully!")

    // Test with simulation
    countries := geolocation.GetAvailableCountries()
    fmt.Printf("Available countries: %v\n", countries)
}
```

Run the test:

```sh
go run test.go
```

## Project Setup

### New Project Setup

If you're starting a new project:

```sh
# Create new project directory
mkdir my-geo-app
cd my-geo-app

# Initialize Go module
go mod init my-geo-app

# Install go-geolocation
go get github.com/rumendamyanov/go-geolocation

# Create main.go
cat > main.go << 'EOF'
package main

import (
    "fmt"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

func handler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)
    fmt.Fprintf(w, "Hello from %s! IP: %s", location.Country, location.IP)
}

func main() {
    http.HandleFunc("/", handler)
    fmt.Println("Server starting on :8080")
    http.ListenAndServe(":8080", nil)
}
EOF

# Run the server
go run main.go
```

### Existing Project Integration

To add to an existing Go project:

```sh
# In your existing project directory
go get github.com/rumendamyanov/go-geolocation

# Update your imports
```

Add to your Go files:

```go
import "github.com/rumendamyanov/go-geolocation"
```

## Development Environment Setup

### Local Development Configuration

For local development, set up environment variables:

```sh
# .env file (optional)
ENV=development
TEST_COUNTRY=US
DEBUG_GEO=true
```

### Development Helper Script

Create a development script for easy testing:

```sh
#!/bin/bash
# dev.sh

# Set development environment
export ENV=development
export TEST_COUNTRY=${1:-US}

echo "Starting development server..."
echo "Test country: $TEST_COUNTRY"
echo "Visit: http://localhost:8080"

go run main.go
```

Make it executable:

```sh
chmod +x dev.sh

# Run with different countries
./dev.sh US
./dev.sh DE
./dev.sh JP
```

### IDE Configuration

#### VS Code Setup

Create `.vscode/settings.json`:

```json
{
    "go.testFlags": ["-v"],
    "go.buildTags": "development",
    "go.lintTool": "golangci-lint",
    "editor.formatOnSave": true
}
```

Create `.vscode/launch.json` for debugging:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch Development Server",
            "type": "go",
            "request": "launch",
            "mode": "auto",
            "program": "${workspaceFolder}/main.go",
            "env": {
                "ENV": "development",
                "TEST_COUNTRY": "US"
            },
            "args": []
        }
    ]
}
```

#### GoLand/IntelliJ Setup

1. Create Run Configuration:
   - Go to Run → Edit Configurations
   - Add new Go Build configuration
   - Set environment variables: `ENV=development;TEST_COUNTRY=US`

## Project Structure

### Recommended Directory Structure

```
my-geo-app/
├── main.go                 # Main application entry point
├── go.mod                  # Go module file
├── go.sum                  # Go dependencies checksum
├── .env                    # Environment variables (optional)
├── handlers/               # HTTP handlers
│   ├── geo.go             # Geolocation-specific handlers
│   └── middleware.go      # Custom middleware
├── config/                 # Configuration files
│   ├── config.go          # Configuration structures
│   └── geo.json           # Geolocation configuration
├── static/                 # Static files (CSS, JS, images)
│   └── js/
│       └── resolution.js  # Client-side resolution detection
├── templates/              # HTML templates
│   ├── base.html
│   └── index.html
└── tests/                  # Test files
    ├── geo_test.go
    └── integration_test.go
```

### Example Project Files

#### `handlers/geo.go`

```go
package handlers

import (
    "encoding/json"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

func GeoInfoHandler(w http.ResponseWriter, r *http.Request) {
    info := geolocation.GetGeoInfo(r)

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(info)
}

func CountryHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    response := map[string]string{
        "country": location.Country,
        "ip":      location.IP,
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}
```

#### `handlers/middleware.go`

```go
package handlers

import (
    "context"
    "net/http"
    "github.com/rumendamyanov/go-geolocation"
)

type contextKey string

const GeoDataKey contextKey = "geoData"

func GeoMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Extract geolocation data
        location := geolocation.FromRequest(r)
        clientInfo := geolocation.ParseClientInfo(r)
        languageInfo := geolocation.ParseLanguageInfo(r)

        // Create geo data struct
        geoData := map[string]interface{}{
            "location":  location,
            "client":    clientInfo,
            "language":  languageInfo,
        }

        // Add to context
        ctx := context.WithValue(r.Context(), GeoDataKey, geoData)

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func GetGeoDataFromContext(ctx context.Context) map[string]interface{} {
    if data, ok := ctx.Value(GeoDataKey).(map[string]interface{}); ok {
        return data
    }
    return make(map[string]interface{})
}
```

#### `config/config.go`

```go
package config

import (
    "os"
    "github.com/rumendamyanov/go-geolocation"
)

type AppConfig struct {
    Port        string
    Environment string
    GeoConfig   *geolocation.Config
}

func LoadConfig() *AppConfig {
    return &AppConfig{
        Port:        getEnv("PORT", "8080"),
        Environment: getEnv("ENV", "production"),
        GeoConfig: &geolocation.Config{
            DefaultLanguage: "en",
            CountryToLanguageMap: map[string][]string{
                "CA": {"en", "fr"},
                "CH": {"de", "fr", "it"},
                "BE": {"nl", "fr", "de"},
            },
        },
    }
}

func getEnv(key, defaultValue string) string {
    if value := os.Getenv(key); value != "" {
        return value
    }
    return defaultValue
}

func (c *AppConfig) IsDevelopment() bool {
    return c.Environment == "development" || c.Environment == "dev"
}
```

## Testing Setup

### Unit Test Setup

Create `tests/geo_test.go`:

```go
package tests

import (
    "net/http/httptest"
    "testing"
    "github.com/rumendamyanov/go-geolocation"
)

func TestGeolocationBasics(t *testing.T) {
    testCases := []struct {
        country  string
        expected bool
    }{
        {"US", true},
        {"DE", true},
        {"XX", false}, // Invalid country
    }

    for _, tc := range testCases {
        t.Run(tc.country, func(t *testing.T) {
            req := geolocation.Simulate(tc.country, nil)
            location := geolocation.FromRequest(req)

            isValid := location.Country != ""
            if isValid != tc.expected {
                t.Errorf("Expected %v for country %s, got %v",
                    tc.expected, tc.country, isValid)
            }
        })
    }
}

func TestClientInfoParsing(t *testing.T) {
    req := httptest.NewRequest("GET", "/", nil)
    req.Header.Set("User-Agent", "Mozilla/5.0 (iPhone; CPU iPhone OS 15_0 like Mac OS X)")

    clientInfo := geolocation.ParseClientInfo(req)

    if clientInfo.Device != "Mobile" {
        t.Errorf("Expected Mobile device, got %s", clientInfo.Device)
    }
}
```

### Integration Test Setup

Create `tests/integration_test.go`:

```go
package tests

import (
    "net/http"
    "net/http/httptest"
    "testing"
    "my-geo-app/handlers"
)

func TestGeoHandler(t *testing.T) {
    // Create test server
    handler := http.HandlerFunc(handlers.GeoInfoHandler)
    server := httptest.NewServer(handler)
    defer server.Close()

    // Test request
    resp, err := http.Get(server.URL)
    if err != nil {
        t.Fatalf("Failed to make request: %v", err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        t.Errorf("Expected status 200, got %d", resp.StatusCode)
    }
}
```

### Run Tests

```sh
# Run all tests
go test ./...

# Run with coverage
go test -cover ./...

# Run specific test
go test ./tests -run TestGeolocationBasics

# Verbose output
go test -v ./...
```

## Build and Deployment

### Build Configuration

Create `Makefile`:

```makefile
.PHONY: build test clean run dev

# Variables
BINARY_NAME=my-geo-app
VERSION=$(shell git describe --tags --always --dirty)
LDFLAGS=-ldflags "-X main.Version=$(VERSION)"

# Build for current platform
build:
	go build $(LDFLAGS) -o bin/$(BINARY_NAME) .

# Build for multiple platforms
build-all:
	GOOS=linux GOARCH=amd64 go build $(LDFLAGS) -o bin/$(BINARY_NAME)-linux-amd64 .
	GOOS=darwin GOARCH=amd64 go build $(LDFLAGS) -o bin/$(BINARY_NAME)-darwin-amd64 .
	GOOS=windows GOARCH=amd64 go build $(LDFLAGS) -o bin/$(BINARY_NAME)-windows-amd64.exe .

# Run tests
test:
	go test -v ./...

# Run with coverage
test-coverage:
	go test -cover ./...

# Clean build artifacts
clean:
	rm -rf bin/

# Run development server
dev:
	ENV=development go run main.go

# Run production build
run: build
	./bin/$(BINARY_NAME)
```

### Docker Setup (Optional)

Create `Dockerfile`:

```dockerfile
# Build stage
FROM golang:1.19-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN go build -o main .

# Runtime stage
FROM alpine:latest

RUN apk --no-cache add ca-certificates
WORKDIR /root/

COPY --from=builder /app/main .

EXPOSE 8080

CMD ["./main"]
```

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - ENV=production
    restart: unless-stopped
```

## Environment Variables

### Supported Environment Variables

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `ENV` | Environment mode | `production` | `development` |
| `PORT` | Server port | `8080` | `3000` |
| `TEST_COUNTRY` | Default test country for simulation | `US` | `DE` |
| `DEBUG_GEO` | Enable geo debugging | `false` | `true` |

### Environment File Example

Create `.env.example`:

```sh
# Environment Configuration
ENV=development
PORT=8080

# Geolocation Testing
TEST_COUNTRY=US
DEBUG_GEO=true

# Application Settings
DEFAULT_LANGUAGE=en
```

## Troubleshooting Installation

### Common Issues

#### Module Not Found

```sh
# Error: module not found
go: github.com/rumendamyanov/go-geolocation@latest: module github.com/rumendamyanov/go-geolocation: not found
```

**Solution:**
```sh
# Clear module cache and retry
go clean -modcache
go get github.com/rumendamyanov/go-geolocation
```

#### Import Path Issues

```go
// Wrong
import "go-geolocation"

// Correct
import "github.com/rumendamyanov/go-geolocation"
```

#### Version Conflicts

```sh
# Check current version
go list -m github.com/rumendamyanov/go-geolocation

# Update to latest
go get -u github.com/rumendamyanov/go-geolocation

# Use specific version
go get github.com/rumendamyanov/go-geolocation@v1.0.0
```

### Verification Script

Create `verify.go` to check your setup:

```go
package main

import (
    "fmt"
    "net/http/httptest"
    "runtime"
    "github.com/rumendamyanov/go-geolocation"
)

func main() {
    fmt.Println("=== go-geolocation Setup Verification ===")
    fmt.Printf("Go version: %s\n", runtime.Version())
    fmt.Printf("GOOS: %s\n", runtime.GOOS)
    fmt.Printf("GOARCH: %s\n", runtime.GOARCH)

    // Test basic functionality
    countries := geolocation.GetAvailableCountries()
    fmt.Printf("Available countries: %v\n", countries)

    // Test simulation
    req := geolocation.Simulate("US", nil)
    location := geolocation.FromRequest(req)
    fmt.Printf("Simulation test - Country: %s, IP: %s\n", location.Country, location.IP)

    // Test client info parsing
    testReq := httptest.NewRequest("GET", "/", nil)
    testReq.Header.Set("User-Agent", "Mozilla/5.0 (test)")
    clientInfo := geolocation.ParseClientInfo(testReq)
    fmt.Printf("Client info test - Browser: %s, Device: %s\n", clientInfo.BrowserName, clientInfo.Device)

    fmt.Println("✅ Setup verification complete!")
}
```

Run verification:

```sh
go run verify.go
```

## Next Steps

After successful installation:

1. **[Quick Start Guide](quick-start)** - Build your first geolocation-aware application
2. **[Basic Usage Examples](basic-usage)** - Learn the core functionality
3. **[Local Development Simulation](simulation)** - Set up testing environment
4. **[Framework Integration](nethttp-integration)** - Integrate with your web framework

## Getting Help

- **Documentation**: [Complete API reference](api-reference)
- **Issues**: [GitHub Issues](https://github.com/RumenDamyanov/go-geolocation/issues)
- **Examples**: [Example projects](../blob/master/examples/)
- **Security**: [Security policy](../blob/master/SECURITY.md)
