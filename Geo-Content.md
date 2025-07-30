# Geographic Content Delivery

Comprehensive guide for implementing location-based content serving, geo-targeting strategies, and regional customization using go-geolocation.

## Table of Contents

- [Overview](#overview)
- [Content Targeting Strategies](#content-targeting-strategies)
- [Regional Customization](#regional-customization)
- [Content Management](#content-management)
- [Performance Optimization](#performance-optimization)
- [CDN Integration](#cdn-integration)
- [Legal and Compliance](#legal-and-compliance)
- [Analytics and Monitoring](#analytics-and-monitoring)

## Overview

Geographic content delivery enables websites to serve location-specific content, improving user experience, compliance with local regulations, and marketing effectiveness. This guide covers strategies for implementing geo-targeted content using the go-geolocation module.

### Core Concepts

- **Geo-targeting**: Serving different content based on user location
- **Content Localization**: Adapting content for specific regions
- **Regulatory Compliance**: Meeting local legal requirements
- **Performance Optimization**: Reducing latency through geographic distribution

## Content Targeting Strategies

### Basic Geographic Routing

```go
package geocontent

import (
    "net/http"
    "encoding/json"

    "github.com/rumendamyanov/go-geolocation"
)

type ContentRouter struct {
    RegionMapping map[string]string
    DefaultRegion string
}

func NewContentRouter() *ContentRouter {
    return &ContentRouter{
        RegionMapping: map[string]string{
            // North America
            "US": "north_america",
            "CA": "north_america",
            "MX": "north_america",

            // Europe
            "GB": "europe",
            "DE": "europe",
            "FR": "europe",
            "ES": "europe",
            "IT": "europe",
            "NL": "europe",

            // Asia Pacific
            "JP": "asia_pacific",
            "KR": "asia_pacific",
            "CN": "asia_pacific",
            "AU": "asia_pacific",
            "IN": "asia_pacific",

            // Latin America
            "BR": "latin_america",
            "AR": "latin_america",
            "CL": "latin_america",
            "CO": "latin_america",
        },
        DefaultRegion: "global",
    }
}

func (cr *ContentRouter) GetRegion(r *http.Request) string {
    location := geolocation.FromRequest(r)
    if location == nil {
        return cr.DefaultRegion
    }

    if region, exists := cr.RegionMapping[location.Country]; exists {
        return region
    }

    return cr.DefaultRegion
}

func (cr *ContentRouter) RouteContent(w http.ResponseWriter, r *http.Request) {
    region := cr.GetRegion(r)
    location := geolocation.FromRequest(r)

    content := cr.getRegionalContent(region, location)

    w.Header().Set("Content-Type", "application/json")
    w.Header().Set("Cache-Control", "public, max-age=300") // 5 minutes

    json.NewEncoder(w).Encode(content)
}

type RegionalContent struct {
    Region      string                 `json:"region"`
    Country     string                 `json:"country"`
    Currency    string                 `json:"currency"`
    Language    string                 `json:"language"`
    Features    []string               `json:"features"`
    Promotions  []Promotion            `json:"promotions"`
    Content     map[string]interface{} `json:"content"`
    Compliance  ComplianceInfo         `json:"compliance"`
}

type Promotion struct {
    ID          string `json:"id"`
    Title       string `json:"title"`
    Description string `json:"description"`
    ValidUntil  string `json:"valid_until"`
    Countries   []string `json:"countries"`
}

type ComplianceInfo struct {
    GDPR        bool `json:"gdpr_required"`
    CCPA        bool `json:"ccpa_required"`
    CookieNotice bool `json:"cookie_notice_required"`
    AgeGate     bool `json:"age_gate_required"`
}

func (cr *ContentRouter) getRegionalContent(region string, location *geolocation.GeoInfo) *RegionalContent {
    content := &RegionalContent{
        Region:  region,
        Country: "unknown",
    }

    if location != nil {
        content.Country = location.Country
    }

    switch region {
    case "north_america":
        content.Currency = "USD"
        content.Language = "en"
        content.Features = []string{"fast_shipping", "24_7_support", "easy_returns"}
        content.Promotions = cr.getNorthAmericaPromotions()
        content.Compliance = ComplianceInfo{
            GDPR: false,
            CCPA: content.Country == "US",
            CookieNotice: true,
            AgeGate: false,
        }

    case "europe":
        content.Currency = cr.getEuropeanCurrency(content.Country)
        content.Language = cr.getEuropeanLanguage(content.Country)
        content.Features = []string{"eu_shipping", "multilingual_support", "local_payment"}
        content.Promotions = cr.getEuropePromotions()
        content.Compliance = ComplianceInfo{
            GDPR: true,
            CCPA: false,
            CookieNotice: true,
            AgeGate: false,
        }

    case "asia_pacific":
        content.Currency = cr.getAsiaPacificCurrency(content.Country)
        content.Language = cr.getAsiaPacificLanguage(content.Country)
        content.Features = []string{"regional_shipping", "local_payment", "mobile_optimized"}
        content.Promotions = cr.getAsiaPacificPromotions()
        content.Compliance = ComplianceInfo{
            GDPR: false,
            CCPA: false,
            CookieNotice: true,
            AgeGate: content.Country == "KR",
        }

    default:
        content.Currency = "USD"
        content.Language = "en"
        content.Features = []string{"global_shipping", "multi_currency"}
        content.Promotions = []Promotion{}
        content.Compliance = ComplianceInfo{
            CookieNotice: true,
        }
    }

    // Add region-specific content
    content.Content = cr.getContentByRegion(region, content.Country)

    return content
}
```

### Advanced Content Segmentation

```go
package geocontent

import (
    "context"
    "database/sql"
    "time"
)

type ContentSegmentation struct {
    db     *sql.DB
    cache  ContentCache
}

type ContentSegment struct {
    ID           string    `json:"id"`
    Name         string    `json:"name"`
    Countries    []string  `json:"countries"`
    Languages    []string  `json:"languages"`
    Demographics []string  `json:"demographics"`
    StartDate    time.Time `json:"start_date"`
    EndDate      time.Time `json:"end_date"`
    Active       bool      `json:"active"`
}

type ContentVariant struct {
    ID        string                 `json:"id"`
    SegmentID string                 `json:"segment_id"`
    Type      string                 `json:"type"` // "banner", "product", "promotion", "text"
    Content   map[string]interface{} `json:"content"`
    Weight    int                    `json:"weight"`
    Priority  int                    `json:"priority"`
}

func NewContentSegmentation(db *sql.DB, cache ContentCache) *ContentSegmentation {
    return &ContentSegmentation{
        db:    db,
        cache: cache,
    }
}

func (cs *ContentSegmentation) GetContentForUser(ctx context.Context, r *http.Request) ([]ContentVariant, error) {
    location := geolocation.FromRequest(r)
    if location == nil {
        return cs.getDefaultContent(ctx)
    }

    // Check cache first
    cacheKey := fmt.Sprintf("content:%s", location.Country)
    if cached := cs.cache.Get(cacheKey); cached != nil {
        return cached.([]ContentVariant), nil
    }

    // Get applicable segments
    segments, err := cs.getSegmentsForLocation(ctx, location)
    if err != nil {
        return nil, err
    }

    // Get content variants for segments
    variants, err := cs.getVariantsForSegments(ctx, segments)
    if err != nil {
        return nil, err
    }

    // Cache results
    cs.cache.Set(cacheKey, variants, time.Minute*15)

    return variants, nil
}

func (cs *ContentSegmentation) getSegmentsForLocation(ctx context.Context, location *geolocation.GeoInfo) ([]ContentSegment, error) {
    query := `
        SELECT id, name, countries, languages, demographics, start_date, end_date, active
        FROM content_segments
        WHERE active = true
        AND start_date <= NOW()
        AND (end_date IS NULL OR end_date >= NOW())
        AND (countries IS NULL OR countries @> $1)
        ORDER BY priority DESC
    `

    rows, err := cs.db.QueryContext(ctx, query, fmt.Sprintf(`["%s"]`, location.Country))
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var segments []ContentSegment
    for rows.Next() {
        var segment ContentSegment
        var countries, languages, demographics sql.NullString

        err := rows.Scan(
            &segment.ID, &segment.Name,
            &countries, &languages, &demographics,
            &segment.StartDate, &segment.EndDate, &segment.Active,
        )
        if err != nil {
            continue
        }

        // Parse JSON arrays
        if countries.Valid {
            json.Unmarshal([]byte(countries.String), &segment.Countries)
        }
        if languages.Valid {
            json.Unmarshal([]byte(languages.String), &segment.Languages)
        }
        if demographics.Valid {
            json.Unmarshal([]byte(demographics.String), &segment.Demographics)
        }

        segments = append(segments, segment)
    }

    return segments, nil
}

func (cs *ContentSegmentation) getVariantsForSegments(ctx context.Context, segments []ContentSegment) ([]ContentVariant, error) {
    if len(segments) == 0 {
        return cs.getDefaultContent(ctx)
    }

    segmentIDs := make([]string, len(segments))
    for i, segment := range segments {
        segmentIDs[i] = segment.ID
    }

    query := `
        SELECT id, segment_id, type, content, weight, priority
        FROM content_variants
        WHERE segment_id = ANY($1)
        ORDER BY priority DESC, weight DESC
    `

    rows, err := cs.db.QueryContext(ctx, query, pq.Array(segmentIDs))
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var variants []ContentVariant
    for rows.Next() {
        var variant ContentVariant
        var contentJSON string

        err := rows.Scan(
            &variant.ID, &variant.SegmentID, &variant.Type,
            &contentJSON, &variant.Weight, &variant.Priority,
        )
        if err != nil {
            continue
        }

        // Parse content JSON
        json.Unmarshal([]byte(contentJSON), &variant.Content)
        variants = append(variants, variant)
    }

    return variants, nil
}
```

## Regional Customization

### Currency and Pricing

```go
package pricing

import (
    "context"
    "fmt"
    "sync"
    "time"

    "github.com/rumendamyanov/go-geolocation"
)

type RegionalPricing struct {
    mu            sync.RWMutex
    exchangeRates map[string]float64
    countryRules  map[string]PricingRule
    baseCurrency  string
    lastUpdate    time.Time
}

type PricingRule struct {
    Currency      string  `json:"currency"`
    TaxRate       float64 `json:"tax_rate"`
    ShippingRate  float64 `json:"shipping_rate"`
    DiscountRate  float64 `json:"discount_rate"`
    PriceAdjust   float64 `json:"price_adjustment"` // Percentage adjustment
}

type Price struct {
    Amount        float64 `json:"amount"`
    Currency      string  `json:"currency"`
    BaseAmount    float64 `json:"base_amount"`
    BaseCurrency  string  `json:"base_currency"`
    TaxAmount     float64 `json:"tax_amount"`
    ShippingCost  float64 `json:"shipping_cost"`
    Total         float64 `json:"total"`
    FormattedPrice string `json:"formatted_price"`
}

func NewRegionalPricing() *RegionalPricing {
    rp := &RegionalPricing{
        exchangeRates: make(map[string]float64),
        countryRules:  make(map[string]PricingRule),
        baseCurrency:  "USD",
    }

    // Initialize country-specific pricing rules
    rp.initializePricingRules()

    // Start exchange rate updater
    go rp.updateExchangeRates()

    return rp
}

func (rp *RegionalPricing) initializePricingRules() {
    rp.countryRules = map[string]PricingRule{
        "US": {Currency: "USD", TaxRate: 0.08, ShippingRate: 9.99, DiscountRate: 0.0},
        "CA": {Currency: "CAD", TaxRate: 0.13, ShippingRate: 12.99, DiscountRate: 0.0},
        "GB": {Currency: "GBP", TaxRate: 0.20, ShippingRate: 7.99, DiscountRate: 0.0},
        "DE": {Currency: "EUR", TaxRate: 0.19, ShippingRate: 8.99, DiscountRate: 0.0},
        "FR": {Currency: "EUR", TaxRate: 0.20, ShippingRate: 8.99, DiscountRate: 0.0},
        "JP": {Currency: "JPY", TaxRate: 0.10, ShippingRate: 800, DiscountRate: 0.0},
        "AU": {Currency: "AUD", TaxRate: 0.10, ShippingRate: 15.99, DiscountRate: 0.0},
        "BR": {Currency: "BRL", TaxRate: 0.17, ShippingRate: 25.99, DiscountRate: 0.15, PriceAdjust: -0.20},
        "IN": {Currency: "INR", TaxRate: 0.18, ShippingRate: 150, DiscountRate: 0.10, PriceAdjust: -0.30},
    }
}

func (rp *RegionalPricing) CalculatePrice(basePrice float64, r *http.Request) *Price {
    location := geolocation.FromRequest(r)
    country := "US" // Default

    if location != nil {
        country = location.Country
    }

    rule, exists := rp.getPricingRule(country)
    if !exists {
        rule = rp.countryRules["US"] // Default to US pricing
    }

    // Get exchange rate
    exchangeRate := rp.getExchangeRate(rule.Currency)

    // Apply regional price adjustment
    adjustedPrice := basePrice
    if rule.PriceAdjust != 0 {
        adjustedPrice = basePrice * (1 + rule.PriceAdjust)
    }

    // Convert to local currency
    localPrice := adjustedPrice * exchangeRate

    // Calculate tax
    taxAmount := localPrice * rule.TaxRate

    // Calculate total
    total := localPrice + taxAmount + rule.ShippingRate

    // Apply discount if applicable
    if rule.DiscountRate > 0 {
        discountAmount := localPrice * rule.DiscountRate
        total -= discountAmount
    }

    return &Price{
        Amount:         localPrice,
        Currency:       rule.Currency,
        BaseAmount:     basePrice,
        BaseCurrency:   rp.baseCurrency,
        TaxAmount:      taxAmount,
        ShippingCost:   rule.ShippingRate,
        Total:          total,
        FormattedPrice: rp.formatPrice(total, rule.Currency),
    }
}

func (rp *RegionalPricing) formatPrice(amount float64, currency string) string {
    switch currency {
    case "USD":
        return fmt.Sprintf("$%.2f", amount)
    case "EUR":
        return fmt.Sprintf("€%.2f", amount)
    case "GBP":
        return fmt.Sprintf("£%.2f", amount)
    case "JPY":
        return fmt.Sprintf("¥%.0f", amount)
    case "CAD":
        return fmt.Sprintf("CAD $%.2f", amount)
    case "AUD":
        return fmt.Sprintf("AUD $%.2f", amount)
    case "BRL":
        return fmt.Sprintf("R$ %.2f", amount)
    case "INR":
        return fmt.Sprintf("₹%.2f", amount)
    default:
        return fmt.Sprintf("%.2f %s", amount, currency)
    }
}

func (rp *RegionalPricing) getPricingRule(country string) (PricingRule, bool) {
    rp.mu.RLock()
    defer rp.mu.RUnlock()

    rule, exists := rp.countryRules[country]
    return rule, exists
}

func (rp *RegionalPricing) getExchangeRate(currency string) float64 {
    if currency == rp.baseCurrency {
        return 1.0
    }

    rp.mu.RLock()
    defer rp.mu.RUnlock()

    if rate, exists := rp.exchangeRates[currency]; exists {
        return rate
    }

    return 1.0 // Fallback
}

func (rp *RegionalPricing) updateExchangeRates() {
    ticker := time.NewTicker(time.Hour) // Update every hour
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            rp.fetchExchangeRates()
        }
    }
}

func (rp *RegionalPricing) fetchExchangeRates() {
    // Implementation would fetch from exchange rate API
    // This is a simplified example
    newRates := map[string]float64{
        "EUR": 0.85,
        "GBP": 0.73,
        "JPY": 110.0,
        "CAD": 1.25,
        "AUD": 1.35,
        "BRL": 5.20,
        "INR": 74.50,
    }

    rp.mu.Lock()
    rp.exchangeRates = newRates
    rp.lastUpdate = time.Now()
    rp.mu.Unlock()
}
```

### Regional Product Catalog

```go
package catalog

import (
    "context"
    "database/sql"
    "encoding/json"

    "github.com/rumendamyanov/go-geolocation"
)

type RegionalCatalog struct {
    db        *sql.DB
    cache     ProductCache
    pricing   *pricing.RegionalPricing
}

type Product struct {
    ID           string                 `json:"id"`
    Name         string                 `json:"name"`
    Description  string                 `json:"description"`
    Category     string                 `json:"category"`
    BasePrice    float64                `json:"base_price"`
    LocalPrice   *pricing.Price         `json:"local_price"`
    Images       []string               `json:"images"`
    Availability RegionalAvailability   `json:"availability"`
    Attributes   map[string]interface{} `json:"attributes"`
    Variants     []ProductVariant       `json:"variants"`
    Restrictions []string               `json:"restrictions"`
}

type RegionalAvailability struct {
    Available     bool   `json:"available"`
    StockLevel    int    `json:"stock_level"`
    ShippingDays  int    `json:"shipping_days"`
    RestrictedIn  []string `json:"restricted_in"`
    Message       string `json:"message"`
}

type ProductVariant struct {
    ID         string                 `json:"id"`
    Name       string                 `json:"name"`
    Price      float64                `json:"price"`
    Attributes map[string]interface{} `json:"attributes"`
    Available  bool                   `json:"available"`
}

func NewRegionalCatalog(db *sql.DB, cache ProductCache, pricing *pricing.RegionalPricing) *RegionalCatalog {
    return &RegionalCatalog{
        db:      db,
        cache:   cache,
        pricing: pricing,
    }
}

func (rc *RegionalCatalog) GetProducts(ctx context.Context, r *http.Request, categoryID string, limit, offset int) ([]Product, error) {
    location := geolocation.FromRequest(r)
    country := "US"

    if location != nil {
        country = location.Country
    }

    // Check cache
    cacheKey := fmt.Sprintf("products:%s:%s:%d:%d", country, categoryID, limit, offset)
    if cached := rc.cache.Get(cacheKey); cached != nil {
        return cached.([]Product), nil
    }

    // Query database
    query := `
        SELECT p.id, p.name, p.description, p.category, p.base_price,
               p.images, p.attributes,
               ra.available, ra.stock_level, ra.shipping_days,
               ra.restricted_countries, ra.availability_message
        FROM products p
        LEFT JOIN regional_availability ra ON p.id = ra.product_id AND ra.country = $1
        WHERE ($2 = '' OR p.category = $2)
        AND (ra.available IS NULL OR ra.available = true)
        AND (ra.restricted_countries IS NULL OR NOT ra.restricted_countries @> $3)
        ORDER BY p.created_at DESC
        LIMIT $4 OFFSET $5
    `

    rows, err := rc.db.QueryContext(ctx, query,
        country, categoryID, fmt.Sprintf(`["%s"]`, country), limit, offset)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var products []Product
    for rows.Next() {
        var product Product
        var imagesJSON, attributesJSON sql.NullString
        var available sql.NullBool
        var stockLevel, shippingDays sql.NullInt64
        var restrictedCountries, availabilityMessage sql.NullString

        err := rows.Scan(
            &product.ID, &product.Name, &product.Description,
            &product.Category, &product.BasePrice,
            &imagesJSON, &attributesJSON,
            &available, &stockLevel, &shippingDays,
            &restrictedCountries, &availabilityMessage,
        )
        if err != nil {
            continue
        }

        // Parse JSON fields
        if imagesJSON.Valid {
            json.Unmarshal([]byte(imagesJSON.String), &product.Images)
        }
        if attributesJSON.Valid {
            json.Unmarshal([]byte(attributesJSON.String), &product.Attributes)
        }

        // Set availability
        product.Availability = RegionalAvailability{
            Available:    available.Valid && available.Bool,
            StockLevel:   int(stockLevel.Int64),
            ShippingDays: int(shippingDays.Int64),
            Message:      availabilityMessage.String,
        }

        if restrictedCountries.Valid {
            json.Unmarshal([]byte(restrictedCountries.String), &product.Availability.RestrictedIn)
        }

        // Calculate local pricing
        product.LocalPrice = rc.pricing.CalculatePrice(product.BasePrice, r)

        // Get product variants
        product.Variants, _ = rc.getProductVariants(ctx, product.ID, country, r)

        // Check restrictions
        product.Restrictions = rc.getProductRestrictions(product.ID, country)

        products = append(products, product)
    }

    // Cache results
    rc.cache.Set(cacheKey, products, time.Minute*10)

    return products, nil
}

func (rc *RegionalCatalog) getProductVariants(ctx context.Context, productID, country string, r *http.Request) ([]ProductVariant, error) {
    query := `
        SELECT v.id, v.name, v.price, v.attributes,
               COALESCE(ra.available, true) as available
        FROM product_variants v
        LEFT JOIN regional_availability ra ON v.id = ra.variant_id AND ra.country = $2
        WHERE v.product_id = $1
        AND (ra.available IS NULL OR ra.available = true)
    `

    rows, err := rc.db.QueryContext(ctx, query, productID, country)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var variants []ProductVariant
    for rows.Next() {
        var variant ProductVariant
        var attributesJSON string

        err := rows.Scan(
            &variant.ID, &variant.Name, &variant.Price,
            &attributesJSON, &variant.Available,
        )
        if err != nil {
            continue
        }

        // Parse attributes
        json.Unmarshal([]byte(attributesJSON), &variant.Attributes)

        variants = append(variants, variant)
    }

    return variants, nil
}

func (rc *RegionalCatalog) getProductRestrictions(productID, country string) []string {
    // Implementation would check various restriction rules
    var restrictions []string

    // Example restrictions
    restrictionMap := map[string]map[string][]string{
        "alcohol": {
            "US": {"age_verification_required", "no_shipping_to_dry_counties"},
            "SA": {"prohibited"},
        },
        "electronics": {
            "EU": {"ce_marking_required", "rohs_compliance"},
            "US": {"fcc_certification_required"},
        },
    }

    // This would typically query the database for actual restrictions
    return restrictions
}
```

## Content Management

### Dynamic Content System

```go
package cms

import (
    "context"
    "database/sql"
    "encoding/json"
    "time"

    "github.com/rumendamyanov/go-geolocation"
)

type ContentManagementSystem struct {
    db    *sql.DB
    cache ContentCache
}

type ContentBlock struct {
    ID           string                 `json:"id"`
    Type         string                 `json:"type"` // "banner", "text", "image", "video", "carousel"
    Title        string                 `json:"title"`
    Content      map[string]interface{} `json:"content"`
    Targeting    ContentTargeting       `json:"targeting"`
    Scheduling   ContentScheduling      `json:"scheduling"`
    Priority     int                    `json:"priority"`
    Active       bool                   `json:"active"`
    CreatedAt    time.Time              `json:"created_at"`
    UpdatedAt    time.Time              `json:"updated_at"`
}

type ContentTargeting struct {
    Countries    []string `json:"countries"`
    ExcludeCountries []string `json:"exclude_countries"`
    Languages    []string `json:"languages"`
    Devices      []string `json:"devices"` // "mobile", "tablet", "desktop"
    UserSegments []string `json:"user_segments"`
    TimeZones    []string `json:"time_zones"`
}

type ContentScheduling struct {
    StartDate    *time.Time `json:"start_date"`
    EndDate      *time.Time `json:"end_date"`
    DaysOfWeek   []int      `json:"days_of_week"` // 0-6, Sunday=0
    HoursOfDay   []int      `json:"hours_of_day"` // 0-23
    TimeZone     string     `json:"time_zone"`
}

func NewContentManagementSystem(db *sql.DB, cache ContentCache) *ContentManagementSystem {
    return &ContentManagementSystem{
        db:    db,
        cache: cache,
    }
}

func (cms *ContentManagementSystem) GetContentForPage(ctx context.Context, r *http.Request, pageID string) ([]ContentBlock, error) {
    location := geolocation.FromRequest(r)
    userAgent := r.Header.Get("User-Agent")
    device := cms.detectDevice(userAgent)

    country := "unknown"
    if location != nil {
        country = location.Country
    }

    // Check cache
    cacheKey := fmt.Sprintf("content:%s:%s:%s", pageID, country, device)
    if cached := cms.cache.Get(cacheKey); cached != nil {
        return cached.([]ContentBlock), nil
    }

    // Query database for applicable content
    query := `
        SELECT cb.id, cb.type, cb.title, cb.content, cb.targeting,
               cb.scheduling, cb.priority, cb.active, cb.created_at, cb.updated_at
        FROM content_blocks cb
        JOIN page_content_blocks pcb ON cb.id = pcb.content_block_id
        WHERE pcb.page_id = $1
        AND cb.active = true
        AND (cb.targeting->>'countries' IS NULL
             OR cb.targeting->>'countries' @> $2
             OR cb.targeting->>'countries' = '[]')
        AND (cb.targeting->>'exclude_countries' IS NULL
             OR NOT cb.targeting->>'exclude_countries' @> $2)
        ORDER BY cb.priority DESC, cb.created_at DESC
    `

    rows, err := cms.db.QueryContext(ctx, query, pageID, fmt.Sprintf(`["%s"]`, country))
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var contentBlocks []ContentBlock
    for rows.Next() {
        var block ContentBlock
        var contentJSON, targetingJSON, schedulingJSON string

        err := rows.Scan(
            &block.ID, &block.Type, &block.Title,
            &contentJSON, &targetingJSON, &schedulingJSON,
            &block.Priority, &block.Active,
            &block.CreatedAt, &block.UpdatedAt,
        )
        if err != nil {
            continue
        }

        // Parse JSON fields
        json.Unmarshal([]byte(contentJSON), &block.Content)
        json.Unmarshal([]byte(targetingJSON), &block.Targeting)
        json.Unmarshal([]byte(schedulingJSON), &block.Scheduling)

        // Check targeting criteria
        if cms.matchesTargeting(block.Targeting, country, device, r) &&
           cms.matchesScheduling(block.Scheduling) {
            contentBlocks = append(contentBlocks, block)
        }
    }

    // Cache results
    cms.cache.Set(cacheKey, contentBlocks, time.Minute*5)

    return contentBlocks, nil
}

func (cms *ContentManagementSystem) matchesTargeting(targeting ContentTargeting, country, device string, r *http.Request) bool {
    // Check country targeting
    if len(targeting.Countries) > 0 {
        found := false
        for _, c := range targeting.Countries {
            if c == country {
                found = true
                break
            }
        }
        if !found {
            return false
        }
    }

    // Check excluded countries
    for _, c := range targeting.ExcludeCountries {
        if c == country {
            return false
        }
    }

    // Check device targeting
    if len(targeting.Devices) > 0 {
        found := false
        for _, d := range targeting.Devices {
            if d == device {
                found = true
                break
            }
        }
        if !found {
            return false
        }
    }

    // Check language targeting
    if len(targeting.Languages) > 0 {
        acceptLang := r.Header.Get("Accept-Language")
        // Simplified language matching
        found := false
        for _, lang := range targeting.Languages {
            if strings.Contains(acceptLang, lang) {
                found = true
                break
            }
        }
        if !found {
            return false
        }
    }

    return true
}

func (cms *ContentManagementSystem) matchesScheduling(scheduling ContentScheduling) bool {
    now := time.Now()

    // Check date range
    if scheduling.StartDate != nil && now.Before(*scheduling.StartDate) {
        return false
    }
    if scheduling.EndDate != nil && now.After(*scheduling.EndDate) {
        return false
    }

    // Apply timezone if specified
    if scheduling.TimeZone != "" {
        if loc, err := time.LoadLocation(scheduling.TimeZone); err == nil {
            now = now.In(loc)
        }
    }

    // Check day of week
    if len(scheduling.DaysOfWeek) > 0 {
        currentDay := int(now.Weekday())
        found := false
        for _, day := range scheduling.DaysOfWeek {
            if day == currentDay {
                found = true
                break
            }
        }
        if !found {
            return false
        }
    }

    // Check hour of day
    if len(scheduling.HoursOfDay) > 0 {
        currentHour := now.Hour()
        found := false
        for _, hour := range scheduling.HoursOfDay {
            if hour == currentHour {
                found = true
                break
            }
        }
        if !found {
            return false
        }
    }

    return true
}

func (cms *ContentManagementSystem) detectDevice(userAgent string) string {
    ua := strings.ToLower(userAgent)

    if strings.Contains(ua, "mobile") || strings.Contains(ua, "android") || strings.Contains(ua, "iphone") {
        return "mobile"
    }
    if strings.Contains(ua, "tablet") || strings.Contains(ua, "ipad") {
        return "tablet"
    }
    return "desktop"
}
```

## Performance Optimization

### Edge Caching Strategy

```go
package caching

import (
    "context"
    "fmt"
    "time"

    "github.com/go-redis/redis/v8"
    "github.com/rumendamyanov/go-geolocation"
)

type EdgeCache struct {
    redis    *redis.Client
    ttlMap   map[string]time.Duration
    keyPrefix string
}

func NewEdgeCache(redisClient *redis.Client) *EdgeCache {
    return &EdgeCache{
        redis:     redisClient,
        keyPrefix: "geo_content:",
        ttlMap: map[string]time.Duration{
            "static":     time.Hour * 24,      // Static content - 24 hours
            "product":    time.Hour * 2,       // Product data - 2 hours
            "pricing":    time.Minute * 30,    // Pricing - 30 minutes
            "promotion":  time.Minute * 15,    // Promotions - 15 minutes
            "inventory":  time.Minute * 5,     // Inventory - 5 minutes
        },
    }
}

func (ec *EdgeCache) generateKey(contentType, country, identifier string) string {
    return fmt.Sprintf("%s%s:%s:%s", ec.keyPrefix, contentType, country, identifier)
}

func (ec *EdgeCache) Set(ctx context.Context, contentType, country, identifier string, data interface{}) error {
    key := ec.generateKey(contentType, country, identifier)
    ttl := ec.ttlMap[contentType]
    if ttl == 0 {
        ttl = time.Hour // Default TTL
    }

    return ec.redis.Set(ctx, key, data, ttl).Err()
}

func (ec *EdgeCache) Get(ctx context.Context, contentType, country, identifier string) (string, error) {
    key := ec.generateKey(contentType, country, identifier)
    return ec.redis.Get(ctx, key).Result()
}

func (ec *EdgeCache) Invalidate(ctx context.Context, contentType, country string) error {
    pattern := ec.generateKey(contentType, country, "*")
    keys, err := ec.redis.Keys(ctx, pattern).Result()
    if err != nil {
        return err
    }

    if len(keys) > 0 {
        return ec.redis.Del(ctx, keys...).Err()
    }

    return nil
}

// Middleware for automatic caching
func (ec *EdgeCache) CacheMiddleware(contentType string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            location := geolocation.FromRequest(r)
            country := "unknown"
            if location != nil {
                country = location.Country
            }

            // Generate cache key from request
            identifier := ec.generateRequestIdentifier(r)

            // Try to get from cache
            cached, err := ec.Get(r.Context(), contentType, country, identifier)
            if err == nil && cached != "" {
                w.Header().Set("Content-Type", "application/json")
                w.Header().Set("X-Cache", "HIT")
                w.Write([]byte(cached))
                return
            }

            // Create response recorder to capture output
            recorder := &ResponseRecorder{
                ResponseWriter: w,
                Body:          new(bytes.Buffer),
            }

            next.ServeHTTP(recorder, r)

            // Cache the response if successful
            if recorder.StatusCode == http.StatusOK {
                ec.Set(r.Context(), contentType, country, identifier, recorder.Body.String())
            }

            // Set cache miss header
            w.Header().Set("X-Cache", "MISS")
        })
    }
}

func (ec *EdgeCache) generateRequestIdentifier(r *http.Request) string {
    // Generate identifier based on request parameters
    path := r.URL.Path
    query := r.URL.RawQuery

    if query != "" {
        return fmt.Sprintf("%s?%s", path, query)
    }
    return path
}

type ResponseRecorder struct {
    http.ResponseWriter
    Body       *bytes.Buffer
    StatusCode int
}

func (rr *ResponseRecorder) Write(data []byte) (int, error) {
    rr.Body.Write(data)
    return rr.ResponseWriter.Write(data)
}

func (rr *ResponseRecorder) WriteHeader(statusCode int) {
    rr.StatusCode = statusCode
    rr.ResponseWriter.WriteHeader(statusCode)
}
```

## CDN Integration

### Cloudflare Workers Integration

```javascript
// cloudflare-worker.js - Geographic content routing
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request))
})

async function handleRequest(request) {
  // Get geographic information from Cloudflare
  const country = request.cf.country
  const continent = request.cf.continent
  const timezone = request.cf.timezone

  // Parse request
  const url = new URL(request.url)
  const path = url.pathname

  // Define content routing rules
  const contentRules = {
    '/api/products': {
      'US': 'https://api-us.example.com',
      'CA': 'https://api-us.example.com',
      'GB': 'https://api-eu.example.com',
      'DE': 'https://api-eu.example.com',
      'FR': 'https://api-eu.example.com',
      'JP': 'https://api-asia.example.com',
      'KR': 'https://api-asia.example.com',
      'default': 'https://api-global.example.com'
    },
    '/api/pricing': {
      'US': 'https://pricing-us.example.com',
      'EU': 'https://pricing-eu.example.com',
      'ASIA': 'https://pricing-asia.example.com',
      'default': 'https://pricing-global.example.com'
    }
  }

  // Check if path matches content rules
  for (const [rulePath, destinations] of Object.entries(contentRules)) {
    if (path.startsWith(rulePath)) {
      let targetUrl = destinations[country] || destinations['default']

      // Handle regional fallbacks
      if (!targetUrl) {
        if (['DE', 'FR', 'GB', 'IT', 'ES'].includes(country)) {
          targetUrl = destinations['EU']
        } else if (['JP', 'KR', 'CN', 'IN'].includes(country)) {
          targetUrl = destinations['ASIA']
        } else {
          targetUrl = destinations['default']
        }
      }

      // Create new request to regional API
      const modifiedUrl = targetUrl + url.pathname + url.search
      const modifiedRequest = new Request(modifiedUrl, {
        method: request.method,
        headers: request.headers,
        body: request.body
      })

      // Add geographic headers
      modifiedRequest.headers.set('X-Country', country)
      modifiedRequest.headers.set('X-Continent', continent)
      modifiedRequest.headers.set('X-Timezone', timezone)

      // Forward request and return response
      const response = await fetch(modifiedRequest)

      // Add cache headers based on content type
      const modifiedResponse = new Response(response.body, response)
      modifiedResponse.headers.set('Cache-Control', getCacheControl(path))
      modifiedResponse.headers.set('Vary', 'CF-IPCountry')

      return modifiedResponse
    }
  }

  // Default behavior - forward to origin
  return fetch(request)
}

function getCacheControl(path) {
  if (path.includes('/pricing')) {
    return 'public, max-age=300' // 5 minutes for pricing
  } else if (path.includes('/products')) {
    return 'public, max-age=1800' // 30 minutes for products
  } else if (path.includes('/static')) {
    return 'public, max-age=86400' // 24 hours for static content
  }
  return 'public, max-age=600' // 10 minutes default
}
```

## Legal and Compliance

### GDPR Compliance Handler

```go
package compliance

import (
    "context"
    "encoding/json"
    "net/http"
    "time"

    "github.com/rumendamyanov/go-geolocation"
)

type ComplianceManager struct {
    GDPRCountries  map[string]bool
    CCPAStates     map[string]bool
    cookieConsent  ConsentManager
}

type ConsentData struct {
    UserID         string    `json:"user_id"`
    Country        string    `json:"country"`
    ConsentType    string    `json:"consent_type"` // "gdpr", "ccpa", "general"
    ConsentGiven   bool      `json:"consent_given"`
    ConsentDate    time.Time `json:"consent_date"`
    ConsentVersion string    `json:"consent_version"`
    Categories     []string  `json:"categories"` // "necessary", "analytics", "marketing"
}

type ConsentManager interface {
    GetConsent(ctx context.Context, userID string) (*ConsentData, error)
    SetConsent(ctx context.Context, consent *ConsentData) error
    RequiresConsent(country string) bool
}

func NewComplianceManager(consentMgr ConsentManager) *ComplianceManager {
    return &ComplianceManager{
        cookieConsent: consentMgr,
        GDPRCountries: map[string]bool{
            "AT": true, "BE": true, "BG": true, "HR": true, "CY": true,
            "CZ": true, "DK": true, "EE": true, "FI": true, "FR": true,
            "DE": true, "GR": true, "HU": true, "IE": true, "IT": true,
            "LV": true, "LT": true, "LU": true, "MT": true, "NL": true,
            "PL": true, "PT": true, "RO": true, "SK": true, "SI": true,
            "ES": true, "SE": true, "GB": true, // UK still follows GDPR-like rules
        },
        CCPAStates: map[string]bool{
            "CA": true, // California
        },
    }
}

func (cm *ComplianceManager) ComplianceMiddleware() func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            location := geolocation.FromRequest(r)
            if location == nil {
                next.ServeHTTP(w, r)
                return
            }

            // Check compliance requirements
            complianceInfo := cm.getComplianceRequirements(location.Country)

            // Add compliance headers
            w.Header().Set("X-Compliance-Region", complianceInfo.Region)
            w.Header().Set("X-Requires-Consent", fmt.Sprintf("%t", complianceInfo.RequiresConsent))

            // Store compliance info in context
            ctx := context.WithValue(r.Context(), "compliance", complianceInfo)
            r = r.WithContext(ctx)

            next.ServeHTTP(w, r)
        })
    }
}

type ComplianceInfo struct {
    Region           string   `json:"region"`
    RequiresConsent  bool     `json:"requires_consent"`
    ConsentType      string   `json:"consent_type"`
    DataRetention    int      `json:"data_retention_days"`
    RightToForgotten bool     `json:"right_to_forgotten"`
    RequiredNotices  []string `json:"required_notices"`
}

func (cm *ComplianceManager) getComplianceRequirements(country string) ComplianceInfo {
    info := ComplianceInfo{
        Region:          "general",
        RequiresConsent: false,
        DataRetention:   365,
    }

    if cm.GDPRCountries[country] {
        info.Region = "gdpr"
        info.RequiresConsent = true
        info.ConsentType = "gdpr"
        info.DataRetention = 365
        info.RightToForgotten = true
        info.RequiredNotices = []string{"cookie_notice", "privacy_policy", "data_processing_notice"}
    } else if cm.CCPAStates[country] {
        info.Region = "ccpa"
        info.RequiresConsent = true
        info.ConsentType = "ccpa"
        info.DataRetention = 365
        info.RightToForgotten = true
        info.RequiredNotices = []string{"ccpa_notice", "do_not_sell_notice"}
    }

    return info
}

func (cm *ComplianceManager) ConsentHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)
    if location == nil {
        http.Error(w, "Location not available", http.StatusBadRequest)
        return
    }

    switch r.Method {
    case http.MethodGet:
        cm.getConsentStatus(w, r, location)
    case http.MethodPost:
        cm.setConsentStatus(w, r, location)
    default:
        http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
    }
}

func (cm *ComplianceManager) getConsentStatus(w http.ResponseWriter, r *http.Request, location *geolocation.GeoInfo) {
    userID := r.URL.Query().Get("user_id")
    if userID == "" {
        userID = "anonymous"
    }

    consent, err := cm.cookieConsent.GetConsent(r.Context(), userID)
    if err != nil {
        http.Error(w, "Error retrieving consent", http.StatusInternalServerError)
        return
    }

    complianceInfo := cm.getComplianceRequirements(location.Country)

    response := map[string]interface{}{
        "compliance":      complianceInfo,
        "consent":         consent,
        "requires_action": complianceInfo.RequiresConsent && (consent == nil || !consent.ConsentGiven),
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}

func (cm *ComplianceManager) setConsentStatus(w http.ResponseWriter, r *http.Request, location *geolocation.GeoInfo) {
    var consentRequest struct {
        UserID     string   `json:"user_id"`
        Consent    bool     `json:"consent_given"`
        Categories []string `json:"categories"`
    }

    if err := json.NewDecoder(r.Body).Decode(&consentRequest); err != nil {
        http.Error(w, "Invalid request body", http.StatusBadRequest)
        return
    }

    complianceInfo := cm.getComplianceRequirements(location.Country)

    consent := &ConsentData{
        UserID:         consentRequest.UserID,
        Country:        location.Country,
        ConsentType:    complianceInfo.ConsentType,
        ConsentGiven:   consentRequest.Consent,
        ConsentDate:    time.Now(),
        ConsentVersion: "1.0",
        Categories:     consentRequest.Categories,
    }

    if err := cm.cookieConsent.SetConsent(r.Context(), consent); err != nil {
        http.Error(w, "Error saving consent", http.StatusInternalServerError)
        return
    }

    // Set consent cookie
    cookie := &http.Cookie{
        Name:     "consent_status",
        Value:    fmt.Sprintf("%t", consent.ConsentGiven),
        Path:     "/",
        MaxAge:   86400 * 365, // 1 year
        HttpOnly: true,
        Secure:   true,
        SameSite: http.SameSiteLaxMode,
    }
    http.SetCookie(w, cookie)

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]interface{}{
        "status":  "success",
        "consent": consent,
    })
}
```

## Analytics and Monitoring

### Geographic Analytics

```go
package analytics

import (
    "context"
    "database/sql"
    "encoding/json"
    "time"

    "github.com/rumendamyanov/go-geolocation"
)

type GeoAnalytics struct {
    db        *sql.DB
    collector *EventCollector
}

type GeoEvent struct {
    EventID     string                 `json:"event_id"`
    EventType   string                 `json:"event_type"`
    Country     string                 `json:"country"`
    Region      string                 `json:"region"`
    City        string                 `json:"city"`
    UserAgent   string                 `json:"user_agent"`
    DeviceType  string                 `json:"device_type"`
    Properties  map[string]interface{} `json:"properties"`
    Timestamp   time.Time              `json:"timestamp"`
}

type CountryStats struct {
    Country        string  `json:"country"`
    TotalEvents    int64   `json:"total_events"`
    UniqueVisitors int64   `json:"unique_visitors"`
    ConversionRate float64 `json:"conversion_rate"`
    AvgSessionTime float64 `json:"avg_session_time"`
    BounceRate     float64 `json:"bounce_rate"`
    Revenue        float64 `json:"revenue"`
}

func NewGeoAnalytics(db *sql.DB) *GeoAnalytics {
    return &GeoAnalytics{
        db:        db,
        collector: NewEventCollector(db),
    }
}

func (ga *GeoAnalytics) TrackEvent(r *http.Request, eventType string, properties map[string]interface{}) error {
    location := geolocation.FromRequest(r)

    event := GeoEvent{
        EventID:    generateEventID(),
        EventType:  eventType,
        UserAgent:  r.Header.Get("User-Agent"),
        DeviceType: detectDevice(r.Header.Get("User-Agent")),
        Properties: properties,
        Timestamp:  time.Now(),
    }

    if location != nil {
        event.Country = location.Country
        // Add more location details if available
        if city := r.Header.Get("CF-IPCity"); city != "" {
            event.City = city
        }
        if region := r.Header.Get("CF-Region"); region != "" {
            event.Region = region
        }
    }

    return ga.collector.Collect(event)
}

func (ga *GeoAnalytics) GetCountryStats(ctx context.Context, startDate, endDate time.Time) ([]CountryStats, error) {
    query := `
        SELECT
            country,
            COUNT(*) as total_events,
            COUNT(DISTINCT session_id) as unique_visitors,
            COALESCE(
                COUNT(CASE WHEN event_type = 'conversion' THEN 1 END)::float /
                NULLIF(COUNT(DISTINCT session_id), 0), 0
            ) as conversion_rate,
            COALESCE(AVG(session_duration), 0) as avg_session_time,
            COALESCE(
                COUNT(CASE WHEN page_views = 1 THEN 1 END)::float /
                NULLIF(COUNT(DISTINCT session_id), 0), 0
            ) as bounce_rate,
            COALESCE(SUM(revenue), 0) as revenue
        FROM geo_events
        WHERE timestamp BETWEEN $1 AND $2
        AND country != ''
        GROUP BY country
        ORDER BY total_events DESC
    `

    rows, err := ga.db.QueryContext(ctx, query, startDate, endDate)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var stats []CountryStats
    for rows.Next() {
        var stat CountryStats
        err := rows.Scan(
            &stat.Country, &stat.TotalEvents, &stat.UniqueVisitors,
            &stat.ConversionRate, &stat.AvgSessionTime,
            &stat.BounceRate, &stat.Revenue,
        )
        if err != nil {
            continue
        }

        stats = append(stats, stat)
    }

    return stats, nil
}

func (ga *GeoAnalytics) GetGeoHeatmapData(ctx context.Context, eventType string, startDate, endDate time.Time) (map[string]interface{}, error) {
    query := `
        SELECT country, COUNT(*) as event_count
        FROM geo_events
        WHERE event_type = $1
        AND timestamp BETWEEN $2 AND $3
        AND country != ''
        GROUP BY country
        ORDER BY event_count DESC
    `

    rows, err := ga.db.QueryContext(ctx, query, eventType, startDate, endDate)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    heatmapData := make(map[string]interface{})
    maxValue := 0

    for rows.Next() {
        var country string
        var count int

        if err := rows.Scan(&country, &count); err != nil {
            continue
        }

        heatmapData[country] = count
        if count > maxValue {
            maxValue = count
        }
    }

    // Normalize values for heatmap (0-100 scale)
    for country, count := range heatmapData {
        normalized := float64(count.(int)) / float64(maxValue) * 100
        heatmapData[country] = normalized
    }

    return heatmapData, nil
}

type EventCollector struct {
    db    *sql.DB
    batch []GeoEvent
    mutex sync.Mutex
}

func NewEventCollector(db *sql.DB) *EventCollector {
    ec := &EventCollector{
        db:    db,
        batch: make([]GeoEvent, 0, 100),
    }

    // Start batch processor
    go ec.processBatch()

    return ec
}

func (ec *EventCollector) Collect(event GeoEvent) error {
    ec.mutex.Lock()
    defer ec.mutex.Unlock()

    ec.batch = append(ec.batch, event)

    // Flush if batch is full
    if len(ec.batch) >= 100 {
        return ec.flush()
    }

    return nil
}

func (ec *EventCollector) flush() error {
    if len(ec.batch) == 0 {
        return nil
    }

    tx, err := ec.db.Begin()
    if err != nil {
        return err
    }
    defer tx.Rollback()

    stmt, err := tx.Prepare(`
        INSERT INTO geo_events
        (event_id, event_type, country, region, city, user_agent, device_type, properties, timestamp)
        VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9)
    `)
    if err != nil {
        return err
    }
    defer stmt.Close()

    for _, event := range ec.batch {
        propertiesJSON, _ := json.Marshal(event.Properties)

        _, err := stmt.Exec(
            event.EventID, event.EventType, event.Country,
            event.Region, event.City, event.UserAgent,
            event.DeviceType, string(propertiesJSON), event.Timestamp,
        )
        if err != nil {
            continue // Skip failed events
        }
    }

    if err := tx.Commit(); err != nil {
        return err
    }

    ec.batch = ec.batch[:0] // Clear batch
    return nil
}

func (ec *EventCollector) processBatch() {
    ticker := time.NewTicker(time.Second * 30) // Flush every 30 seconds
    defer ticker.Stop()

    for range ticker.C {
        ec.mutex.Lock()
        ec.flush()
        ec.mutex.Unlock()
    }
}
```

## Next Steps

- **[Analytics & Tracking](analytics)** - Advanced analytics and tracking patterns
- **[API Development Patterns](api-patterns)** - RESTful APIs with geolocation
- **[Configuration Reference](config-reference)** - Complete configuration options
- **[Error Handling](error-handling)** - Comprehensive error handling patterns

## Additional Resources

- [Content Delivery Network Best Practices](https://developers.cloudflare.com/cache/about/cache-performance/)
- [GDPR Compliance Guide](https://gdpr.eu/compliance/)
- [Geographic Targeting in Digital Marketing](https://support.google.com/google-ads/answer/2453995)
- [Web Performance Optimization](https://web.dev/performance/)
