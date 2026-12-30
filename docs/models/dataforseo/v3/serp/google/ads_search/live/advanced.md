# DataForSEO Google Ads Search API: pricing, parameters and code examples

`dataforseo/v3/serp/google/ads_search/live/advanced` · data API · DataForSEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../../../../../docs/platforms/dataforseo.md) · [Browse by type](../../../../../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dataforseo%2Fv3%2Fserp%2Fgoogle%2Fads_search%2Flive%2Fadvanced#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List active and historical Google ad creatives running for a specific domain target or advertiser ID.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.002**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fserp%2Fgoogle%2Fads_search%2Flive%2Fadvanced#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fserp%2Fgoogle%2Fads_search%2Flive%2Fadvanced#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dataforseo/v3/serp/google/ads_search/live/advanced", "target": "nike.com", "location_code": 2840}'
```

**Python** ([sdk/python](../../../../../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dataforseo/v3/serp/google/ads_search/live/advanced', {'target': 'nike.com', 'location_code': 2840})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dataforseo/v3/serp/google/ads_search/live/advanced", {
  "target": "nike.com",
  "location_code": 2840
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
	result, err := c.Run(ctx, "dataforseo/v3/serp/google/ads_search/live/advanced", sandbase.Params{
		"target": "nike.com",
		"location_code": 2840,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dataforseo/v3/serp/google/ads_search/live/advanced` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `target` | string |  | Domain name associated with an advertiser account; required if advertiser_ids is not specified  |
| `location_code` | integer |  | Search engine location code  |
| `location_name` | string |  | Full name of search engine location  |
| `advertiser_ids` | array |  | Advertiser identifiers; required if target is not specified  |
| `location_coordinate` | string |  | GPS coordinates of a location  |

## Details

Retrieves ad creatives and campaign metadata from the Google Ads Transparency Center based on an advertiser domain or identifier. Each result provides creative identifiers, first and last active timestamps, formats, and preview image links. Requests require either a domain target or a list of advertiser IDs, along with optional location targeting.

### Use cases

- Audit competitor ad copy and media formats across targeted geographic regions.
- Track the active lifespan of specific creative campaigns from their first to last detected dates.
- Verify advertiser identities and review associated transparency URLs for compliance checks.
- Extract visual ad banners and preview links displayed by a target domain.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dataforseo/v3/serp/google/ads_search/live/advanced" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target": "nike.com", "location_code": 2840}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `advertiser_ids` | array<string> | No | Advertiser identifiers; required if target is not specified |
| `location_code` | integer | No | Search engine location code |
| `location_coordinate` | string | No | GPS coordinates of a location |
| `location_name` | string | No | Full name of search engine location |
| `target` | string | No | Domain name associated with an advertiser account; required if advertiser_ids is not specified |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
[
  {
    "check_url": "https://adstransparency.google.com/?region=US&domain=nike.com",
    "datetime": "2026-12-28 03:54:04 +00:00",
    "item_types": [
      "ads_search"
    ],
    "items": [
      {
        "advertiser_id": "AR16735076323512287233",
        "creative_id": "CR12839449348618059777",
        "first_shown": "2023-11-16 22:25:33 +00:00",
        "format": "text",
        "last_shown": "2026-12-28 03:21:57 +00:00",
        "preview_image": {
          "height": 509,
          "url": "https://tpc.googlesyndication.com/archive/simgad/16131859943117784797",
          "width": 348
        },
        "preview_url": null,
        "rank_absolute": 1,
        "rank_group": 1,
        "title": "Nike, Inc.",
        "type": "ads_search",
        "url": "https://adstransparency.google.com/advertiser/AR16735076323512287233/creative/CR12839449348618059777?region=US",
        "verified": true
      }
    ],
    "items_count": 40,
    "keyword": "nike.com",
    "language_code": "en",
    "location_code": 2840,
    "refinement_chips": null,
    "se_domain": "adstransparency.google.com",
    "se_results_count": 9000,
    "spell": null,
    "type": "ads_search"
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| `[].keyword` | The search term or domain used to query the ad database. |
| `[].items_count` | The number of ad creative items returned in the current response. |
| `[].items[].advertiser_id` | The unique identifier of the advertiser account. |
| `[].items[].creative_id` | The unique identifier for the specific ad creative. |
| `[].items[].first_shown` | The timestamp when the ad creative was first recorded as active. |
| `[].items[].last_shown` | The timestamp when the ad creative was most recently recorded as active. |
| `[].items[].format` | The media format of the ad, such as text or image. |
| `[].items[].preview_image.url` | The direct link to the preview image asset for the ad creative. |
| `[].items[].verified` | Indicates whether the advertiser identity has been verified. |

### Notes

- Each request requires either `target` (a domain name) or `advertiser_ids`.
- Rejected queries still return an HTTP 200 status code, with diagnostic messages inside `tasks[0].status_code`.
- Response payload sizes vary significantly by result depth, with `advanced` returning structured creative objects and `html` returning full raw pages.

### Pricing

Billed at the cost DataForSEO reports for the call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dataforseo/v3/serp/google/ads_search/live/advanced.json`](../../../../../../../../catalog/models/dataforseo/v3/serp/google/ads_search/live/advanced.json) · Store page: https://www.sandbase.ai/model/dataforseo/v3/serp/google/ads_search/live/advanced
