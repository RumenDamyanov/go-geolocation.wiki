# Language Negotiation

Advanced language negotiation in go-geolocation helps you build truly international applications by intelligently selecting the best language for users based on their location, browser preferences, and your site's available languages.

## Overview

The language negotiation system provides:

- **Browser Language Detection**: Parse Accept-Language headers
- **Country-Specific Languages**: Map countries to their primary languages
- **Intelligent Matching**: Match user preferences with available site languages
- **Fallback Strategy**: Graceful degradation when no matches are found
- **Cookie Integration**: Remember user language preferences
- **Multi-language Countries**: Handle countries with multiple official languages

## Basic Language Detection

### Simple Browser Language

Get the user's preferred language from their browser:

```go
func simpleLanguageHandler(w http.ResponseWriter, r *http.Request) {
    langInfo := geolocation.ParseLanguageInfo(r)

    fmt.Fprintf(w, "Preferred Language: %s\n", langInfo.Default)
    fmt.Fprintf(w, "All Languages: %v\n", langInfo.Supported)
    fmt.Fprintf(w, "Quality Scores: %v\n", langInfo.Quality)
}
```

### Combined with Geolocation

Use both location and language preferences:

```go
func geoLanguageHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)
    langInfo := geolocation.ParseLanguageInfo(r)

    fmt.Fprintf(w, "User from %s prefers %s\n",
        location.Country, langInfo.Default)

    // Example: Show content in user's language for their country
    if isLanguageAvailableForCountry(location.Country, langInfo.Default) {
        fmt.Fprintf(w, "✅ We support %s for %s users\n",
            langInfo.Default, location.Country)
    } else {
        fmt.Fprintf(w, "❌ %s not available for %s, using default\n",
            langInfo.Default, location.Country)
    }
}

func isLanguageAvailableForCountry(country, language string) bool {
    // Your business logic here
    supportedLanguages := map[string][]string{
        "US": {"en"},
        "CA": {"en", "fr"},
        "DE": {"de", "en"},
        "FR": {"fr", "en"},
        "ES": {"es", "en"},
        "JP": {"ja", "en"},
    }

    langs, exists := supportedLanguages[country]
    if !exists {
        return false
    }

    for _, lang := range langs {
        if strings.HasPrefix(language, lang) {
            return true
        }
    }
    return false
}
```

## Advanced Language Configuration

### Multi-language Countries

Handle countries with multiple official languages:

```go
func advancedLanguageHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    // Define your language configuration
    config := &geolocation.Config{
        DefaultLanguage: "en",
        CountryToLanguageMap: map[string][]string{
            "CA": {"en", "fr"},           // Canada: English (default), French
            "CH": {"de", "fr", "it"},     // Switzerland: German, French, Italian
            "BE": {"nl", "fr", "de"},     // Belgium: Dutch, French, German
            "IN": {"hi", "en"},           // India: Hindi, English
            "ZA": {"en", "af", "zu"},     // South Africa: English, Afrikaans, Zulu
            "SG": {"en", "zh", "ms", "ta"}, // Singapore: English, Chinese, Malay, Tamil
        },
    }

    // Available languages on your website
    availableLanguages := []string{"en", "fr", "de", "es", "zh", "ja"}

    // Get the best language for this user
    bestLanguage := geolocation.GetLanguageForCountry(r, config, location.Country, availableLanguages)

    fmt.Fprintf(w, "User from %s\n", location.Country)
    fmt.Fprintf(w, "Best language: %s\n", bestLanguage)
    fmt.Fprintf(w, "Available site languages: %v\n", availableLanguages)

    // Explain the selection logic
    explainLanguageSelection(w, r, config, location.Country, availableLanguages, bestLanguage)
}

func explainLanguageSelection(w http.ResponseWriter, r *http.Request, config *geolocation.Config, country string, available []string, selected string) {
    langInfo := geolocation.ParseLanguageInfo(r)
    countryLanguages := config.CountryToLanguageMap[country]

    fmt.Fprintf(w, "\n🔍 Selection Logic:\n")
    fmt.Fprintf(w, "Browser languages: %v\n", langInfo.Supported)
    fmt.Fprintf(w, "Country languages: %v\n", countryLanguages)
    fmt.Fprintf(w, "Site languages: %v\n", available)
    fmt.Fprintf(w, "Selected: %s\n", selected)

    // Show why this language was selected
    if contains(langInfo.Supported, selected) && contains(available, selected) {
        fmt.Fprintf(w, "✅ Perfect match: Browser wants %s, site supports %s\n", selected, selected)
    } else if contains(countryLanguages, selected) && contains(available, selected) {
        fmt.Fprintf(w, "✅ Country match: %s is official in %s, site supports %s\n", selected, country, selected)
    } else {
        fmt.Fprintf(w, "⚠️ Fallback: Using default language %s\n", selected)
    }
}

func contains(slice []string, item string) bool {
    for _, s := range slice {
        if strings.HasPrefix(item, s) || strings.HasPrefix(s, item) {
            return true
        }
    }
    return false
}
```

