# Slickdeals Frontpage Deals API: pricing, parameters and code examples

`slickdeals/frontpage-deals` · data API · Slickdeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/slickdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=slickdeals%2Ffrontpage-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Today's best or trending deals across all stores, or the newest frontpage deals.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=slickdeals%2Ffrontpage-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=slickdeals%2Ffrontpage-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "slickdeals/frontpage-deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('slickdeals/frontpage-deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("slickdeals/frontpage-deals", {});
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
	result, err := c.Run(ctx, "slickdeals/frontpage-deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/slickdeals/frontpage-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | frontpage (the site's front page) or popular (the Popular Deals list).  |

## Details

Returns approximately 25 of the newest editor-promoted frontpage deals or rising community-vetted popular deals from Slickdeals. It accepts an optional feed parameter to select between the front page and popular listings. Each deal includes metadata such as price, thread ID, merchant domain, coupon codes, and voting score.

### Use cases

- Displaying the current top-rated deals across all retail stores on an e-commerce dashboard.
- Monitoring newly promoted frontpage discounts to trigger notifications for specific retailers.
- Extracting active coupon codes and discounts shared on trending deals.
- Discovering newly surfaced deal thread IDs to retrieve extended discussion details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/slickdeals/frontpage-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | frontpage (the site's front page) or popular (the Popular Deals list). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "deals": [
    {
      "author": "babgaly",
      "category": "Frontpage Deals",
      "coupon_code": null,
      "id": "20579865",
      "image_url": "https://static.slickdealscdn.com/attachment/9/3/0/4/6/1/9/300x300/23052234.thumb",
      "posted_at": "2026-12-28T16:06:36Z",
      "price": 14,
      "price_text": "$14",
      "store_domain": "amazon.com",
      "store_slug": "amazon",
      "summary": "CensoVintage via Amazon [amazon.com] has *Belle Poque Women's Vintage Square Neck Midi Short Sleeve Layered Tiered Ruffle Dress (Black-White Floral: S-XXL)* ...",
      "thumb_score": 19,
      "title": "Belle Poque Women's Square Neck Layered Tiered Ruffle Dress $14",
      "url": "https://slickdeals.net/f/20579865-belle-poque-women-s-square-neck-layered-tiered-ruffle-dress-13-99-free-shipping-w-prime-or-on-35"
    }
  ],
  "feed": "frontpage",
  "observed_at_ms": 1798474163661,
  "source_url": "https://slickdeals.net/newsearch.php?mode=frontpage&searcharea=deals&searchin=first&rss=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of deal objects returned in the response array. |
| `feed` | The identifier of the requested feed, such as 'frontpage' or 'popular'. |
| `deals[].id` | The unique Slickdeals thread identifier as a string. |
| `deals[].title` | The headline title of the deal post. |
| `deals[].price` | The parsed deal price as a numeric value, or null if unparsed. |
| `deals[].coupon_code` | The promotional discount code extracted from the post, or null if none was provided. |
| `deals[].store_domain` | The web domain of the merchant offering the deal. |
| `deals[].thumb_score` | The net community vote score for the deal thread. |
| `deals[].posted_at` | The timestamp when the deal was published, formatted in ISO 8601 UTC. |
| `deals[].url` | The direct web URL to the Slickdeals thread. |

### Notes

- The 'feed' parameter accepts either 'frontpage' (default) or 'popular'.
- Each request returns a fixed batch of approximately 25 items sorted newest first, with no pagination cursor parameters.
- Pass a deal's 'id' into [slickdeals/get-deal](get-deal.md) to fetch additional details like list prices, view counts, comments, and expiration status.
- Data comes from Slickdeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/slickdeals/frontpage-deals.json`](../../../catalog/models/slickdeals/frontpage-deals.json) · Store page: https://www.sandbase.ai/model/slickdeals/frontpage-deals
