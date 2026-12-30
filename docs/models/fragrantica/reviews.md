# Fragrantica Reviews API: pricing, parameters and code examples

`fragrantica/reviews` · data API · Fragrantica · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fragrantica.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fragrantica%2Freviews#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

What wearers say about a perfume and how long it lasts for them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fragrantica%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fragrantica%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fragrantica/reviews", "perfume_id": 31861}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fragrantica/reviews', {'perfume_id': 31861})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fragrantica/reviews", {
  "perfume_id": 31861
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
	result, err := c.Run(ctx, "fragrantica/reviews", sandbase.Params{
		"perfume_id": 31861,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fragrantica/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | The perfume's own page on www.fragrantica.com, e.g. https://www.fragrantica.com/perfume/Dior/Sauvage-31861.html. Give this or perfume_id. A name does not work here; find the perfume with brand_perfumes.  |
| `limit` | number |  | Reviews to return, default 50.  |
| `section` | string |  | Default newest.  |
| `perfume_id` | number |  | The number at the end of a perfume's address, e.g. 31861. Give this or url.  |

## Details

This API returns user reviews for a specific fragrance on Fragrantica, including review dates, full text, and individual ratings for longevity, sillage, season, and time of day. Requests require either a numerical perfume identifier or the perfume's Fragrantica page URL, along with optional sorting and pagination limits.

### Use cases

- Analyzing real-world wearer feedback on fragrance performance such as longevity and projection.
- Tracking user sentiment and reception over time for newly launched perfumes.
- Filtering consumer opinions on which seasons or times of day best match a fragrance.
- Extracting top positive and negative reviews to display summarized pros and cons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fragrantica/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"perfume_id": 31861}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Reviews to return, default 50. |
| `perfume_id` | number | No | The number at the end of a perfume's address, e.g. 31861. Give this or url. |
| `section` | string | No | Default newest. |
| `url` | string | No | The perfume's own page on www.fragrantica.com, e.g. https://www.fragrantica.com/perfume/Dior/Sauvage-31861.html. Give this or perfume_id. A name does not work here; find the perfume with brand_perfumes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_count": 200,
  "brand": "Dior",
  "count": 50,
  "name": "Sauvage",
  "observed_at_ms": 1798477276867,
  "older_reviews_hidden": true,
  "perfume_id": 31861,
  "rating": {
    "average": 3.84,
    "out_of": 5,
    "votes": 35673
  },
  "reviews": [
    {
      "audience": "male",
      "date": "2026-12-28",
      "longevity": "moderate",
      "ownership": null,
      "rating": "like",
      "review_id": 3342963,
      "seasons": [],
      "sillage": "moderate",
      "text": "I wore this when i first met my kow gf. It was my mainstay. She thought it was a manwhore scent. I kinda do think it was a reason why we progressed so quickly.",
      "times": [
        "night"
      ]
    }
  ],
  "section": "newest",
  "url": "https://www.fragrantica.com/perfume/Dior/Sauvage-31861.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `perfume_id` | The unique numerical identifier for the perfume on Fragrantica. |
| `available_count` | The total number of reviews available through this endpoint, capped at 200. |
| `count` | The number of review objects returned in the current response. |
| `rating.average` | The overall average community rating for the perfume on a scale up to rating.out_of. |
| `reviews[].review_id` | The unique numerical identifier for an individual review. |
| `reviews[].date` | The publication date of the review formatted as YYYY-MM-DD. |
| `reviews[].longevity` | The reviewer's rating of how long the scent lasts, such as moderate or long lasting, or null if omitted. |
| `reviews[].sillage` | The reviewer's assessment of scent projection, such as moderate or enormous, or null if omitted. |
| `reviews[].seasons[]` | A list of seasons that the reviewer marked as appropriate for wearing the fragrance. |
| `reviews[].text` | The raw review text in the original language written by the user. |

### Notes

- Identify the target fragrance using either `perfume_id` or `url`; perfume names are not accepted directly, but IDs can be retrieved via [fragrantica/brand-perfumes](brand-perfumes.md).
- The endpoint retrieves up to 200 of the newest public reviews; older historical reviews require authentication on Fragrantica and are marked as hidden via `older_reviews_hidden`.
- To retrieve general perfume attributes and overall note profiles without user commentary, use [fragrantica/perfume](perfume.md).
- Data comes from Fragrantica and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fragrantica/reviews.json`](../../../catalog/models/fragrantica/reviews.json) · Store page: https://www.sandbase.ai/model/fragrantica/reviews
