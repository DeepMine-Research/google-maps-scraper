# Google Maps Scraper

## Switch from Compass in 10 seconds

**From $0.05/1K places, all-in, $0 start, no login. 30x cheaper than the most used Google Maps scraper on Apify.** Change one Actor ID and keep your input:

```diff
- run = client.actor("compass/crawler-google-places").call(run_input=run_input)
+ run = client.actor("deepmine/google-maps-scraper").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/google-maps-scraper -->
| Price per 1,000 places | This Actor | `compass/crawler-google-places` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.07** | $4.00 | 57x |
| Starter | **$0.07** | $3.00 | 42x |
| Scale | **$0.06** | $2.00 | 33x |
| Business | **$0.05** | $1.50 | 30x |
| Start fee | **$0** | $0.00005 per GB of memory | |

USD per 1,000 places, Apify Store list prices checked December 24, 2026. The headline is the smallest gap of the four plans, rounded down. Add-ons of the other Actor are left out. You need an Apify account and token to run it.

**Input mapping:** `searchStringsArray`, `locationQuery`, `maxCrawledPlacesPerSearch`, `startUrls`, `placeIds` and `maxReviews` keep their names. Website emails, phones, social links and every filter are in the price. Not offered: named employee leads and AI competitor analysis.

**Ready to import:** [n8n](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/n8n/google-maps.json), [Make](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/make/google-maps.json) and [MCP](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/mcp/google-maps.json) files for this job, the [switch guide](https://preternix.com/switch/google-maps/) on [preternix.com](https://preternix.com), or [all templates](https://preternix.com/templates/).

Search Google Maps for local businesses and get structured place listings, ratings, coordinates, and contact fields. The Python, Node.js, curl, n8n, and MCP examples call [`deepmine/google-maps-scraper`](https://apify.com/deepmine/google-maps-scraper) on Apify.

**GitHub topics:** `apify` `apify-actor` `web-scraping` `google-maps-scraper` `google-maps-api` `google-places-api` `google-maps-leads` `lead-generation` `local-seo` `mcp` `n8n` `python`

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

### Switch from other Compass Actors in 10 seconds

Change the Actor ID to `deepmine/google-maps-scraper`. The last column says what happens to a saved input.

<!-- price-sync: ignore -->
| You use today | Starter | Business | Cheaper | Your input |
| --- | ---: | ---: | ---: | --- |
| `compass/google-maps-extractor` | $4.00 to **$0.07** | $2.10 to **$0.05** | **42x** | The same search, location and filter names |

USD per 1,000 results, Apify Store list prices checked December 24, 2026. "Cheaper" is the smallest gap over the Free, Starter, Scale and Business plans, rounded down. Start fees and add-ons of the other Actors are left out. Compare a small run with the columns your code reads before you move a schedule.

## Copy-paste quickstart

Each snippet runs [Google Maps Scraper](https://apify.com/deepmine/google-maps-scraper) by its permanent Actor ID, `tCSAxbHnQ5BBxJOFK`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("tCSAxbHnQ5BBxJOFK").call(  # Google Maps Scraper
    run_input={
        "searchStringsArray": ["coffee shops"],
        "locationQuery": "Austin, TX",
        "maxCrawledPlacesPerSearch": 10,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('tCSAxbHnQ5BBxJOFK').call( // Google Maps Scraper
  {
    searchStringsArray: ['coffee shops'],
    locationQuery: 'Austin, TX',
    maxCrawledPlacesPerSearch: 10,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/tCSAxbHnQ5BBxJOFK/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchStringsArray":["coffee shops"],"locationQuery":"Austin, TX","maxCrawledPlacesPerSearch":10}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/tCSAxbHnQ5BBxJOFK/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"searchStringsArray\":[\"coffee shops\"],\"locationQuery\":\"Austin, TX\",\"maxCrawledPlacesPerSearch\":10}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "57b65b78-d890-5f49-ab08-9c5c608d3f02",
      "name": "Google Maps Scraper",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/tCSAxbHnQ5BBxJOFK/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"searchStringsArray":["coffee shops"],"locationQuery":"Austin, TX","maxCrawledPlacesPerSearch":10}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-google-maps-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/google-maps-scraper"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, 10 coffee shops in Austin.
- [`dentist-leads-with-email.json`](examples/presets/dentist-leads-with-email.json): up to 50 Chicago dentists that publish an email address.
- [`restaurant-reviews.json`](examples/presets/restaurant-reviews.json): 10 Boston restaurants with their 15 newest reviews each.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/google-maps-scraper` works too (`deepmine~google-maps-scraper` in REST URLs).

## How it works

The example searches coffee shops in Selinsgrove, Pennsylvania, with website contact extraction, reviews, and images turned off. The Actor runs on Apify and stores each result in a dataset under your account.

The three command line examples run the Actor and print its default dataset as a JSON array. Apify stores the results under your account, so you can inspect the dataset later or pass the JSON to another program.

## Quick start