## Language Cookie Management

### Automatic Cookie Setting

Automatically set language cookies based on negotiation:

```go
func languageCookieHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    config := &geolocation.Config{
        DefaultLanguage: "en",
        CountryToLanguageMap: map[string][]string{
            "CA": {"en", "fr"},
            "CH": {"de", "fr", "it"},
            "BE": {"nl", "fr", "de"},
        },
    }

    availableLanguages := []string{"en", "fr", "de", "nl", "it", "es"}

    // Check if we should set a language cookie
    if geolocation.ShouldSetLanguage(r, "lang") {
        // Get the best language for this user
        bestLanguage := geolocation.GetLanguageForCountry(r, config, location.Country, availableLanguages)

        // Set language cookie for 30 days
        cookie := &http.Cookie{
            Name:     "lang",
            Value:    bestLanguage,
            Path:     "/",
            MaxAge:   86400 * 30, // 30 days
            HttpOnly: false,      // Allow JavaScript access for client-side language switching
            Secure:   false,      // Set to true in production with HTTPS
        }

        geolocation.SetCookie(w, "lang", bestLanguage, cookie)

        fmt.Fprintf(w, "🍪 Language cookie set to: %s\n", bestLanguage)
        fmt.Fprintf(w, "User from %s, best match: %s\n", location.Country, bestLanguage)
    } else {
        // Cookie already exists
        if cookie, err := r.Cookie("lang"); err == nil {
            fmt.Fprintf(w, "🍪 Existing language cookie: %s\n", cookie.Value)
        }
    }
}
```

### Manual Language Override

Allow users to manually override language selection:

```go
func languageOverrideHandler(w http.ResponseWriter, r *http.Request) {
    // Check for manual language parameter
    if manualLang := r.URL.Query().Get("lang"); manualLang != "" {
        // Validate the language is supported
        supportedLanguages := []string{"en", "fr", "de", "es", "ja", "zh"}

        if isValidLanguage(manualLang, supportedLanguages) {
            // Set cookie with manual selection
            cookie := &http.Cookie{
                Name:   "lang",
                Value:  manualLang,
                Path:   "/",
                MaxAge: 86400 * 365, // 1 year for manual selections
            }

            geolocation.SetCookie(w, "lang", manualLang, cookie)
            fmt.Fprintf(w, "✅ Language manually set to: %s\n", manualLang)
            return
        } else {
            fmt.Fprintf(w, "❌ Unsupported language: %s\n", manualLang)
        }
    }

    // Fall back to automatic negotiation
    location := geolocation.FromRequest(r)
    config := &geolocation.Config{DefaultLanguage: "en"}
    availableLanguages := []string{"en", "fr", "de", "es", "ja", "zh"}

    bestLanguage := geolocation.GetLanguageForCountry(r, config, location.Country, availableLanguages)
    fmt.Fprintf(w, "🤖 Auto-detected language: %s\n", bestLanguage)
}

func isValidLanguage(lang string, supported []string) bool {
    for _, s := range supported {
        if lang == s || strings.HasPrefix(lang, s+"-") {
            return true
        }
    }
    return false
}
```

## E-commerce Language Examples

### Product Catalog Localization

Localize product information based on user language and location:

