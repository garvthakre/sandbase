# Brooks Running Review Summary API: pricing, parameters and code examples

`brooksrunning/review-summary` · data API · Brooks Running · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brooks-running.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brooksrunning%2Freview-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Aggregate rating and fit information for a pid; cheaper than paging product_reviews.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Freview-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Freview-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brooksrunning/review-summary", "pid": "110497"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brooksrunning/review-summary', {'pid': '110497'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brooksrunning/review-summary", {
  "pid": "110497"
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
	result, err := c.Run(ctx, "brooksrunning/review-summary", sandbase.Params{
		"pid": "110497",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brooksrunning/review-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pid` | string | yes | Master product id (style number), six digits; TurnTo aggregates reviews of every color/size variant under it. Pattern: ^[0-9]{6}$.  |

## Details

This API returns aggregated review statistics, star rating distributions, fit and usage tallies, and an automated review summary for a Brooks Running shoe or apparel item. It requires a single six-digit master product ID (`pid`).

### Use cases

- Display star rating histograms and average scores on product listing or comparison pages.
- Evaluate whether specific shoe models run small, narrow, or true to size based on aggregated fit dimensions.
- Show a concise overview of customer sentiment without fetching and parsing individual review records.
- Analyze product usage distribution across surfaces like road, track, and trail running.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brooksrunning/review-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pid": "110497"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `pid` | string | Yes | Master product id (style number), six digits; TurnTo aggregates reviews of every color/size variant under it. Pattern: ^[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ai_summary": "The Brooks Ghost Amp running shoe wins over customers with its lively, springy ride and responsive cushioning. Its lightweight, breathable upper and secure l...",
  "average_rating": 4.6,
  "dimensions": [
    {
      "average": 2.04,
      "label": "Length",
      "teaser_label": "Fit feels",
      "values": [
        {
          "count": 2,
          "label": "Runs small"
        }
      ]
    }
  ],
  "direct_reviews": 45,
  "locale": "en_US",
  "observed_at_ms": 1798474500896,
  "pid": "110497",
  "product_title": "Ghost Amp",
  "product_url": "https://www.brooksrunning.com/en_us/mens/shoes/road-running-shoes/ghost-amp/110497.html",
  "ratings": [
    {
      "count": 5,
      "percent": "3%",
      "rating": 1
    }
  ],
  "recommended_percent": null,
  "related_reviews": 123,
  "total_reviews": 179
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ai_summary` | Text summary of customer consensus and sentiment generated from aggregated reviews. |
| `average_rating` | Mean customer review rating on a scale from 1.0 to 5.0. |
| `dimensions[].label` | Attribute being evaluated, such as Length, Width, or Used For. |
| `dimensions[].values[].count` | Number of reviewers who selected this specific attribute option. |
| `ratings[].rating` | Star rating value as an integer from 1 to 5. |
| `ratings[].count` | Total number of reviews submitted with this specific star rating. |
| `direct_reviews` | Count of reviews submitted directly for this specific product entry. |
| `related_reviews` | Count of reviews aggregated from linked colorways or related product variants. |
| `total_reviews` | Total combined count of direct and related reviews. |

### Notes

- The `pid` parameter must be a six-digit string matching the master product style number.
- Metrics aggregate customer feedback across all color and size variants associated with the master style number.
- To retrieve individual written reviews with timestamps and user details, call [brooksrunning/product-reviews](product-reviews.md).
- Data comes from Brooks Running and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brooksrunning/review-summary.json`](../../../catalog/models/brooksrunning/review-summary.json) · Store page: https://www.sandbase.ai/model/brooksrunning/review-summary