Set `APIFY_TOKEN` in your shell using a token from [Apify integrations](https://console.apify.com/settings/integrations). Run one command from the repository root. Each command starts a separate run.

| Client | Requirement | Command |
| --- | --- | --- |
| [Python](examples/python/run.py) | Python 3.10+ | `python3 examples/python/run.py` |
| [Node.js](examples/node/run.mjs) | Node.js 20+ | `node examples/node/run.mjs` |
| [curl](examples/curl/run.sh) | Bash and curl 7.55+ | `bash examples/curl/run.sh` |

Append `--dry-run` to print the input without a token or API call, or pass the path to your JSON input. For long jobs, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the completed run's dataset. The synchronous endpoint waits up to 300 seconds.

## Actor input

The commands and n8n workflow use this [example input](examples/input.json):

```json
{
  "searchStringsArray": [
    "coffee shops"
  ],
  "locationQuery": "Selinsgrove, PA",
  "countryCode": "us",
  "maxCrawledPlacesPerSearch": 10,
  "scrapeContacts": false,
  "language": "en",
  "maxReviews": 0,
  "reviewsSort": "mostRelevant",
  "scrapeReviewsPersonalData": false,
  "maxImages": 0
}
```

Find more options in the [hosted input form](https://apify.com/deepmine/google-maps-scraper/input-schema). Set a small result limit while testing. Runs are billed under your Apify account.

## MCP for Claude Desktop and Cursor

These snippets launch the official [Apify MCP server](https://docs.apify.com/mcp) with `npx` and select this Actor as a tool. The MCP server requires Node.js 22 or later. Merge the `mcpServers` entry into the configuration for [Claude Desktop](mcp/claude_desktop_config.json) or [Cursor](mcp/cursor_mcp.json). Replace `YOUR_APIFY_TOKEN` in your local copy and restart the client.

Example prompt:

> Find up to 10 coffee shops in Selinsgrove, Pennsylvania. Return names, ratings, and Maps URLs.

## n8n workflow

Import [workflow.json](n8n/workflow.json) in n8n. In the **Run Actor** HTTP Request node, create or select a **Header Auth** credential with name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your actual token. Run **Manual Trigger** to fetch the default dataset. Edit the JSON body to change the search.

## Output fields

This sample is a real dataset item from the November 27, 2026 benchmark, with only the fields below shown. Values vary by result.

```json
{
  "title": "The Kind Cafe",
  "categoryName": "Coffee shop",
  "city": "Selinsgrove",
  "countryCode": "US",
  "totalScore": 4.8,
  "reviewsCount": 495,
  "placeId": "ChIJ68cGbQU_z4kRA0Emg_ex6ZE",
  "location": {
    "lat": 40.7999141,
    "lng": -76.861977
  },
  "url": "https://www.google.com/maps/search/?api=1&query=The%20Kind%20Cafe&query_place_id=ChIJ68cGbQU_z4kRA0Emg_ex6ZE"
}
```

| Field | Meaning |
| --- | --- |
| `title` | Name shown on Google Maps. |
| `categoryName` | Primary business category. |
| `city` | City of the listing. |
| `countryCode` | Country code reported by Google Maps. |
| `totalScore` | Average listing rating. |
| `reviewsCount` | Number of reviews. |
| `placeId` | Google Place ID. |
| `location` | Latitude and longitude. |
| `url` | Link to the Maps listing. |

See the [Actor page](https://apify.com/deepmine/google-maps-scraper) for more fields. Apify datasets can also be exported as CSV or XLSX.

## Pricing

USD per 1,000 results or events, checked against [Apify pricing](https://apify.com/deepmine/google-maps-scraper/pricing) on December 24, 2026. Your Apify plan sets the price.

| Event | Free | Starter | Scale | Business |
| --- | ---: | ---: | ---: | ---: |
| Base (places) | $0.07 | $0.07 | $0.06 | $0.05 |

Website contacts, reviews, and photos are included in the place event when requested. See the Store page for current rates.

## Benchmark

Historical Apify cloud measurements, November 27, 2026. Coffee shops in Selinsgrove and hair salons in Austin. Only the second case requested website contacts. The suite targeted 10 rows per case. Times are means for reported runs; field fill is the share of selected fields that had values. N/A means there was no measurement.

| Actor | Mean time | Field fill | Complete cases |
| --- | ---: | ---: | ---: |
| `deepmine/google-maps-scraper` | 5.59 s | 93.6% | 2/2 |
| `scraperlink/google-maps-scraper` | 6.74 s | 88.6% | 2/2 |
| `compass/crawler-google-places` | N/A | N/A | 0/2 (both skipped before launch) |
| `kaix/google-maps-places-scraper` | 13.74 s | 96.1% | 2/2 |

Inspect the [historical inputs](bench/cases.json) with `python3 bench/reproduce.py --dry-run`. Run `python3 bench/reproduce.py` to replay both inputs on the current build and measure wall time and row count. Replay starts two billable runs. Times and results can change as sources update.

## FAQ

### Do I need a Google Maps API key?

No. Authenticate to Apify and send `searchStringsArray` with a `locationQuery`.

### Does it return phone numbers and websites?

When Google Maps lists them, the fields are available even with `scrapeContacts` off. Turn it on to look for contact details on business websites too.

### Can I also collect opening hours and reviews?

Look for `openingHours` when published. Set `maxReviews` above zero to request review text. The listing's overall rating and review count are separate.

### How much do 10,000 places cost?

The place events cost $0.70 on Starter or $0.50 on Business.

### Can I export the results to a spreadsheet?

Export CSV or XLSX from the Apify dataset, or connect the n8n workflow to your spreadsheet node.

## Local checks

Install `pytest` and `jsonschema`, then run `python3 -m pytest -q` with Node.js and Bash on your path. The tests use captured schema constraints and do not run the Actor. Set `COMPANION_CHECK_LIVE=1` to also compare the examples and pricing snapshot with public Apify metadata.

The companion code is available under the [MIT License](LICENSE).
