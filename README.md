# Wallapop Scraper

Extract second-hand listings from [Wallapop](https://wallapop.com) with prices, images, location and seller details. Search cars by make, model, year and fuel, limit results to a radius, and track new and changed listings across runs.

**[Wallapop Scraper on Apify →](https://apify.com/blackfalcondata/wallapop-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by country, category, posted within, and more.

**Detail enrichment** — Fetch full descriptions, structured metadata for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Optionally include unchanged and expired listings as well as new and changed ones. Skip listings that are posted again under a new ID.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Limit the description length per listing to reduce output size.

**Result cap** — Choose how many listings to return (up to 10,000).

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare listings across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from Wallapop on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from Wallapop.

**Change monitoring**
Use incremental mode to monitor new and changed listings across scheduled runs.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": [
    "iphone"
  ],
  "country": "ES",
  "maxResults": 20
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | array | — | What to search for, e.g. "iphone 14" or "bmw serie 3". Add several terms to run them all. Leave empty to browse a whole category instead. |
| `location` | array | `[]` | City or area to center the search on (e.g. "Madrid", "Lugo"), or coordinates as "latitude,longitude". Pair with Search Radius to cap distance. A place name that cannot be recognized stops the run with an error instead of searching the whole country — for a village or exact spot, use coordinates or the Latitude/Longitude inputs. |
| `country` | enum | `"ES"` | Which Wallapop market to search. |
| `maxResults` | integer | `100` | Maximum total listings to return across all searches. |
| `startUrls` | array | `[]` | Paste one or more Wallapop URLs from the address bar. A search URL becomes its own search; a single listing URL (/item/...) is fetched directly; a seller profile URL (/user/...) lists every active listing from that seller. Results are merged and de-duplicated. Replaces the Search/Category/Location fields above. |
| `category` | enum | `""` | Restrict results to one category. Pick "Cars" to unlock the car-specific filters below. Combine with a search term, or use a category alone to browse. |
| `watchSellerIds` | array | `[]` | Track specific sellers: paste one or more seller IDs to list every active listing from each. Use the `sellerId` value from this scraper's own output (run a search first, copy the IDs you want). Replaces the Search/Category/Location fields above; pairs well with Incremental Mode. |
| `radiusKm` | integer | — | Only return listings within this many kilometers of the location center. Leave empty for no radius limit. |
| `sortBy` | enum | `"most_relevance"` | Result ordering. |
| `postedWithin` | enum | `"all"` | Only keep listings posted within this window. Leave on "Any time" for all ages. |
| `minPrice` | integer | — | Only listings at or above this amount (market currency). |
| `maxPrice` | integer | — | Only listings at or below this amount (market currency). |
| `sellerType` | enum | `""` | Filter by who is selling — private vs. professional. Leave empty for both. |
| `condition` | enum | `""` | Filter non-car listings by item condition. Leave empty for any condition. (Does not apply to the cars category.) |
| `carBrand` | string | — | Car make, e.g. "BMW", "Audi", "Volkswagen". Cars category only. |
| `carModel` | string | — | Car model, e.g. "Serie 3", "A4", "Golf". Works best together with Make. |
| `minYear` | integer | — | Oldest registration year to include. |
| `maxYear` | integer | — | Newest registration year to include. |
| `minKm` | integer | — | Lowest mileage to include. |
| `maxKm` | integer | — | Highest mileage to include. |
| `minHorsePower` | integer | — | Lowest engine power (HP) to include. |
| `maxHorsePower` | integer | — | Highest engine power (HP) to include. |
| `minSeats` | integer | — | Minimum number of seats. |
| `maxSeats` | integer | — | Maximum number of seats. |
| `minDoors` | integer | — | Minimum number of doors. |
| `maxDoors` | integer | — | Maximum number of doors. |
| `carFuel` | enum | — | Engine / fuel type. |
| `carGearbox` | enum | — | Transmission type. |
| `carBodyType` | enum | — | Vehicle body style. |
| `carColor` | enum | — | Exterior color. |
| `carHasWarranty` | boolean | `false` | Only show cars that are offered with a warranty. |
| `lat` | number | — | Exact search centre latitude — works for any village or spot, not just known cities. Pair with Longitude. Ignored when Location or City Name is set. |
| `lon` | number | — | Exact search centre longitude. Pair with Latitude. |
| `includeDetails` | boolean | `true` | Open each listing to add description, engagement counts (views, favorites, chats) and full car specs (gearbox, body type, doors, seats, eco label). Slightly slower but far richer. |
| `includeSellerProfile` | boolean | `false` | Add seller details: private vs professional, ratings, verifications, and — for professional shops — address, phone, website and opening hours. Ideal for lead generation. |
| `descriptionMaxLength` | integer | `0` | Truncate each description to this many characters. 0 = no truncation. |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string and empty-array fields from each record before output. Smaller payloads for AI agents and dashboards. |
| `compact` | boolean | `false` | Return only core fields (id, title, price, location, URL, seller type, timestamps). Best for AI-agent / MCP workflows. |
| `incrementalMode` | boolean | `false` | Compare against the previous run and classify each listing as NEW, UPDATED, UNCHANGED or EXPIRED. State Key is optional — it defaults to a stable key derived from your search inputs so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search. Leave empty to auto-generate from your search inputs. |
| `emitUnchanged` | boolean | `false` | When Incremental Mode is on, also output listings that did not change since the last run (by default only NEW / UPDATED are emitted). |
| `emitExpired` | boolean | `false` | When Incremental Mode is on, also output listings that disappeared since the last run, marked as EXPIRED. |
| `skipReposts` | boolean | `false` | When Incremental Mode is on, skip listings whose content matches an expired listing from a prior run (cross-run duplicate detection). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED listings. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "34661234567"). Recipient must have messaged your business number within the last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

