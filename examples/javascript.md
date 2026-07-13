# JavaScript / Node.js — Federal Register Scraper

Call the hosted **[Federal Register Scraper](https://apify.com/logiover/federal-register-scraper)** from Node.js using the official [`apify-client`](https://www.npmjs.com/package/apify-client).

## Install

```bash
npm install apify-client
```

## Run and fetch results

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/federal-register-scraper').call({
    query: 'clean air',
    agencies: ['environmental-protection-agency'],
    types: ['RULE', 'PRORULE'],
    dateFrom: '2024-01-01',
    dateTo: '2024-12-31',
    maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Got ${items.length} documents`);
console.table(items.slice(0, 10));
```

## Proposed rules open for comment

```js
const run = await client.actor('logiover/federal-register-scraper').call({
    query: 'financial services',
    types: ['PRORULE'],
    dateFrom: '2024-01-01',
    maxResults: 200,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const x of items) {
    console.log(x.publicationDate, x.agencies, x.title, '→', x.htmlUrl);
}
```

## Export official citations for a brief

```js
const citations = items
    .filter((x) => x.citation)
    .map((x) => `${x.title} — ${x.citation}`);
console.log(citations.join('\n'));
```

## Notes

- Get your token from the [Apify Console](https://console.apify.com/account/integrations).
- Every field is optional; empty input returns the most recent documents.
- Full field reference: see the [main README](../README.md).
