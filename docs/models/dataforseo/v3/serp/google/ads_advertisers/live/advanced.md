# DataForSEO Google Ads Advertisers API: pricing, parameters and code examples

`dataforseo/v3/serp/google/ads_advertisers/live/advanced` · data API · DataForSEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../../../../../docs/platforms/dataforseo.md) · [Browse by type](../../../../../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dataforseo%2Fv3%2Fserp%2Fgoogle%2Fads_advertisers%2Flive%2Fadvanced#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Search Google Ads transparency records for advertisers matching a target keyword. Returns advertiser names, account identifiers, verification status, and estimated ad counts by location.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.002**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fserp%2Fgoogle%2Fads_advertisers%2Flive%2Fadvanced#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fserp%2Fgoogle%2Fads_advertisers%2Flive%2Fadvanced#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dataforseo/v3/serp/google/ads_advertisers/live/advanced", "keyword": "nike"}'
```

**Python** ([sdk/python](../../../../../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dataforseo/v3/serp/google/ads_advertisers/live/advanced', {'keyword': 'nike'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dataforseo/v3/serp/google/ads_advertisers/live/advanced", {
  "keyword": "nike"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../../../../../../sdk/go) and save as `main.go`. Run with `go run .`.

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
	result, err := c.Run(ctx, "dataforseo/v3/serp/google/ads_advertisers/live/advanced", sandbase.Params{
		"keyword": "nike",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dataforseo/v3/serp/google/ads_advertisers/live/advanced` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Keyword to search advertisers for  |
| `location_code` | integer |  | Search engine location code  |
| `location_name` | string |  | Full name of search engine location  |

## Details

This endpoint retrieves advertiser profiles from Google Ads Transparency Center matching a search term. It accepts a search keyword alongside a target location code or location name. Results include advertiser IDs, verification details, estimated ad volumes, and grouped multi-account structures.

### Use cases

- Identify all registered advertiser accounts linked to a specific brand name.
- Audit competitor advertising entities and their verification status in target regions.
- Track the approximate volume of active ads associated with related advertiser accounts.
- Discover individual account IDs grouped under parent advertiser corporations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dataforseo/v3/serp/google/ads_advertisers/live/advanced" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "nike", "location_code": 2840}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Keyword to search advertisers for |
| `location_code` | integer | No | Search engine location code |
| `location_name` | string | No | Full name of search engine location |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
[
  {
    "check_url": "https://adstransparency.google.com/?region=US",
    "datetime": "2026-12-28 03:53:58 +00:00",
    "item_types": [
      "ads_multi_account_advertiser"
    ],
    "items": [
      {
        "advertisers": [
          {
            "advertiser_id": "AR16735076323512287233",
            "approx_ads_count": 9000,
            "location": "US",
            "type": "advertiser",
            "verified": true
          }
        ],
        "approx_ads_count": 9002,
        "location": "US",
        "rank_absolute": 1,
        "rank_group": 1,
        "title": "Nike, Inc.",
        "type": "ads_multi_account_advertiser"
      }
    ],
    "items_count": 17,
    "keyword": "nike",
    "language_code": "en",
    "location_code": 2840,
    "refinement_chips": null,
    "se_domain": "adstransparency.google.com",
    "se_results_count": 0,
    "spell": null,
    "type": "ads_advertisers"
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| `[].keyword` | Search term submitted for the query. |
| `[].items_count` | Total number of advertiser entities found in the result set. |
| `[].items[].title` | Display name of the advertiser or organization. |
| `[].items[].type` | Classification of the entry, such as a multi-account advertiser or single advertiser. |
| `[].items[].rank_absolute` | Numerical rank position of the advertiser in the transparency search results. |
| `[].items[].approx_ads_count` | Estimated number of advertisements associated with the advertiser. |
| `[].items[].advertiser_id` | Unique identifier assigned to an individual advertiser account. |
| `[].items[].advertisers[].verified` | Boolean flag indicating whether Google verified the advertiser identity. |

### Notes

- Requires a keyword and accepts targeting via either location_code or location_name.
- Data arrives wrapped in a tasks array where tasks[0].status_code reflects execution success even when the HTTP status code is 200.
- Response payload size varies substantially by depth mode, with advanced serving as the default structured output.

### Pricing

Billed at the cost DataForSEO reports for the call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dataforseo/v3/serp/google/ads_advertisers/live/advanced.json`](../../../../../../../../catalog/models/dataforseo/v3/serp/google/ads_advertisers/live/advanced.json) · Store page: https://www.sandbase.ai/model/dataforseo/v3/serp/google/ads_advertisers/live/advanced
