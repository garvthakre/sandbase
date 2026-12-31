# Microsoft Ad Library Advertisement Search API: pricing, parameters and code examples

`adlibrary-ads-microsoft/search-ads` · data API · Microsoft Ad Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/microsoft-ad-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adlibrary-ads-microsoft%2Fsearch-ads#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for competitor ads, ad creatives and ad copy research on Bing: all ads of one advertiser (advertiser_id from search_advertisers, fast), or ads mentioning a brand, product or keyword (query; can take up to ~40 s on…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adlibrary-ads-microsoft%2Fsearch-ads#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adlibrary-ads-microsoft%2Fsearch-ads#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adlibrary-ads-microsoft/search-ads"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adlibrary-ads-microsoft/search-ads', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adlibrary-ads-microsoft/search-ads", {});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "adlibrary-ads-microsoft/search-ads", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adlibrary-ads-microsoft/search-ads` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Page size, 1-24 (the API's anonymous maximum).  |
| `query` | string |  | Words that must appear in the ad copy or advertiser name (all of them, any order; variants match). Double quotes are not accepted.  |
| `end_date` | string |  | Only ads that ran on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `countries` | array |  | Only ads that ran in any of these EU/EEA countries, ISO alpha-2 (AT BE BG HR CY CZ DK EE FI FR DE GR HU IE IT LV LT LU MT NL PL PT RO SK SI ES SE IS LI NO).  |
| `start_date` | string |  | Only ads that ran on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `continuation` | string |  | Token from a previous page's `continuation` (a result offset). Pattern: ^[0-9]{1,4}$.  |
| `advertiser_id` | number |  | Only ads of this advertiser (from search_advertisers or an ad's advertiser_id).  |

## Details

This API searches the Microsoft (Bing) Ad Library and returns ads matching a text query, an advertiser ID, or both, ordered by relevance and reach. Each result includes the ad headline, description, display URL, destination link, advertiser details, and image assets. Searches can be filtered by specific EU/EEA countries and running date ranges.

### Use cases

- Reviewing ad copy, headlines, and image creatives used by specific competitors on Bing.
- Monitoring brand, competitor, or product keyword mentions in active search advertising campaigns.
- Extracting destination landing page URLs to map out competitor conversion funnels.
- Collecting ad IDs to subsequently inspect detailed targeting and impression metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adlibrary-ads-microsoft/search-ads" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | number | No | Only ads of this advertiser (from search_advertisers or an ad's advertiser_id). |
| `continuation` | string | No | Token from a previous page's `continuation` (a result offset). Pattern: ^[0-9]{1,4}$. |
| `countries` | array<string> | No | Only ads that ran in any of these EU/EEA countries, ISO alpha-2 (AT BE BG HR CY CZ DK EE FI FR DE GR HU IE IT LV LT LU MT NL PL PT RO SK SI ES SE IS LI NO). |
| `end_date` | string | No | Only ads that ran on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Page size, 1-24 (the API's anonymous maximum). |
| `query` | string | No | Words that must appear in the ad copy or advertiser name (all of them, any order; variants match). Double quotes are not accepted. |
| `start_date` | string | No | Only ads that ran on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ads": [
    {
      "ad_id": 71056221548107,
      "advertiser_id": 4295000301,
      "advertiser_name": "Karavel Comptabilité Fournisseurs",
      "advertiser_url": "https://adlibrary.ads.microsoft.com/advertiser/4295000301",
      "assets": [
        {
          "height": 628,
          "type": "Image",
          "url": "https://www.bing.com/th?id=OADD2.7696665621510_10MAFH6YRAGV62604U&pid=21.2",
          "width": 1200
        }
      ],
      "description": "Découvrez les îles grecques avec nos offres tout compris. Vol + Hôtel inclus !",
      "destination_url": "https://www.promovacances.com/vacances-sejour-hotel/voyage-grece/",
      "display_url": "www.promovacances.com",
      "title": "Plages paradisiaques et hôtels tout compris en Grèce. Réservez vos vacances !",
      "url": "https://adlibrary.ads.microsoft.com/ad/71056221548107"
    }
  ],
  "advertiser_id": null,
  "continuation": "12",
  "count": 12,
  "countries": [],
  "end_date": null,
  "observed_at_ms": 1798475134389,
  "offset": 0,
  "query": null,
  "start_date": null,
  "total": 1000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ads[].ad_id` | Unique numeric identifier for the ad. |
| `ads[].advertiser_id` | Unique numeric identifier for the advertiser account. |
| `ads[].title` | Headline text displayed on the ad. |
| `ads[].description` | Body copy of the ad, or null if no description was supplied. |
| `ads[].destination_url` | Full landing page URL the user is directed to upon clicking. |
| `ads[].assets[].url` | Direct URL to an image asset attached to the ad creative. |
| `continuation` | Pagination token representing the numeric offset for the next page of results. |
| `total` | Total number of matching ads found, capped by the system at 1000. |

### Notes

- Results are limited to ads served in the EU and EEA from June 2023 onward, with a hard maximum of 1000 total results per search.
- Pagination accepts a `limit` between 1 and 24, using the string offset from `continuation` in subsequent requests.
- Date filters `start_date` and `end_date` must follow the `YYYY-MM-DD` format.
- You can look up an account ID using [adlibrary-ads-microsoft/search-advertisers](search-advertisers.md) or fetch targeting and impression metrics using [adlibrary-ads-microsoft/get-ad](get-ad.md).
- Data comes from Microsoft Ad Library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adlibrary-ads-microsoft/search-ads.json`](../../../catalog/models/adlibrary-ads-microsoft/search-ads.json) · Store page: https://www.sandbase.ai/model/adlibrary-ads-microsoft/search-ads
