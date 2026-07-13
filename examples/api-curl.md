# Public Tenders Scraper — REST API & curl usage

Call the hosted [Public Tenders Scraper](https://apify.com/logiover/global-public-tenders-scraper) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with the token from your [Apify account](https://console.apify.com/account/integrations).

## Run and get dataset items in one request (synchronous)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~global-public-tenders-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "sources": ["ted_eu", "uk_fts"],
    "keywords": ["software", "cloud", "cybersecurity"],
    "tedCpvCodes": ["72"],
    "maxResultsPerSource": 500
  }'
```

## Construction tenders in DE/FR/IT as CSV

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~global-public-tenders-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "sources": ["ted_eu"], "tedCountries": ["DEU", "FRA", "ITA"], "tedCpvCodes": ["45"], "tedContractNature": ["works"], "maxResultsPerSource": 2000 }' \
  -o construction-tenders.csv
```

## Start an async run (large backfills)

```bash
# 1. Start the run
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~global-public-tenders-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "sources": ["ted_eu"], "publishedFrom": "2026-01-01", "publishedTo": "2026-06-30", "maxResultsPerSource": 0 }'
# → note "id" and "defaultDatasetId"
```

```bash
# 2. Poll run status
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

```bash
# 3. Fetch items once SUCCEEDED
curl "https://api.apify.com/v2/datasets/DEFAULT_DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
```

## Export formats

Add `&format=` to any dataset request: `json`, `csv`, `xlsx`, `xml`, `jsonl`.

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/global-public-tenders-scraper
