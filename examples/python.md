# Public Tenders Scraper — Python (apify-client) usage

Call the hosted [Public Tenders Scraper](https://apify.com/logiover/global-public-tenders-scraper) from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). The Actor runs on Apify; your script triggers it and reads the dataset.

## Install

```bash
pip install apify-client
```

## Daily IT-services watch across the EU + UK

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/global-public-tenders-scraper").call(run_input={
    "sources": ["ted_eu", "uk_fts"],
    "keywords": ["software", "cloud", "cybersecurity"],
    "tedCpvCodes": ["72"],
    "maxResultsPerSource": 500,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Fetched {len(items)} tender notices")

for t in items[:5]:
    print(t["source"], t["buyerCountry"], t["title"], t.get("estimatedValueAmount"), t.get("estimatedValueCurrency"))
```

## US federal IT opportunities + EU IT tenders

```python
run = client.actor("logiover/global-public-tenders-scraper").call(run_input={
    "sources": ["sam_gov", "ted_eu"],
    "samGovApiKey": "YOUR_FREE_KEY",
    "samGovNaicsCodes": ["541511", "541512", "541519"],
    "tedCpvCodes": ["72"],
})

for t in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(t["source"], t["title"], t.get("deadlineDate"))
```

## Load into pandas and build a bid pipeline

```python
import pandas as pd

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)

pipeline = df[["source", "title", "buyerCountry", "estimatedValueAmount", "deadlineDate", "noticeUrl"]]
pipeline = pipeline.sort_values("deadlineDate")
print(pipeline.head())
pipeline.to_csv("tender_pipeline.csv", index=False)
```

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/global-public-tenders-scraper
