# Public Tenders Scraper — Apify CLI usage

Run the hosted [Public Tenders Scraper](https://apify.com/logiover/global-public-tenders-scraper) from your terminal with the Apify CLI. These commands call the Actor on the Apify platform.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Default run (EU TED + UK Find-a-Tender, last 7 days)

```bash
apify call logiover/global-public-tenders-scraper
```

## Daily IT-services watch across the EU + UK

```bash
apify call logiover/global-public-tenders-scraper --input '{
  "sources": ["ted_eu", "uk_fts"],
  "keywords": ["software", "cloud", "cybersecurity"],
  "tedCpvCodes": ["72"],
  "publishedFrom": "2026-07-01",
  "publishedTo": "2026-07-06",
  "maxResultsPerSource": 500
}'
```

## Construction tenders in Germany, France & Italy

```bash
apify call logiover/global-public-tenders-scraper --input '{
  "sources": ["ted_eu"],
  "tedCountries": ["DEU", "FRA", "ITA"],
  "tedCpvCodes": ["45"],
  "tedContractNature": ["works"],
  "maxResultsPerSource": 2000
}'
```

## US federal IT opportunities + EU IT tenders

```bash
apify call logiover/global-public-tenders-scraper --input '{
  "sources": ["sam_gov", "ted_eu"],
  "samGovApiKey": "YOUR_FREE_KEY",
  "samGovNaicsCodes": ["541511", "541512", "541519"],
  "samGovNoticeTypes": ["o", "k", "r"],
  "tedCpvCodes": ["72"]
}'
```

## Download the results

```bash
apify datasets get-items --format csv  > tenders.csv
apify datasets get-items --format json > tenders.json
```

## Tips

- CPV prefix match (`72` = all IT, `45` = all construction) works for TED and UK.
- SAM.gov requires a free personal API key; the Actor skips it gracefully if none is supplied.
- Set `maxResultsPerSource: 0` to auto-paginate a source to exhaustion; schedule the Actor for a rolling tender feed.

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/global-public-tenders-scraper
