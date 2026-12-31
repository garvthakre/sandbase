# Slickdeals Deal Details API: pricing, parameters and code examples

`slickdeals/get-deal` · data API · Slickdeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/slickdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=slickdeals%2Fget-deal#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After frontpage_deals or search_deals, or when the user pastes a slickdeals.net/f/ link, to check a deal's price, code, popularity and whether it has expired.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=slickdeals%2Fget-deal#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=slickdeals%2Fget-deal#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "slickdeals/get-deal", "id": "20554563"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('slickdeals/get-deal', {'id': '20554563'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("slickdeals/get-deal", {
  "id": "20554563"
});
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
	result, err := c.Run(ctx, "slickdeals/get-deal", sandbase.Params{
		"id": "20554563",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/slickdeals/get-deal` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Numeric thread id, e.g. 20281851. Pattern: ^\s*[0-9]{1,12}\s*$.  |
| `url` | string |  | A slickdeals.net/f/<id>-... deal URL (or the /e/<id>-... form the site uses for threads it has archived as expired).  |

## Details

This API retrieves full details for a single Slickdeals deal thread. It accepts either a numeric thread ID or a deal URL and returns pricing, coupon codes, store data, community scores, post text, and expiration status.

### Use cases

- Verify whether a specific deal thread is still active or marked as expired.
- Extract coupon codes, merchant domains, and additional terms like free pickup from a deal URL.
- Retrieve complete descriptions and image URLs for deal IDs discovered via listing endpoints.
- Track community engagement metrics like voting score, comment counts, and view counts over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/slickdeals/get-deal" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "20554563"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Numeric thread id, e.g. 20281851. Pattern: ^\s*[0-9]{1,12}\s*$. |
| `url` | string | No | A slickdeals.net/f/<id>-... deal URL (or the /e/<id>-... form the site uses for threads it has archived as expired). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "additional_info": "+ Free Pickup",
  "author": "CrazyHorse",
  "brands": [
    "ASUS"
  ],
  "categories": [
    "Computers"
  ],
  "comments": 58,
  "coupon_code": null,
  "created_at": "2026-12-18T06:35:13-08:00",
  "deal_type": "frontpage",
  "description": "Micro Center has Intel Core Ultra 5 250K Plus, ASUS B860M LGA 1851 microATX, G.Skill Ripjaws S5 32GB DDR5-6000 Kit, Computer Build Bundle on sale for $499.99...",
  "expired": false,
  "final_price": 500,
  "final_price_text": "$500",
  "fire_deal": true,
  "forum": "Hot Deals",
  "id": "20554563",
  "images": [
    "https://static.slickdealscdn.com/attachment/2/5/4/6/2/4/450x450/22992486.thumb"
  ],
  "list_price": 840,
  "list_price_text": "$840",
  "observed_at_ms": 1798477274940,
  "score": 148,
  "source_url": "https://slickdeals.net/f/20554563-b-m-micro-center-intel-core-ultra-5-32gb-ddr5-asus-b860m-499-99-cpu-ram-motherboard-bundle",
  "store_domain": "microcenter.com",
  "store_name": "Micro Center",
  "store_slug": "micro-center",
  "title": "Micro Center: Intel Ultra 5 250K Plus + 32GB G.Skill DDR5 6000 + ASUS B860M mATX",
  "url": "https://slickdeals.net/f/20554563-b-m-micro-center-intel-core-ultra-5-32gb-ddr5-asus-b860m-499-99-cpu-ram-motherboard-bundle",
  "views": 33501
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier of the deal thread. |
| `title` | The headline title of the deal post. |
| `final_price` | The discounted price in local currency as a numeric value. |
| `coupon_code` | The promotional code required for the deal, or null if none was specified. |
| `expired` | Boolean indicating whether the deal has been flagged as expired by the community or moderators. |
| `score` | The net community vote score of the deal thread. |
| `store_name` | The merchant or retailer offering the deal. |
| `created_at` | The creation timestamp formatted as an ISO 8601 string with timezone offset. |
| `views` | The total number of page views the deal thread has received. |
| `images[]` | An array of image URLs attached to the deal post. |

### Notes

- You can identify the target thread using either a numeric `id` or a full Slickdeals deal `url` (including active `/f/` and archived `/e/` links).
- Use this endpoint to fetch complete thread contents after discovering deal IDs through [slickdeals/frontpage-deals](frontpage-deals.md) or [slickdeals/search-deals](search-deals.md).
- Fields such as `coupon_code` return `null` when no voucher or promo code is associated with the post.
- Data comes from Slickdeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/slickdeals/get-deal.json`](../../../catalog/models/slickdeals/get-deal.json) · Store page: https://www.sandbase.ai/model/slickdeals/get-deal