```go
type Product struct {
    ID          int
    Name        map[string]string // language -> name
    Description map[string]string // language -> description
    Price       map[string]float64 // currency -> price
    Available   map[string]bool    // country -> availability
}

func productHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    config := &geolocation.Config{
        DefaultLanguage: "en",
        CountryToLanguageMap: map[string][]string{
            "CA": {"en", "fr"},
            "CH": {"de", "fr", "it"},
        },
    }

    availableLanguages := []string{"en", "fr", "de", "es"}
    language := geolocation.GetLanguageForCountry(r, config, location.Country, availableLanguages)

    // Sample product
    product := Product{
        ID: 123,
        Name: map[string]string{
            "en": "Professional Laptop",
            "fr": "Ordinateur Portable Professionnel",
            "de": "Professioneller Laptop",
            "es": "Portátil Profesional",
        },
        Description: map[string]string{
            "en": "High-performance laptop for professionals",
            "fr": "Ordinateur portable haute performance pour les professionnels",
            "de": "Hochleistungs-Laptop für Profis",
            "es": "Portátil de alto rendimiento para profesionales",
        },
        Price: map[string]float64{
            "USD": 1299.99,
            "EUR": 1199.99,
            "CAD": 1699.99,
            "GBP": 999.99,
        },
        Available: map[string]bool{
            "US": true, "CA": true, "GB": true, "DE": true,
            "FR": true, "ES": true, "IT": false, "JP": false,
        },
    }

    // Get localized product information
    name := getLocalizedText(product.Name, language, "en")
    description := getLocalizedText(product.Description, language, "en")
    currency := getCurrencyForCountry(location.Country)
    price := product.Price[currency]
    available := product.Available[location.Country]

    fmt.Fprintf(w, "🛍️ Product Information\n")
    fmt.Fprintf(w, "Language: %s (for %s user)\n", language, location.Country)
    fmt.Fprintf(w, "Name: %s\n", name)
    fmt.Fprintf(w, "Description: %s\n", description)

    if available {
        fmt.Fprintf(w, "Price: %.2f %s\n", price, currency)
        fmt.Fprintf(w, "✅ Available in %s\n", location.Country)
    } else {
        fmt.Fprintf(w, "❌ Not available in %s\n", location.Country)
    }
}

func getLocalizedText(texts map[string]string, language, fallback string) string {
    // Try exact match first
    if text, exists := texts[language]; exists {
        return text
    }

    // Try language prefix (e.g., "en" for "en-US")
    languagePrefix := strings.Split(language, "-")[0]
    for lang, text := range texts {
        if strings.HasPrefix(lang, languagePrefix) {
            return text
        }
    }

    // Fall back to default
    return texts[fallback]
}

func getCurrencyForCountry(country string) string {
    currencies := map[string]string{
        "US": "USD", "CA": "CAD", "GB": "GBP",
        "DE": "EUR", "FR": "EUR", "ES": "EUR", "IT": "EUR",
        "JP": "JPY", "AU": "AUD", "BR": "BRL",
    }
    if currency, exists := currencies[country]; exists {
        return currency
    }
    return "USD" // Default
}
```

### Checkout Process Localization

Localize checkout messages and validation:

```go
func checkoutHandler(w http.ResponseWriter, r *http.Request) {
    location := geolocation.FromRequest(r)

    config := &geolocation.Config{
        DefaultLanguage: "en",
        CountryToLanguageMap: map[string][]string{
            "CA": {"en", "fr"},
            "CH": {"de", "fr", "it"},
            "BE": {"nl", "fr", "de"},
        },
    }

    availableLanguages := []string{"en", "fr", "de", "nl"}
    language := geolocation.GetLanguageForCountry(r, config, location.Country, availableLanguages)

    // Localized checkout messages
    messages := map[string]map[string]string{
        "checkout_title": {
            "en": "Checkout",
            "fr": "Commande",
            "de": "Kasse",
            "nl": "Afrekenen",
        },
        "shipping_address": {
            "en": "Shipping Address",
            "fr": "Adresse de Livraison",
            "de": "Lieferadresse",
            "nl": "Verzendadres",
        },
        "payment_method": {
            "en": "Payment Method",
            "fr": "Méthode de Paiement",
            "de": "Zahlungsmethode",
            "nl": "Betaalmethode",
        },
        "place_order": {
            "en": "Place Order",
            "fr": "Passer Commande",
            "de": "Bestellung Aufgeben",
            "nl": "Bestelling Plaatsen",
        },
    }

    fmt.Fprintf(w, "🛒 %s\n", getLocalizedMessage(messages["checkout_title"], language))
    fmt.Fprintf(w, "📍 %s\n", getLocalizedMessage(messages["shipping_address"], language))
    fmt.Fprintf(w, "💳 %s\n", getLocalizedMessage(messages["payment_method"], language))
    fmt.Fprintf(w, "✅ %s\n", getLocalizedMessage(messages["place_order"], language))

    // Show available payment methods for country
    paymentMethods := getPaymentMethodsForCountry(location.Country)
    fmt.Fprintf(w, "\nAvailable payment methods in %s:\n", location.Country)
    for _, method := range paymentMethods {
        fmt.Fprintf(w, "- %s\n", method)
    }
}

func getLocalizedMessage(messages map[string]string, language string) string {
    if msg, exists := messages[language]; exists {
        return msg
    }

    // Try language prefix
    languagePrefix := strings.Split(language, "-")[0]
    for lang, msg := range messages {
        if strings.HasPrefix(lang, languagePrefix) {
            return msg
        }
    }

    return messages["en"] // Default to English
}

func getPaymentMethodsForCountry(country string) []string {
    methods := map[string][]string{
        "US": {"Credit Card", "PayPal", "Apple Pay", "Google Pay"},
        "CA": {"Credit Card", "PayPal", "Interac"},
        "GB": {"Credit Card", "PayPal", "Apple Pay", "Google Pay"},
        "DE": {"Credit Card", "PayPal", "SEPA", "Sofort"},
        "FR": {"Credit Card", "PayPal", "SEPA"},
        "NL": {"Credit Card", "PayPal", "iDEAL", "SEPA"},
    }

    if countryMethods, exists := methods[country]; exists {
        return countryMethods
    }

    return []string{"Credit Card", "PayPal"} // Default
}
```

