# Public Tenders Scraper — JavaScript (apify-client) usage

Call the hosted [Public Tenders Scraper](https://apify.com/logiover/global-public-tenders-scraper) from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). The Actor runs on Apify; your app triggers it and reads the dataset.

## Install

```bash
npm install apify-client
```

## Daily IT-services watch across the EU + UK

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/global-public-tenders-scraper').call({
  sources: ['ted_eu', 'uk_fts'],
  keywords: ['software', 'cloud', 'cybersecurity'],
  tedCpvCodes: ['72'],
  maxResultsPerSource: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Fetched ${items.length} tender notices`);

for (const t of items.slice(0, 5)) {
  console.log(t.source, t.buyerCountry, t.title, `${t.estimatedValueAmount ?? '?'} ${t.estimatedValueCurrency ?? ''}`);
}
```

## Merge EU + US IT tenders and sort by deadline

```javascript
const run = await client.actor('logiover/global-public-tenders-scraper').call({
  sources: ['sam_gov', 'ted_eu'],
  samGovApiKey: 'YOUR_FREE_KEY',
  samGovNaicsCodes: ['541511', '541512'],
  tedCpvCodes: ['72'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const upcoming = items
  .filter((t) => t.deadlineDate)
  .sort((a, b) => new Date(a.deadlineDate) - new Date(b.deadlineDate));

console.log(`Next deadline: ${upcoming[0]?.title} on ${upcoming[0]?.deadlineDate}`);
```

## CommonJS variant

```javascript
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
```

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/global-public-tenders-scraper
