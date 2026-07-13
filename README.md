# Public Tenders Scraper — Government Procurement, RFP & Bid Data (EU TED, UK FTS, US SAM.gov)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/global-public-tenders-scraper)
[![No proxy](https://img.shields.io/badge/No%20proxy-needed-2ea44f)](https://apify.com/logiover/global-public-tenders-scraper)
[![3 sources](https://img.shields.io/badge/3%20sources-1%20schema-7c3aed)](https://apify.com/logiover/global-public-tenders-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/global-public-tenders-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/global-public-tenders-scraper)

### ▶️ [**Run Public Tenders Scraper on Apify**](https://apify.com/logiover/global-public-tenders-scraper)

Aggregate live **government tenders, RFPs and public procurement notices** from **EU TED, UK Find-a-Tender and US SAM.gov** into one normalized feed. This **bid-intelligence scraper** turns three official open procurement sources into a single, clean dataset of contract opportunities — **same field names, same date format across all sources** — that you can filter, dedupe and ship straight to a CRM or BI tool.

Built on official open procurement APIs: **no proxy, no anti-bot fight, no scraping fragility**. It's the unofficial **TED EU / SAM.gov API alternative** for bid teams, RFP agencies and procurement-intelligence products — merge and dedupe cross-border contracts (EU 27 states + EEA, UK, US) without wiring up three separate integrations. Thousands of notices per run, filterable by keyword, country, CPV / NAICS code, contract nature, value and deadline, exportable to JSON, CSV or Excel.

> This is the documentation & usage guide. The scraper itself runs on the Apify platform — click the badge above to run it.

---

## 🌍 What you get / Output fields

Every notice — from all three sources — is normalized into the **same schema**:

| Field | Description |
|-------|-------------|
| `source` | Origin portal: `ted_eu`, `uk_fts` or `sam_gov` |
| `noticeId` | Source-native notice / publication identifier |
| `noticeType` | Notice type or status from the source |
| `noticeSubtype` | Notice subtype / procurement method |
| `title` | Tender title in the preferred language |
| `titleAllLanguages` | TED multilingual title object, when available |
| `description` | Tender description in the preferred language |
| `buyerName` | Contracting authority / buyer name |
| `buyerCountry` | Buyer country code |
| `buyerCity` | Buyer city / locality |
| `buyerEmail` | Buyer contact email, when published |
| `placeOfPerformance` | Place(s) where the contract is performed |
| `procurementType` | `works`, `supplies` or `services` |
| `procedureType` | Procurement procedure / set-aside detail |
| `cpvCodes` | Common Procurement Vocabulary codes (EU / UK) |
| `naicsCodes` | NAICS industry codes (US SAM.gov) |
| `estimatedValueAmount` | Estimated / awarded contract value |
| `estimatedValueCurrency` | Currency of the estimated value |
| `publishedDate` | Publication date (ISO 8601) |
| `deadlineDate` | Tender submission deadline (ISO 8601) |
| `lastUpdated` | Last update timestamp from the source |
| `noticeUrl` | Link to the full notice on the source portal |
| `documentUrls` | Tender document URLs, when available |
| `language` | Language of the normalized title / description |
| `ocidGlobalId` | Open Contracting ID (UK OCDS) |
| `setAside` | SME / set-aside flag, when available |
| `responseUrl` | URL to respond / submit a bid |
| `scrapedAt` | UTC scrape timestamp (ISO 8601) |

The **Output** tab ships a ready-made **Overview** table (source, title, buyer, country, type, value, published, deadline, URL).

### Source coverage

| Source | What you get | Coverage |
|--------|--------------|----------|
| **EU TED** (`ted_eu`) | Every EU Official Journal procurement notice — open calls, award notices, prior information, modifications | 27 EU states + Norway + Switzerland · ~3M notices/yr |
| **UK Find-a-Tender** (`uk_fts`) | UK central + local government contracts above WTO GPA thresholds, in OCDS format | England, Wales, Scotland, NI · ~80k notices/yr |
| **US SAM.gov** (`sam_gov`) | Federal contract opportunities, sources-sought, presolicitations, awards, special notices | US federal government · ~30k active opportunities |

## 💡 Use cases

- **Bid management & capture teams** — a daily digest of every relevant tender in your verticals and countries, straight to Slack or a CRM.
- **Government-contractor lead generation** — feed every open notice into HubSpot with a deadline countdown and buyer contact.
- **Procurement-intelligence SaaS** — bulk-backfill historical contracts to seed search and analytics.
- **Defense / IT consulting** — track CPV `72*` (IT) across the EU + UK plus NAICS `541511` / `541512` in the US, in one dataset.
- **Press, policy & transparency research** — TED carries every above-threshold public-sector contract in the EU.
- **Cross-border market entry** — compare public-sector demand for your services across the EU, UK and US at once.

## 🚀 Quick start (4 ways)

### 1. Apify Console (no code)
Open the Actor, click **Try for free**, and hit **Start** with the default input (EU TED + UK Find-a-Tender, last 7 days). Add keywords, CPV codes and countries to target.
▶️ **[Run it in Console](https://apify.com/logiover/global-public-tenders-scraper)**

### 2. Apify CLI
```bash
npm install -g apify-cli
apify login
apify call logiover/global-public-tenders-scraper --input '{
  "sources": ["ted_eu", "uk_fts"],
  "keywords": ["software", "cloud", "cybersecurity"],
  "tedCpvCodes": ["72"],
  "maxResultsPerSource": 500
}'
```

### 3. API / curl
```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~global-public-tenders-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "sources": ["ted_eu"], "tedCountries": ["DEU", "FRA", "ITA"], "tedCpvCodes": ["45"], "tedContractNature": ["works"], "maxResultsPerSource": 2000 }'
```

### 4. JavaScript & Python
See [`examples/javascript.md`](examples/javascript.md) and [`examples/python.md`](examples/python.md). More recipes: [`examples/cli.md`](examples/cli.md) · [`examples/api-curl.md`](examples/api-curl.md).

## 📥 Input

Everything is optional except your choice of `sources`. An empty filter set returns all notices in the default 7-day window.

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| `sources` | array | Portals to query: `ted_eu`, `uk_fts`, `sam_gov`. | `["ted_eu","uk_fts"]` |
| `keywords` | array | Free-text terms matched against title + description per source. | `[]` |
| `publishedFrom` / `publishedTo` | string | Publication date window (`YYYY-MM-DD`). | last 7 days / today |
| `tedCountries` | array | ISO **alpha-3** TED buyer-country codes (`DEU`, `FRA`, `ITA`…). | `[]` |
| `tedCpvCodes` | array | CPV codes — prefix match (`72` = all IT, `45` = all construction). | `[]` |
| `tedContractNature` | array | `works` / `supplies` / `services`. | `[]` |
| `tedNoticeTypes` | array | TED notice-type codes (`cn-standard`, `can-standard`, `pin-only`…). | `[]` |
| `samGovApiKey` | string | **Required for SAM.gov.** Free personal key from sam.gov. Stored as a secret. | `""` |
| `samGovNaicsCodes` | array | NAICS industry codes for SAM.gov (`541511`, `541512`…). | `[]` |
| `samGovNoticeTypes` | array | SAM.gov notice types (`p`, `o`, `k`, `r`, `a`, `s`, `i`, `g`). | `[]` |
| `ukKeywords` | string | Single-keyword override for UK Find-a-Tender. | `""` |
| `maxResultsPerSource` | integer | Cap per source. `0` = unlimited (auto-paginates). | `1000` |
| `language` | string | TED preferred language for `title` / `description` (English, French, German…). | `eng` |

### Example inputs

```json
{ "sources": ["ted_eu", "uk_fts"], "keywords": ["software", "cloud"], "tedCpvCodes": ["72"], "publishedFrom": "2026-07-01", "maxResultsPerSource": 500 }
```
```json
{ "sources": ["ted_eu"], "tedCountries": ["DEU", "FRA", "ITA"], "tedCpvCodes": ["45"], "tedContractNature": ["works"], "maxResultsPerSource": 2000 }
```
```json
{ "sources": ["sam_gov", "ted_eu"], "samGovApiKey": "YOUR_FREE_KEY", "samGovNaicsCodes": ["541511", "541512"], "tedCpvCodes": ["72"] }
```

## 📤 Output — sample record

```json
{
  "source": "ted_eu",
  "noticeId": "00423156-2026",
  "noticeType": "cn-standard",
  "title": "Provision of cloud infrastructure and managed services",
  "description": "Framework agreement for the supply of public-cloud capacity and managed operations…",
  "buyerName": "Bundesministerium für Digitales",
  "buyerCountry": "DEU",
  "buyerCity": "Berlin",
  "procurementType": "services",
  "cpvCodes": ["72000000", "72300000"],
  "estimatedValueAmount": "4500000",
  "estimatedValueCurrency": "EUR",
  "publishedDate": "2026-07-04T17:00:00Z",
  "deadlineDate": "2026-08-15T12:00:00Z",
  "noticeUrl": "https://ted.europa.eu/en/notice/-/detail/00423156-2026",
  "documentUrls": ["https://ted.europa.eu/.../notice.pdf"],
  "scrapedAt": "2026-07-06T12:00:00.000Z"
}
```

## 🔌 Integrations & automation

- **Schedules** — run daily or hourly for an always-fresh tender feed.
- **Webhooks** — POST new notices to your endpoint to trigger a bid-management pipeline with deadline countdowns.
- **Google Sheets / Airtable / S3** — sync results to a spreadsheet, warehouse or storage bucket.
- **Zapier / Make / n8n / Pipedream** — route new tenders into Slack, HubSpot or a CRM without code.

## 📦 Export formats

Download from the run page or the Apify API as **CSV, JSON, JSONL, Excel (XLSX) or XML** — all formats are available on every run.

## ❓ FAQ

### How fresh is the data?
All three sources are near-real-time. TED publishes new notices every working day; UK Find-a-Tender and SAM.gov update continuously throughout the day.

### Do I need an API key or proxy?
No proxy. TED and UK Find-a-Tender need no key. SAM.gov requires a **free** personal API key from sam.gov — the Actor skips SAM.gov gracefully if none is supplied.

### Is this a TED EU / SAM.gov API alternative?
Yes. It wraps the official EU TED, UK Find-a-Tender and US SAM.gov open APIs and returns a single ready-to-use dataset, so you skip building and maintaining three separate integrations.

### Can I combine EU, UK and US government contracts in one dataset?
Yes. All three portals are normalized into the same schema and field names, so TED, UK Find-a-Tender and SAM.gov notices merge and dedupe into a single dataset.

### How do I track government IT tenders across the EU and UK?
Select the `ted_eu` and `uk_fts` sources, add IT keywords and CPV code `72`, and the Actor returns every matching contract notice in one normalized, exportable feed.

### Can I get the full XML / PDF of a tender?
Yes. `documentUrls` exposes every linked document, and for TED the payload links PDF / HTML / XML in every EU language.

### How much data can I get?
You can save thousands of notices per run. Set `maxResultsPerSource: 0` to auto-paginate a source to exhaustion, or cap it to keep run cost predictable.

### How do I export SAM.gov or TED tenders to CSV / JSON?
Run the Actor, then download the dataset as CSV, JSON or Excel from the run page or the Apify API. Every record uses the same field names across all three sources.

### How do I filter tenders by industry?
Use CPV prefix match (`72` = all IT, `45` = all construction) for TED / UK, and NAICS codes (`541511`, `541512`…) for SAM.gov.

### Is it legal to scrape public tenders?
The Actor only reads official open government procurement APIs that publish this data for public re-use. You are responsible for complying with each portal's terms and applicable law.

## 🔗 Related actors by logiover

- **[GLEIF LEI Scraper](https://apify.com/logiover/gleif-lei-scraper)** — Legal Entity Identifiers, legal names and registration data worldwide, to enrich buyer/supplier records.
- **[Comtrade Trade Data Scraper](https://apify.com/logiover/comtrade-trade-data-scraper)** — UN Comtrade import/export trade statistics.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — no scraper source code lives in this repository. The Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/global-public-tenders-scraper

Licensed under the [MIT License](LICENSE) · © 2026 logiover
