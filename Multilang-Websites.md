# Multi-language Websites

Comprehensive guide for building international applications with automatic language detection and content localization using go-geolocation.

## Table of Contents

- [Overview](#overview)
- [Language Detection Strategies](#language-detection-strategies)
- [Content Localization](#content-localization)
- [Framework Integration](#framework-integration)
- [Advanced Patterns](#advanced-patterns)
- [SEO Considerations](#seo-considerations)
- [Performance Optimization](#performance-optimization)
- [Testing Strategies](#testing-strategies)

## Overview

Building multi-language websites requires careful consideration of language detection, content serving, and user experience. The go-geolocation module provides several mechanisms to detect user preferences and serve appropriate content.

### Language Detection Priority

1. **User Preference** (stored in cookies/session)
2. **URL Parameters** (`?lang=en`)
3. **Accept-Language Header** (browser preference)
4. **Geographic Location** (country-based fallback)
5. **Default Language** (application fallback)

## Language Detection Strategies

### Basic Language Detection

```go
package multilang

import (
    "net/http"
    "strings"

    "github.com/rumendamyanov/go-geolocation"
)

type LanguageDetector struct {
    DefaultLanguage string
    SupportedLangs  map[string]bool
    CountryLangMap  map[string]string
}

func NewLanguageDetector() *LanguageDetector {
    return &LanguageDetector{
        DefaultLanguage: "en",
        SupportedLangs: map[string]bool{
            "en": true, "es": true, "fr": true, "de": true,
            "it": true, "pt": true, "ru": true, "zh": true,
            "ja": true, "ko": true, "ar": true, "hi": true,
        },
        CountryLangMap: map[string]string{
            "US": "en", "GB": "en", "CA": "en", "AU": "en",
            "ES": "es", "MX": "es", "AR": "es", "CO": "es",
            "FR": "fr", "BE": "fr", "CH": "fr", "CA": "fr",
            "DE": "de", "AT": "de", "CH": "de",
            "IT": "it", "CH": "it",
            "PT": "pt", "BR": "pt",
            "RU": "ru", "BY": "ru", "KZ": "ru",
            "CN": "zh", "TW": "zh", "HK": "zh",
            "JP": "ja",
            "KR": "ko",
            "SA": "ar", "AE": "ar", "EG": "ar",
            "IN": "hi",
        },
    }
}

func (ld *LanguageDetector) DetectLanguage(r *http.Request) string {
    // 1. Check URL parameter
    if lang := r.URL.Query().Get("lang"); lang != "" {
        if ld.SupportedLangs[lang] {
            return lang
        }
    }

    // 2. Check cookie
    if cookie, err := r.Cookie("preferred_language"); err == nil {
        if ld.SupportedLangs[cookie.Value] {
            return cookie.Value
        }
    }

    // 3. Check Accept-Language header
    if lang := ld.parseAcceptLanguage(r.Header.Get("Accept-Language")); lang != "" {
        return lang
    }

    // 4. Check geographic location
    if location := geolocation.FromRequest(r); location != nil {
        if lang, exists := ld.CountryLangMap[location.Country]; exists {
            if ld.SupportedLangs[lang] {
                return lang
            }
        }
    }

    // 5. Return default
    return ld.DefaultLanguage
}

func (ld *LanguageDetector) parseAcceptLanguage(acceptLang string) string {
    if acceptLang == "" {
        return ""
    }

    // Parse Accept-Language header
    // Format: "en-US,en;q=0.9,es;q=0.8"
    languages := strings.Split(acceptLang, ",")

    for _, lang := range languages {
        // Remove quality factor and trim
        lang = strings.TrimSpace(strings.Split(lang, ";")[0])

        // Extract primary language code
        if idx := strings.Index(lang, "-"); idx > 0 {
            lang = lang[:idx]
        }

        lang = strings.ToLower(lang)
        if ld.SupportedLangs[lang] {
            return lang
        }
    }

    return ""
}

func (ld *LanguageDetector) SetLanguagePreference(w http.ResponseWriter, lang string) {
    if ld.SupportedLangs[lang] {
        cookie := &http.Cookie{
            Name:     "preferred_language",
            Value:    lang,
            Path:     "/",
            MaxAge:   86400 * 365, // 1 year
            HttpOnly: true,
            Secure:   true,
            SameSite: http.SameSiteLaxMode,
        }
        http.SetCookie(w, cookie)
    }
}
```

### Advanced Language Detection with Weights

```go
package multilang

import (
    "fmt"
    "sort"
    "strconv"
    "strings"
)

type LanguageWeight struct {
    Language string
    Weight   float64
    Source   string
}

type WeightedLanguageDetector struct {
    *LanguageDetector
    Weights map[string]float64
}

func NewWeightedLanguageDetector() *WeightedLanguageDetector {
    return &WeightedLanguageDetector{
        LanguageDetector: NewLanguageDetector(),
        Weights: map[string]float64{
            "cookie":      1.0,  // Highest priority
            "url":         0.9,
            "accept":      0.7,
            "geographic":  0.5,
            "default":     0.1,  // Lowest priority
        },
    }
}

func (wld *WeightedLanguageDetector) DetectLanguageWithWeights(r *http.Request) string {
    var candidates []LanguageWeight

    // URL parameter
    if lang := r.URL.Query().Get("lang"); lang != "" && wld.SupportedLangs[lang] {
        candidates = append(candidates, LanguageWeight{
            Language: lang,
            Weight:   wld.Weights["url"],
            Source:   "url",
        })
    }

    // Cookie preference
    if cookie, err := r.Cookie("preferred_language"); err == nil {
        if wld.SupportedLangs[cookie.Value] {
            candidates = append(candidates, LanguageWeight{
                Language: cookie.Value,
                Weight:   wld.Weights["cookie"],
                Source:   "cookie",
            })
        }
    }

    // Accept-Language header with quality factors
    acceptLangs := wld.parseAcceptLanguageWithWeights(r.Header.Get("Accept-Language"))
    for _, lang := range acceptLangs {
        candidates = append(candidates, LanguageWeight{
            Language: lang.Language,
            Weight:   lang.Weight * wld.Weights["accept"],
            Source:   "accept",
        })
    }

    // Geographic location
    if location := geolocation.FromRequest(r); location != nil {
        if lang, exists := wld.CountryLangMap[location.Country]; exists {
            if wld.SupportedLangs[lang] {
                candidates = append(candidates, LanguageWeight{
                    Language: lang,
                    Weight:   wld.Weights["geographic"],
                    Source:   "geographic",
                })
            }
        }
    }

    // Default language
    candidates = append(candidates, LanguageWeight{
        Language: wld.DefaultLanguage,
        Weight:   wld.Weights["default"],
        Source:   "default",
    })

    // Sort by weight (highest first)
    sort.Slice(candidates, func(i, j int) bool {
        return candidates[i].Weight > candidates[j].Weight
    })

    return candidates[0].Language
}

func (wld *WeightedLanguageDetector) parseAcceptLanguageWithWeights(acceptLang string) []LanguageWeight {
    var results []LanguageWeight

    if acceptLang == "" {
        return results
    }

    languages := strings.Split(acceptLang, ",")

    for _, lang := range languages {
        parts := strings.Split(strings.TrimSpace(lang), ";")
        langCode := strings.TrimSpace(parts[0])

        // Extract primary language code
        if idx := strings.Index(langCode, "-"); idx > 0 {
            langCode = langCode[:idx]
        }
        langCode = strings.ToLower(langCode)

        if !wld.SupportedLangs[langCode] {
            continue
        }

        // Parse quality factor
        quality := 1.0
        if len(parts) > 1 {
            for _, part := range parts[1:] {
                part = strings.TrimSpace(part)
                if strings.HasPrefix(part, "q=") {
                    if q, err := strconv.ParseFloat(part[2:], 64); err == nil {
                        quality = q
                    }
                }
            }
        }

        results = append(results, LanguageWeight{
            Language: langCode,
            Weight:   quality,
            Source:   "accept",
        })
    }

    return results
}
```

## Content Localization

### Content Management System

```go
package content

import (
    "encoding/json"
    "fmt"
    "io/ioutil"
    "path/filepath"
    "sync"
)

type ContentManager struct {
    mu       sync.RWMutex
    content  map[string]map[string]interface{}
    basePath string
}

func NewContentManager(basePath string) *ContentManager {
    cm := &ContentManager{
        content:  make(map[string]map[string]interface{}),
        basePath: basePath,
    }
    cm.LoadContent()
    return cm
}

func (cm *ContentManager) LoadContent() error {
    cm.mu.Lock()
    defer cm.mu.Unlock()

    languages := []string{"en", "es", "fr", "de", "it", "pt", "ru", "zh", "ja", "ko", "ar", "hi"}

    for _, lang := range languages {
        filePath := filepath.Join(cm.basePath, fmt.Sprintf("content_%s.json", lang))

        data, err := ioutil.ReadFile(filePath)
        if err != nil {
            continue // Skip missing language files
        }

        var langContent map[string]interface{}
        if err := json.Unmarshal(data, &langContent); err != nil {
            continue
        }

        cm.content[lang] = langContent
    }

    return nil
}

func (cm *ContentManager) Get(lang, key string) (interface{}, bool) {
    cm.mu.RLock()
    defer cm.mu.RUnlock()

    // Try requested language
    if langContent, exists := cm.content[lang]; exists {
        if value, found := langContent[key]; found {
            return value, true
        }
    }

    // Fallback to English
    if lang != "en" {
        if langContent, exists := cm.content["en"]; exists {
            if value, found := langContent[key]; found {
                return value, true
            }
        }
    }

    return nil, false
}

func (cm *ContentManager) GetString(lang, key string) string {
    if value, exists := cm.Get(lang, key); exists {
        if str, ok := value.(string); ok {
            return str
        }
    }
    return key // Return key as fallback
}

func (cm *ContentManager) GetWithFallbacks(lang, key string, fallbacks ...string) string {
    // Try primary key
    if value := cm.GetString(lang, key); value != key {
        return value
    }

    // Try fallback keys
    for _, fallback := range fallbacks {
        if value := cm.GetString(lang, fallback); value != fallback {
            return value
        }
    }

    return key
}

func (cm *ContentManager) GetAvailableLanguages() []string {
    cm.mu.RLock()
    defer cm.mu.RUnlock()

    var languages []string
    for lang := range cm.content {
        languages = append(languages, lang)
    }
    return languages
}
```

### Template Localization

```go
package templates

import (
    "html/template"
    "net/http"
    "path/filepath"
    "sync"

    "your-app/content"
)

type LocalizedTemplates struct {
    mu        sync.RWMutex
    templates map[string]*template.Template
    content   *content.ContentManager
    basePath  string
}

func NewLocalizedTemplates(basePath string, contentManager *content.ContentManager) *LocalizedTemplates {
    lt := &LocalizedTemplates{
        templates: make(map[string]*template.Template),
        content:   contentManager,
        basePath:  basePath,
    }
    lt.LoadTemplates()
    return lt
}

func (lt *LocalizedTemplates) LoadTemplates() error {
    lt.mu.Lock()
    defer lt.mu.Unlock()

    languages := lt.content.GetAvailableLanguages()

    for _, lang := range languages {
        templatePath := filepath.Join(lt.basePath, lang, "*.html")

        tmpl := template.New("").Funcs(template.FuncMap{
            "t": func(key string) string {
                return lt.content.GetString(lang, key)
            },
            "tf": func(key string, fallbacks ...string) string {
                return lt.content.GetWithFallbacks(lang, key, fallbacks...)
            },
        })

        parsedTemplate, err := tmpl.ParseGlob(templatePath)
        if err != nil {
            continue // Skip if templates don't exist for this language
        }

        lt.templates[lang] = parsedTemplate
    }

    return nil
}

func (lt *LocalizedTemplates) Execute(w http.ResponseWriter, lang, templateName string, data interface{}) error {
    lt.mu.RLock()
    defer lt.mu.RUnlock()

    tmpl, exists := lt.templates[lang]
    if !exists {
        // Fallback to English
        tmpl, exists = lt.templates["en"]
        if !exists {
            return fmt.Errorf("template not found for language: %s", lang)
        }
    }

    return tmpl.ExecuteTemplate(w, templateName, data)
}

type TemplateData struct {
    Language    string
    Country     string
    Title       string
    Content     map[string]interface{}
    User        interface{}
    RequestPath string
}

func (lt *LocalizedTemplates) RenderPage(w http.ResponseWriter, r *http.Request, lang, templateName string, customData map[string]interface{}) error {
    location := geolocation.FromRequest(r)

    data := TemplateData{
        Language:    lang,
        Country:     "",
        RequestPath: r.URL.Path,
        Content:     customData,
    }

    if location != nil {
        data.Country = location.Country
    }

    // Get localized content
    if title, exists := lt.content.Get(lang, "page."+templateName+".title"); exists {
        data.Title = title.(string)
    }

    return lt.Execute(w, lang, templateName, data)
}
```

## Framework Integration

### Gin Integration

```go
package gin_multilang

import (
    "net/http"

    "github.com/gin-gonic/gin"
    "your-app/multilang"
    "your-app/content"
    "your-app/templates"
)

type MultiLangMiddleware struct {
    detector  *multilang.WeightedLanguageDetector
    content   *content.ContentManager
    templates *templates.LocalizedTemplates
}

func NewMultiLangMiddleware(contentPath, templatePath string) *MultiLangMiddleware {
    return &MultiLangMiddleware{
        detector:  multilang.NewWeightedLanguageDetector(),
        content:   content.NewContentManager(contentPath),
        templates: templates.NewLocalizedTemplates(templatePath, content.NewContentManager(contentPath)),
    }
}

func (m *MultiLangMiddleware) LanguageMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        lang := m.detector.DetectLanguageWithWeights(c.Request)

        // Store language in context
        c.Set("language", lang)
        c.Set("content", m.content)
        c.Set("templates", m.templates)

        // Add language to response headers
        c.Header("Content-Language", lang)

        c.Next()
    }
}

func (m *MultiLangMiddleware) SetLanguageHandler() gin.HandlerFunc {
    return func(c *gin.Context) {
        lang := c.Param("language")

        if lang == "" {
            c.JSON(http.StatusBadRequest, gin.H{"error": "Language parameter required"})
            return
        }

        // Set language preference
        m.detector.SetLanguagePreference(c.Writer, lang)

        // Redirect to referer or home
        referer := c.GetHeader("Referer")
        if referer == "" {
            referer = "/"
        }

        c.Redirect(http.StatusFound, referer)
    }
}

// Helper functions for Gin context
func GetLanguage(c *gin.Context) string {
    if lang, exists := c.Get("language"); exists {
        return lang.(string)
    }
    return "en"
}

func GetContent(c *gin.Context, key string) string {
    lang := GetLanguage(c)
    if content, exists := c.Get("content"); exists {
        if cm, ok := content.(*content.ContentManager); ok {
            return cm.GetString(lang, key)
        }
    }
    return key
}

func RenderTemplate(c *gin.Context, templateName string, data map[string]interface{}) {
    lang := GetLanguage(c)
    if templates, exists := c.Get("templates"); exists {
        if tm, ok := templates.(*templates.LocalizedTemplates); ok {
            tm.RenderPage(c.Writer, c.Request, lang, templateName, data)
            return
        }
    }
    c.JSON(http.StatusInternalServerError, gin.H{"error": "Template system not available"})
}

// Example usage
func SetupRoutes(router *gin.Engine, middleware *MultiLangMiddleware) {
    // Apply middleware globally
    router.Use(middleware.LanguageMiddleware())

    // Language switching endpoint
    router.POST("/set-language/:language", middleware.SetLanguageHandler())

    // Localized routes
    router.GET("/", func(c *gin.Context) {
        RenderTemplate(c, "home", map[string]interface{}{
            "featured_products": getProducts(GetLanguage(c)),
            "announcements":     getAnnouncements(GetLanguage(c)),
        })
    })

    router.GET("/about", func(c *gin.Context) {
        RenderTemplate(c, "about", map[string]interface{}{
            "team_members": getTeamMembers(GetLanguage(c)),
            "company_history": getCompanyHistory(GetLanguage(c)),
        })
    })

    // API endpoints with localized responses
    api := router.Group("/api/v1")
    {
        api.GET("/products", func(c *gin.Context) {
            lang := GetLanguage(c)
            products := getLocalizedProducts(lang)

            c.JSON(http.StatusOK, gin.H{
                "products": products,
                "language": lang,
                "total":    len(products),
            })
        })
    }
}
```

### Echo Integration

```go
package echo_multilang

import (
    "net/http"

    "github.com/labstack/echo/v4"
    "your-app/multilang"
    "your-app/content"
    "your-app/templates"
)

type EchoMultiLang struct {
    detector  *multilang.WeightedLanguageDetector
    content   *content.ContentManager
    templates *templates.LocalizedTemplates
}

func NewEchoMultiLang(contentPath, templatePath string) *EchoMultiLang {
    return &EchoMultiLang{
        detector:  multilang.NewWeightedLanguageDetector(),
        content:   content.NewContentManager(contentPath),
        templates: templates.NewLocalizedTemplates(templatePath, content.NewContentManager(contentPath)),
    }
}

func (m *EchoMultiLang) LanguageMiddleware() echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            lang := m.detector.DetectLanguageWithWeights(c.Request())

            // Store in context
            c.Set("language", lang)
            c.Set("content_manager", m.content)
            c.Set("template_manager", m.templates)

            // Set response header
            c.Response().Header().Set("Content-Language", lang)

            return next(c)
        }
    }
}

func (m *EchoMultiLang) SetLanguageHandler(c echo.Context) error {
    lang := c.Param("language")

    if lang == "" {
        return c.JSON(http.StatusBadRequest, map[string]string{
            "error": "Language parameter required",
        })
    }

    m.detector.SetLanguagePreference(c.Response(), lang)

    referer := c.Request().Header.Get("Referer")
    if referer == "" {
        referer = "/"
    }

    return c.Redirect(http.StatusFound, referer)
}

// Echo context helpers
func GetLanguageFromContext(c echo.Context) string {
    if lang := c.Get("language"); lang != nil {
        return lang.(string)
    }
    return "en"
}

func GetContentFromContext(c echo.Context, key string) string {
    lang := GetLanguageFromContext(c)
    if cm := c.Get("content_manager"); cm != nil {
        if contentManager, ok := cm.(*content.ContentManager); ok {
            return contentManager.GetString(lang, key)
        }
    }
    return key
}

func RenderLocalizedTemplate(c echo.Context, templateName string, data map[string]interface{}) error {
    lang := GetLanguageFromContext(c)
    if tm := c.Get("template_manager"); tm != nil {
        if templateManager, ok := tm.(*templates.LocalizedTemplates); ok {
            return templateManager.RenderPage(c.Response(), c.Request(), lang, templateName, data)
        }
    }
    return c.JSON(http.StatusInternalServerError, map[string]string{
        "error": "Template system not available",
    })
}

// Example routes setup
func SetupEchoRoutes(e *echo.Echo, ml *EchoMultiLang) {
    // Apply middleware
    e.Use(ml.LanguageMiddleware())

    // Language switching
    e.POST("/set-language/:language", ml.SetLanguageHandler)

    // Localized pages
    e.GET("/", func(c echo.Context) error {
        return RenderLocalizedTemplate(c, "home", map[string]interface{}{
            "welcome_message": GetContentFromContext(c, "home.welcome"),
            "current_time":    time.Now(),
        })
    })

    // API with localized content
    api := e.Group("/api/v1")
    api.GET("/messages", func(c echo.Context) error {
        lang := GetLanguageFromContext(c)

        return c.JSON(http.StatusOK, map[string]interface{}{
            "language": lang,
            "messages": map[string]string{
                "welcome":     GetContentFromContext(c, "api.welcome"),
                "goodbye":     GetContentFromContext(c, "api.goodbye"),
                "thank_you":   GetContentFromContext(c, "api.thank_you"),
            },
        })
    })
}
```

## Advanced Patterns

### Automatic URL Localization

```go
package urllocalization

import (
    "net/http"
    "strings"
    "net/url"

    "github.com/gorilla/mux"
)

type URLLocalizer struct {
    SupportedLanguages map[string]bool
    DefaultLanguage    string
    URLPatterns        map[string]map[string]string // lang -> original -> localized
}

func NewURLLocalizer() *URLLocalizer {
    return &URLLocalizer{
        SupportedLanguages: map[string]bool{
            "en": true, "es": true, "fr": true, "de": true,
        },
        DefaultLanguage: "en",
        URLPatterns: map[string]map[string]string{
            "es": {
                "/about":    "/acerca-de",
                "/contact":  "/contacto",
                "/products": "/productos",
                "/services": "/servicios",
            },
            "fr": {
                "/about":    "/a-propos",
                "/contact":  "/contact",
                "/products": "/produits",
                "/services": "/services",
            },
            "de": {
                "/about":    "/uber-uns",
                "/contact":  "/kontakt",
                "/products": "/produkte",
                "/services": "/dienstleistungen",
            },
        },
    }
}

func (ul *URLLocalizer) LocalizeURL(originalURL, targetLang string) string {
    if targetLang == ul.DefaultLanguage {
        return originalURL
    }

    if patterns, exists := ul.URLPatterns[targetLang]; exists {
        if localized, found := patterns[originalURL]; found {
            return "/" + targetLang + localized
        }
    }

    // Default: prepend language code
    return "/" + targetLang + originalURL
}

func (ul *URLLocalizer) ParseLocalizedURL(localizedURL string) (string, string) {
    parts := strings.Split(strings.TrimPrefix(localizedURL, "/"), "/")

    if len(parts) == 0 {
        return "/", ul.DefaultLanguage
    }

    // Check if first part is a language code
    if ul.SupportedLanguages[parts[0]] {
        lang := parts[0]
        remainingPath := "/" + strings.Join(parts[1:], "/")

        // Reverse lookup for original URL
        if patterns, exists := ul.URLPatterns[lang]; exists {
            for original, localized := range patterns {
                if localized == remainingPath {
                    return original, lang
                }
            }
        }

        return remainingPath, lang
    }

    return localizedURL, ul.DefaultLanguage
}

func (ul *URLLocalizer) Middleware() mux.MiddlewareFunc {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            originalPath, detectedLang := ul.ParseLocalizedURL(r.URL.Path)

            // Update request URL to use original path
            r.URL.Path = originalPath

            // Store detected language in context
            ctx := context.WithValue(r.Context(), "detected_language", detectedLang)
            r = r.WithContext(ctx)

            next.ServeHTTP(w, r)
        })
    }
}

// Language switcher component
func (ul *URLLocalizer) GenerateLanguageSwitcher(currentURL, currentLang string) map[string]string {
    switcher := make(map[string]string)

    for lang := range ul.SupportedLanguages {
        if lang == currentLang {
            switcher[lang] = currentURL // Current page
        } else {
            switcher[lang] = ul.LocalizeURL(currentURL, lang)
        }
    }

    return switcher
}
```

### Content Caching Strategy

```go
package contentcache

import (
    "crypto/md5"
    "encoding/hex"
    "encoding/json"
    "time"

    "github.com/go-redis/redis/v8"
    "your-app/content"
)

type CachedContentManager struct {
    *content.ContentManager
    redis  *redis.Client
    ttl    time.Duration
}

func NewCachedContentManager(basePath string, redisClient *redis.Client) *CachedContentManager {
    return &CachedContentManager{
        ContentManager: content.NewContentManager(basePath),
        redis:         redisClient,
        ttl:           time.Hour * 24, // 24 hours
    }
}

func (ccm *CachedContentManager) Get(lang, key string) (interface{}, bool) {
    cacheKey := ccm.generateCacheKey(lang, key)

    // Try cache first
    cached, err := ccm.redis.Get(context.Background(), cacheKey).Result()
    if err == nil {
        var value interface{}
        if json.Unmarshal([]byte(cached), &value) == nil {
            return value, true
        }
    }

    // Fallback to original implementation
    value, exists := ccm.ContentManager.Get(lang, key)
    if exists {
        // Cache the result
        if data, err := json.Marshal(value); err == nil {
            ccm.redis.Set(context.Background(), cacheKey, data, ccm.ttl)
        }
    }

    return value, exists
}

func (ccm *CachedContentManager) generateCacheKey(lang, key string) string {
    hasher := md5.New()
    hasher.Write([]byte(lang + ":" + key))
    return "content:" + hex.EncodeToString(hasher.Sum(nil))
}

func (ccm *CachedContentManager) InvalidateCache(lang string) error {
    pattern := "content:*"
    if lang != "" {
        // More specific invalidation could be implemented
        pattern = "content:" + lang + ":*"
    }

    keys, err := ccm.redis.Keys(context.Background(), pattern).Result()
    if err != nil {
        return err
    }

    if len(keys) > 0 {
        return ccm.redis.Del(context.Background(), keys...).Err()
    }

    return nil
}
```

## SEO Considerations

### Hreflang Implementation

```go
package seo

import (
    "fmt"
    "html/template"
    "net/http"
    "net/url"
)

type HreflangGenerator struct {
    SupportedLanguages []string
    DefaultLanguage    string
    BaseURL           string
    URLLocalizer      *urllocalization.URLLocalizer
}

func NewHreflangGenerator(baseURL string, localizer *urllocalization.URLLocalizer) *HreflangGenerator {
    return &HreflangGenerator{
        SupportedLanguages: []string{"en", "es", "fr", "de", "it", "pt"},
        DefaultLanguage:    "en",
        BaseURL:           baseURL,
        URLLocalizer:      localizer,
    }
}

func (hg *HreflangGenerator) GenerateHreflangTags(r *http.Request, currentLang string) template.HTML {
    currentPath := r.URL.Path
    var tags []string

    for _, lang := range hg.SupportedLanguages {
        localizedPath := hg.URLLocalizer.LocalizeURL(currentPath, lang)
        fullURL := hg.BaseURL + localizedPath

        tags = append(tags, fmt.Sprintf(
            `<link rel="alternate" hreflang="%s" href="%s">`,
            lang, fullURL,
        ))
    }

    // Add x-default for default language
    defaultPath := hg.URLLocalizer.LocalizeURL(currentPath, hg.DefaultLanguage)
    defaultURL := hg.BaseURL + defaultPath
    tags = append(tags, fmt.Sprintf(
        `<link rel="alternate" hreflang="x-default" href="%s">`,
        defaultURL,
    ))

    return template.HTML(strings.Join(tags, "\n"))
}

func (hg *HreflangGenerator) GenerateCanonicalURL(r *http.Request, currentLang string) string {
    currentPath := r.URL.Path
    localizedPath := hg.URLLocalizer.LocalizeURL(currentPath, currentLang)
    return hg.BaseURL + localizedPath
}

// Middleware to add SEO headers
func (hg *HreflangGenerator) SEOMiddleware() func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Add canonical URL header
            currentLang := GetLanguageFromRequest(r)
            canonical := hg.GenerateCanonicalURL(r, currentLang)
            w.Header().Set("Link", fmt.Sprintf(`<%s>; rel="canonical"`, canonical))

            next.ServeHTTP(w, r)
        })
    }
}
```

### Sitemap Generation

```go
package sitemap

import (
    "encoding/xml"
    "net/http"
    "time"
)

type URLSet struct {
    XMLName xml.Name `xml:"urlset"`
    Xmlns   string   `xml:"xmlns,attr"`
    URLs    []URL    `xml:"url"`
}

type URL struct {
    Loc        string     `xml:"loc"`
    LastMod    string     `xml:"lastmod,omitempty"`
    ChangeFreq string     `xml:"changefreq,omitempty"`
    Priority   string     `xml:"priority,omitempty"`
    Alternates []Alternate `xml:"xhtml:link"`
}

type Alternate struct {
    XMLName  xml.Name `xml:"xhtml:link"`
    Rel      string   `xml:"rel,attr"`
    Hreflang string   `xml:"hreflang,attr"`
    Href     string   `xml:"href,attr"`
}

type SitemapGenerator struct {
    BaseURL            string
    SupportedLanguages []string
    DefaultLanguage    string
    URLLocalizer       *urllocalization.URLLocalizer
    Pages              []PageInfo
}

type PageInfo struct {
    Path       string
    LastMod    time.Time
    ChangeFreq string
    Priority   string
}

func NewSitemapGenerator(baseURL string, localizer *urllocalization.URLLocalizer) *SitemapGenerator {
    return &SitemapGenerator{
        BaseURL:            baseURL,
        SupportedLanguages: []string{"en", "es", "fr", "de"},
        DefaultLanguage:    "en",
        URLLocalizer:       localizer,
        Pages: []PageInfo{
            {Path: "/", ChangeFreq: "daily", Priority: "1.0"},
            {Path: "/about", ChangeFreq: "monthly", Priority: "0.8"},
            {Path: "/contact", ChangeFreq: "monthly", Priority: "0.7"},
            {Path: "/products", ChangeFreq: "weekly", Priority: "0.9"},
            {Path: "/services", ChangeFreq: "weekly", Priority: "0.9"},
        },
    }
}

func (sg *SitemapGenerator) GenerateSitemap() *URLSet {
    urlset := &URLSet{
        Xmlns: "http://www.sitemaps.org/schemas/sitemap/0.9",
    }

    for _, page := range sg.Pages {
        for _, lang := range sg.SupportedLanguages {
            localizedPath := sg.URLLocalizer.LocalizeURL(page.Path, lang)
            fullURL := sg.BaseURL + localizedPath

            // Generate alternates for this URL
            var alternates []Alternate
            for _, altLang := range sg.SupportedLanguages {
                altPath := sg.URLLocalizer.LocalizeURL(page.Path, altLang)
                altURL := sg.BaseURL + altPath

                alternates = append(alternates, Alternate{
                    Rel:      "alternate",
                    Hreflang: altLang,
                    Href:     altURL,
                })
            }

            url := URL{
                Loc:        fullURL,
                LastMod:    page.LastMod.Format("2006-01-02"),
                ChangeFreq: page.ChangeFreq,
                Priority:   page.Priority,
                Alternates: alternates,
            }

            urlset.URLs = append(urlset.URLs, url)
        }
    }

    return urlset
}

func (sg *SitemapGenerator) SitemapHandler(w http.ResponseWriter, r *http.Request) {
    sitemap := sg.GenerateSitemap()

    w.Header().Set("Content-Type", "application/xml")
    w.WriteHeader(http.StatusOK)

    w.Write([]byte(xml.Header))
    encoder := xml.NewEncoder(w)
    encoder.Indent("", "  ")
    encoder.Encode(sitemap)
}
```

## Performance Optimization

### Lazy Loading of Content

```go
package performance

import (
    "sync"
    "time"

    "your-app/content"
)

type LazyContentLoader struct {
    mu         sync.RWMutex
    content    map[string]*content.ContentManager
    basePath   string
    loadTimes  map[string]time.Time
    maxAge     time.Duration
}

func NewLazyContentLoader(basePath string) *LazyContentLoader {
    return &LazyContentLoader{
        content:   make(map[string]*content.ContentManager),
        basePath:  basePath,
        loadTimes: make(map[string]time.Time),
        maxAge:    time.Hour * 6, // Reload content every 6 hours
    }
}

func (lcl *LazyContentLoader) GetContentManager(lang string) *content.ContentManager {
    lcl.mu.RLock()
    cm, exists := lcl.content[lang]
    loadTime, timeExists := lcl.loadTimes[lang]
    lcl.mu.RUnlock()

    // Check if content needs to be loaded or reloaded
    if !exists || !timeExists || time.Since(loadTime) > lcl.maxAge {
        lcl.loadContentForLanguage(lang)

        lcl.mu.RLock()
        cm = lcl.content[lang]
        lcl.mu.RUnlock()
    }

    return cm
}

func (lcl *LazyContentLoader) loadContentForLanguage(lang string) {
    lcl.mu.Lock()
    defer lcl.mu.Unlock()

    // Double-check pattern
    if cm, exists := lcl.content[lang]; exists {
        if loadTime, timeExists := lcl.loadTimes[lang]; timeExists {
            if time.Since(loadTime) <= lcl.maxAge {
                return // Another goroutine already loaded it
            }
        }
    }

    cm := content.NewContentManager(lcl.basePath)
    lcl.content[lang] = cm
    lcl.loadTimes[lang] = time.Now()
}

func (lcl *LazyContentLoader) PreloadLanguages(languages []string) {
    var wg sync.WaitGroup

    for _, lang := range languages {
        wg.Add(1)
        go func(l string) {
            defer wg.Done()
            lcl.GetContentManager(l)
        }(lang)
    }

    wg.Wait()
}
```

## Testing Strategies

### Multi-language Testing

```go
package multilang_test

import (
    "net/http"
    "net/http/httptest"
    "testing"

    "github.com/stretchr/testify/assert"
    "your-app/multilang"
)

func TestLanguageDetection(t *testing.T) {
    detector := multilang.NewWeightedLanguageDetector()

    tests := []struct {
        name           string
        headers        map[string]string
        cookies        map[string]string
        urlParams      map[string]string
        expectedLang   string
        expectedSource string
    }{
        {
            name: "URL parameter takes precedence",
            urlParams: map[string]string{"lang": "es"},
            headers: map[string]string{"Accept-Language": "fr,en;q=0.9"},
            expectedLang: "es",
        },
        {
            name: "Cookie preference over Accept-Language",
            cookies: map[string]string{"preferred_language": "fr"},
            headers: map[string]string{"Accept-Language": "es,en;q=0.9"},
            expectedLang: "fr",
        },
        {
            name: "Accept-Language parsing",
            headers: map[string]string{"Accept-Language": "es-ES,es;q=0.9,en;q=0.8"},
            expectedLang: "es",
        },
        {
            name: "Geographic fallback",
            headers: map[string]string{
                "CF-IPCountry": "DE",
            },
            expectedLang: "de",
        },
        {
            name: "Default fallback",
            expectedLang: "en",
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            req := httptest.NewRequest("GET", "/", nil)

            // Set headers
            for key, value := range tt.headers {
                req.Header.Set(key, value)
            }

            // Set cookies
            for key, value := range tt.cookies {
                req.AddCookie(&http.Cookie{Name: key, Value: value})
            }

            // Set URL parameters
            q := req.URL.Query()
            for key, value := range tt.urlParams {
                q.Set(key, value)
            }
            req.URL.RawQuery = q.Encode()

            lang := detector.DetectLanguageWithWeights(req)
            assert.Equal(t, tt.expectedLang, lang)
        })
    }
}

func TestContentLocalization(t *testing.T) {
    // Create temporary content files for testing
    contentManager := createTestContentManager(t)

    tests := []struct {
        lang     string
        key      string
        expected string
    }{
        {"en", "greeting", "Hello"},
        {"es", "greeting", "Hola"},
        {"fr", "greeting", "Bonjour"},
        {"de", "greeting", "Guten Tag"},
        {"xx", "greeting", "Hello"}, // Fallback to English
        {"en", "nonexistent", "nonexistent"}, // Key as fallback
    }

    for _, tt := range tests {
        t.Run(fmt.Sprintf("%s_%s", tt.lang, tt.key), func(t *testing.T) {
            result := contentManager.GetString(tt.lang, tt.key)
            assert.Equal(t, tt.expected, result)
        })
    }
}

func createTestContentManager(t *testing.T) *content.ContentManager {
    // Create temporary directory and content files for testing
    // Implementation would create test content files
    return content.NewContentManager("/tmp/test-content")
}

func TestURLLocalization(t *testing.T) {
    localizer := urllocalization.NewURLLocalizer()

    tests := []struct {
        originalURL  string
        targetLang   string
        expectedURL  string
    }{
        {"/about", "es", "/es/acerca-de"},
        {"/contact", "fr", "/fr/contact"},
        {"/products", "de", "/de/produkte"},
        {"/about", "en", "/about"}, // Default language
    }

    for _, tt := range tests {
        t.Run(fmt.Sprintf("%s_%s", tt.originalURL, tt.targetLang), func(t *testing.T) {
            result := localizer.LocalizeURL(tt.originalURL, tt.targetLang)
            assert.Equal(t, tt.expectedURL, result)
        })
    }
}
```

### Integration Testing

```go
package integration_test

import (
    "encoding/json"
    "net/http"
    "net/http/httptest"
    "testing"

    "github.com/gin-gonic/gin"
    "github.com/stretchr/testify/assert"
    "your-app/multilang"
)

func TestMultiLanguageAPI(t *testing.T) {
    // Setup Gin router with multilang middleware
    gin.SetMode(gin.TestMode)
    router := gin.New()

    middleware := multilang.NewMultiLangMiddleware("/test/content", "/test/templates")
    router.Use(middleware.LanguageMiddleware())

    router.GET("/api/messages", func(c *gin.Context) {
        lang := multilang.GetLanguage(c)

        messages := map[string]string{
            "welcome": multilang.GetContent(c, "api.welcome"),
            "goodbye": multilang.GetContent(c, "api.goodbye"),
        }

        c.JSON(http.StatusOK, gin.H{
            "language": lang,
            "messages": messages,
        })
    })

    tests := []struct {
        name            string
        headers         map[string]string
        expectedLang    string
        expectedWelcome string
    }{
        {
            name:            "English default",
            expectedLang:    "en",
            expectedWelcome: "Welcome",
        },
        {
            name: "Spanish via Accept-Language",
            headers: map[string]string{
                "Accept-Language": "es,en;q=0.9",
            },
            expectedLang:    "es",
            expectedWelcome: "Bienvenido",
        },
        {
            name: "French via geographic location",
            headers: map[string]string{
                "CF-IPCountry": "FR",
            },
            expectedLang:    "fr",
            expectedWelcome: "Bienvenue",
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            req := httptest.NewRequest("GET", "/api/messages", nil)

            for key, value := range tt.headers {
                req.Header.Set(key, value)
            }

            w := httptest.NewRecorder()
            router.ServeHTTP(w, req)

            assert.Equal(t, http.StatusOK, w.Code)

            var response map[string]interface{}
            err := json.Unmarshal(w.Body.Bytes(), &response)
            assert.NoError(t, err)

            assert.Equal(t, tt.expectedLang, response["language"])

            messages := response["messages"].(map[string]interface{})
            assert.Equal(t, tt.expectedWelcome, messages["welcome"])
        })
    }
}
```

## Next Steps

- **[Geographic Content Delivery](geo-content)** - Location-based content serving
- **[Analytics & Tracking](analytics)** - User analytics and geographic insights
- **[API Development Patterns](api-patterns)** - RESTful APIs with geolocation
- **[Configuration Reference](config-reference)** - Complete configuration options

## Additional Resources

- [MDN Web Docs - Internationalization](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl)
- [Unicode CLDR](http://cldr.unicode.org/) - Language and locale data
- [Google's SEO Guidelines for Multi-regional Sites](https://developers.google.com/search/docs/specialty/international)
- [Accept-Language Header Specification](https://tools.ietf.org/html/rfc7231#section-5.3.5)