The full schema lists 94 fields. Output depends on your settings and the data available for each listing.

- `listingId`
- `itemId`
- `title`
- `description`
- `categoryId`
- `category`
- `subcategory`
- `categoryPath`
- `price`
- `priceText`
- `currency`
- `url`
- `portalUrl`
- `webSlug`
- `imageUrl`
- `imageUrls`
- `imageCount`
- `city`
- `region`
- `postalCode`
- `countryCode`
- `latitude`
- `longitude`
- `distanceKm`
- `reserved`
- `isRefurbished`
- `hasWarranty`
- `isShippable`
- `shippingAllowed`
- `isBumped`
- `isTopProfileSeller`
- `createdAt`
- `modifiedAt`
- `publishedAge`
- `views`
- `favoritesCount`
- `conversations`
- `attributes`
- `condition`
- `carBrand`
- `carModel`
- `carYear`
- `carVersion`
- `carKm`
- `carFuel`
- `carHorsePower`
- `carGearbox`
- `carBodyType`
- `carDoors`
- `carSeats`
- `carEcoLabel`
- `sellerId`
- `sellerName`
- `sellerType`
- `sellerIsShop`
- `sellerIsVerified`
- `sellerRegisteredAt`
- `sellerUrl`
- `sellerResponseRate`
- `sellerRatingAverage`
- `sellerScore`
- `sellerEmailVerified`
- `sellerPhoneVerified`
- `sellerKycVerified`
- `shopAddress`
- `shopPhone`
- `shopWebsite`
- `shopOpeningHours`
- `shopDescription`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`
- `carPowerKw`
- `carWarrantyMonths`
- `carFinancedPrice`
- `sellerLegalName`
- `sellerEmail`
- `sellerRegistrationNumber`
- `sellerCommercialRegistry`
- `sellerSelfCertification`
- `previousPrice`
- `discountPercent`
- `extractedUrls`
- `extractedPhones`
- `extractedEmails`
- `firstSeenAt`
- `lastSeenAt`

---

## Sample output

One object per listing. Example record:

```json
{
  "listingId": "a8520679841ec171968be5cd025fef5c308df8f34998dbaf2d2af5f563634935",
  "itemId": "e65qk8ex5p6o",
  "title": "Audi A3 35 TFSI SPORTBACK S-LINE",
  "description": "Audi A3 35 TFSI de 150 cv, con pack S-line, del año 2019 en color blanco con 128.000 km completamente impecable en estado de re-estreno. \nEquipado con multitud de extras entre los …",
  "categoryId": 100,
  "category": "Coches",
  "subcategory": null,
  "categoryPath": "Coches",
  "price": 17900,
  "priceText": "17.900 €",
  "currency": "EUR",
  "url": "https://es.wallapop.com/item/audi-a3-35-tfsi-sportback-s-line-1275843824"
}
```

*Truncated — this record has 79 fields. See Output fields for the complete list.*

**[Try Wallapop Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/wallapop-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.00022 |

See the [actor on Apify](https://apify.com/blackfalcondata/wallapop-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape Wallapop?**
Use this actor on Apify to extract structured data from wallapop.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get Wallapop data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape Wallapop?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check Wallapop's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be included too.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [DBA Listings Scraper](https://apify.com/blackfalcondata/dba-listings-scraper?fpr=1h3gvi) — Denmark's largest classifieds marketplace
- [FINN.no Torget Scraper](https://apify.com/blackfalcondata/finn-torget-scraper?fpr=1h3gvi) — Norway's largest classifieds marketplace
- [Facebook Marketplace Scraper](https://apify.com/blackfalcondata/facebook-marketplace-scraper?fpr=1h3gvi) — Facebook Marketplace listings by keyword, category and location

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Wallapop Scraper](https://apify.com/blackfalcondata/wallapop-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026-12*