## Testing Language Negotiation

### Simulation with Custom Languages

Test different language scenarios:

```go
func testLanguageNegotiation(t *testing.T) {
    testCases := []struct {
        country          string
        browserLanguages []string
        availableLanguages []string
        expectedLanguage string
        description      string
    }{
        {
            country:          "CA",
            browserLanguages: []string{"fr-CA", "en"},
            availableLanguages: []string{"en", "fr", "es"},
            expectedLanguage: "fr",
            description:      "Canadian user prefers French",
        },
        {
            country:          "CH",
            browserLanguages: []string{"de-CH", "en"},
            availableLanguages: []string{"en", "fr", "it"},
            expectedLanguage: "en",
            description:      "Swiss user, German not available, fallback to English",
        },
        {
            country:          "US",
            browserLanguages: []string{"es-US", "en"},
            availableLanguages: []string{"en", "fr", "de"},
            expectedLanguage: "en",
            description:      "US Spanish speaker, Spanish not available",
        },
    }

    config := &geolocation.Config{
        DefaultLanguage: "en",
        CountryToLanguageMap: map[string][]string{
            "CA": {"en", "fr"},
            "CH": {"de", "fr", "it"},
        },
    }

    for _, tc := range testCases {
        t.Run(tc.description, func(t *testing.T) {
            // Create simulated request with custom languages
            options := &geolocation.SimulationOptions{
                Languages: tc.browserLanguages,
            }

            req := geolocation.Simulate(tc.country, options)

            // Test language negotiation
            result := geolocation.GetLanguageForCountry(req, config, tc.country, tc.availableLanguages)

            if result != tc.expectedLanguage {
                t.Errorf("Expected %s, got %s for case: %s",
                    tc.expectedLanguage, result, tc.description)
            }
        })
    }
}
```

## Performance Considerations

### Caching Language Decisions

Cache language negotiation results for better performance:

```go
type LanguageCache struct {
    cache map[string]string
    mutex sync.RWMutex
}

func NewLanguageCache() *LanguageCache {
    return &LanguageCache{
        cache: make(map[string]string),
    }
}

func (lc *LanguageCache) GetLanguage(country, browserLang string, available []string) string {
    key := fmt.Sprintf("%s:%s:%s", country, browserLang, strings.Join(available, ","))

    lc.mutex.RLock()
    if cached, exists := lc.cache[key]; exists {
        lc.mutex.RUnlock()
        return cached
    }
    lc.mutex.RUnlock()

    // Perform language negotiation
    // (implementation would call geolocation.GetLanguageForCountry)
    result := performLanguageNegotiation(country, browserLang, available)

    lc.mutex.Lock()
    lc.cache[key] = result
    lc.mutex.Unlock()

    return result
}

func performLanguageNegotiation(country, browserLang string, available []string) string {
    // Your language negotiation logic here
    return "en" // Simplified for example
}
```

## Best Practices

1. **Always Provide Fallbacks**: Ensure your app works even if no language matches
2. **Test Multi-language Countries**: Pay special attention to CA, CH, BE, IN, etc.
3. **Respect User Choices**: Allow manual language override
4. **Cache Results**: Cache language decisions for performance
5. **Validate Input**: Always validate language codes against supported languages
6. **Consider Regional Variants**: Handle en-US vs en-GB appropriately
7. **Test Edge Cases**: Test with unusual Accept-Language headers

## Next Steps

- [Client Detection](client-detection) - Browser, OS, and device detection
- [Production Setup](production) - Deploying with real data
- [API Reference](api-reference) - Complete function documentation
- [Configuration Reference](config-reference) - All configuration options
