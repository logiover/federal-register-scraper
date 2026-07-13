# REST API / curl — Federal Register Scraper

Call the hosted **[Federal Register Scraper](https://apify.com/logiover/federal-register-scraper)** over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from the [Apify Console](https://console.apify.com/account/integrations).

## Run synchronously and get dataset items

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~federal-register-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "artificial intelligence",
    "maxResults": 500
  }'
```

## Get CSV directly

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~federal-register-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{"agencies":["environmental-protection-agency"],"types":["RULE"],"dateFrom":"2024-10-01","maxResults":500}' \
  -o federal-register.csv
```

## Start a run asynchronously (agency-wide export)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~federal-register-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agencies":["securities-and-exchange-commission"],"dateFrom":"2024-01-01","maxResults":2000}'
```

The response contains the run `id` and `defaultDatasetId`.

## Fetch dataset items later

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
```

## Notes

- Every field is optional. Empty input returns the most recent documents.
- Filters stack: `query` + `agencies` + `types` + `dateFrom`/`dateTo`.
- For large agency-wide exports, prefer starting a run and fetching the dataset afterwards over `run-sync`.
- Full field reference: see the [main README](../README.md).
