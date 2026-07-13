# Apify CLI — Federal Register Scraper

Run the hosted **[Federal Register Scraper](https://apify.com/logiover/federal-register-scraper)** from your terminal with the Apify CLI. These are **client-side** commands that call the Actor on the Apify platform.

## Install & log in

```bash
npm i -g apify-cli
apify login   # paste your Apify API token from https://console.apify.com/account/integrations
```

## Run with defaults

The most recent Federal Register documents:

```bash
apify call logiover/federal-register-scraper
```

## Run with an input file

Create `input.json`:

```json
{
  "query": "clean air",
  "agencies": ["environmental-protection-agency"],
  "types": ["RULE", "PRORULE"],
  "dateFrom": "2024-01-01",
  "dateTo": "2024-12-31",
  "maxResults": 500
}
```

Then:

```bash
apify call logiover/federal-register-scraper --input-file=input.json
```

## AI-policy scan, inline JSON

```bash
apify call logiover/federal-register-scraper \
  --input='{"query":"artificial intelligence","maxResults":1000}'
```

## Download the dataset

```bash
# JSON
apify datasets get-items <DATASET_ID> --format=json > federal-register.json

# CSV
apify datasets get-items <DATASET_ID> --format=csv > federal-register.csv
```

## Notes

- Every field is optional. Empty input returns the most recent documents.
- Filters stack: combine `query` with `agencies`, `types` and a `dateFrom`/`dateTo` window.
- `maxResults` ranges 1–10,000; the Actor paginates automatically.
- Full field reference: see the [main README](../README.md).
