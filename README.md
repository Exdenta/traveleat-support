# Travel Eat — Support

**Website: [traveleat.app](https://traveleat.app)**

Travel Eat is a mobile app for travellers who want to know what they are
eating. Photograph a restaurant menu and get every dish back translated,
with its ingredients, EU-14 allergens, dietary type (vegan / vegetarian /
pescetarian) and a photo of what it actually looks like.

> Formerly released as *Nomads Eat*. Same app, same account — new name.

- **App Store**: [Travel Eat — Menu Scanner](https://apps.apple.com/us/app/nomads-eat-menu-scanner/id6504732837)
- **Website**: [traveleat.app](https://traveleat.app)

![Travel Eat app: scan a menu, then see analyzed dishes with photos, ingredients, dietary filters, allergens and nearby restaurants](./docs/assets/app-showcase.jpg)

---

## Support

-   **Email**: [support@traveleat.app](mailto:support@traveleat.app)
    (the legacy address [nomads.eat@gmail.com](mailto:nomads.eat@gmail.com) still works)
-   **[Frequently Asked Questions](./docs/faq.md)**
-   [Report a Bug](https://github.com/exdenta/traveleat-support/issues/new?assignees=&labels=bug&template=bug_report.md&title=)
-   [Request a Feature](https://github.com/exdenta/traveleat-support/issues/new?assignees=&labels=enhancement&template=feature_request.md&title=)
-   [**Privacy Policy**](./docs/PRIVACY_POLICY.md)

---

## Features

-   Menu recognition from a photo — dishes, categories and prices
-   Translation of dish names, with the original name always shown underneath
-   Atomic ingredient breakdown per dish
-   **EU-14 allergen labels** with confidence, per ingredient
-   Dietary filtering — vegan, vegetarian, pescetarian
-   Nutrition estimates (serving size, calories, protein, fat, carbs)
-   Origin story and cultural context for each dish
-   Real dish photos matched to menu items

---

## Built on our Apify actors

The menu pipeline behind Travel Eat is published as public
[Apify](https://apify.com) actors — the same production code the app runs
on, available as an API you can call yourself. Each family comes in a
**managed** flavour (no API keys, AI cost included in the price) and a
**BYO-keys** flavour (bring your own Gemini key, lower price).

### 🗺️ Google Maps Menu Scraper — place → structured menu

Give it a Google Maps place URL, place ID or plain place name and get the
restaurant's menu back as structured data. It collects the **Menu** photos
guests and owners uploaded to the place (falling back to the venue's own
website, PDF menus included) and AI-parses them into one record per dish:
translated name, original name, category, price, atomic ingredients with
EU-14 allergens and confidence, dietary type, nutrition estimates and origin
story. Generic Maps scrapers give you reviews and opening hours — this one
answers what you can actually eat there.

| Actor | Keys | Notes |
|---|---|---|
| [Google Maps Menu Scraper — Allergens, Nutrition, No API Key](https://apify.com/nomad-agent/google-maps-menu-scraper-managed) | none needed | AI + photo fetching included; empty runs never billed; first run free up to 10 dishes |
| [Google Maps Menu Scraper — Place to Structured Menu API](https://apify.com/nomad-agent/google-maps-menu-scraper) | your Gemini key | Same scraper, same output, a fraction of the per-dish price |

### 📄 AI Menu Parser — menu photos → structured dishes

Already have menu photos? Skip the browser. Send image URLs, get the menu
back as JSON — one record per dish, with the same rich fields: translated
and original name, category, price, atomic ingredients (composite
preparations like pesto or hummus are decomposed) with EU-14 allergens and
confidence, dietary type with an explanation, nutrition estimates, origin
story and `isAlcoholic` for beverages. 15 output languages. Unreadable
items are skipped rather than guessed.

| Actor | Keys | Pricing |
|---|---|---|
| [AI Restaurant Menu Parser — Dishes & Allergens, No API Key](https://apify.com/nomad-agent/ai-menu-parser-managed) | none needed | Per dish, AI cost included |
| [AI Menu Parser — Flat Price per Menu, No API Key](https://apify.com/nomad-agent/ai-menu-parser-flat) | none needed | One flat price per menu, charged only on success — a 12-dish café card and a 60-dish board cost the same |
| [AI Restaurant Menu Parser — Dishes, Prices & Allergens](https://apify.com/nomad-agent/ai-menu-parser) | your Gemini key | Per dish, lower price — you control AI cost and quota |

### 📸 Dish Photo Matcher — food photos → menu items

A menu without photos converts poorly; guest photos without labels are just
noise. This one joins the two with AI vision: feed it your menu plus photo
URLs — or a Google Maps place whose "Food & drink" guest photos are fetched
for you — and get `{photoUrl, dishName, matched}` back, one row per photo.
Names that aren't on your menu are filtered out automatically, so
`dishName: null` is a real answer, not a hallucination.

| Actor | Keys | Notes |
|---|---|---|
| [Dish Photo Matcher — Google Maps Food Photos to Menu Items](https://apify.com/nomad-agent/dish-photo-matcher-managed) | none needed | Photo fetching + AI vision included in the per-photo price |
| [Restaurant Dish Photo Matcher — Photos to Menu Items](https://apify.com/nomad-agent/dish-photo-matcher) | your Gemini + Outscraper keys | Same matcher, lower per-photo price |

### Chaining them

```
Google Maps place URL
  └─► Google Maps Menu Scraper ──► structured menu items
                                     │
        Dish Photo Matcher ◄─────────┘  (same placeUrl + those items)
          └─► every dish now has a real guest photo
```

Or start from photos you already have: **AI Menu Parser** → **Dish Photo
Matcher**. All three families share the same dish schema, so they join on
`dishName` with no glue code.

**Who else uses them**: food and dietary apps (allergen-safe discovery at
the dish level, not the venue level), delivery platforms enriching partner
catalogues before onboarding, hospitality teams auditing EU 1169/2011
allergen compliance, and menu-pricing market research.

---

*Thank you for using Travel Eat!*
