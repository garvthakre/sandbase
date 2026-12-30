# U-Haul Get Location Reviews API: pricing, parameters and code examples

`uhaul/get-location-reviews` · data API · U-Haul · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-haul.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=uhaul%2Fget-location-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a location `entity_id` and want its customer feedback.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=uhaul%2Fget-location-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=uhaul%2Fget-location-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "uhaul/get-location-reviews", "entity_id": "002131"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('uhaul/get-location-reviews', {'entity_id': '002131'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("uhaul/get-location-reviews", {
  "entity_id": "002131"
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
	result, err := c.Run(ctx, "uhaul/get-location-reviews", sandbase.Params{
		"entity_id": "002131",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/uhaul/get-location-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Reviews per page.  |
| `offset` | number |  | Index of the first review to return.  |
| `entity_id` | string | yes | Numeric U-Haul location id, padded (`002131`) or not (`2131`). Pattern: ^[0-9]{1,9}$.  |

## Details

This API retrieves customer reviews and aggregate ratings for a specific U-Haul location. It takes a numeric location ID alongside optional pagination parameters and returns up to 100 embedded reviews sorted newest first.

### Use cases

- Audit recent customer sentiment and feedback for a specific rental branch.
- Display aggregate star ratings and review counts on local dealer directory listings.
- Monitor service quality complaints and billing issues reported across individual facilities.
- Extract historical customer commentary for operational performance benchmarking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/uhaul/get-location-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": "002131"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_id` | string | Yes | Numeric U-Haul location id, padded (`002131`) or not (`2131`). Pattern: ^[0-9]{1,9}$. |
| `limit` | number | No | Reviews per page. |
| `offset` | number | No | Index of the first review to return. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "entity_id": "002131",
  "inline_total": 100,
  "name": "Westside Rentals Inc",
  "next_offset": 20,
  "observed_at_ms": 1798473232449,
  "offset": 0,
  "rating": {
    "count": 171,
    "value": 3
  },
  "reviews": [
    {
      "author": "Juana S",
      "best_rating": 5,
      "body": "Great service and kind people",
      "date": "2026-11-10",
      "rating": 5
    }
  ],
  "source_url": "https://www.uhaul.com/Locations/Customer-reviews-for-Location/002131/",
  "url": "https://www.uhaul.com/Locations/Customer-reviews-for-Location/002131/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entity_id` | The unique numeric identifier for the U-Haul location. |
| `name` | The official business or facility name of the location. |
| `rating.count` | Total number of lifetime ratings submitted for this location. |
| `rating.value` | Aggregate star rating for the location on a scale up to 5. |
| `inline_total` | Total count of reviews embedded and available to page through, capped at 100. |
| `next_offset` | Offset index to provide in the subsequent request to fetch the next page of reviews. |
| `reviews[].author` | Display name of the reviewer. |
| `reviews[].date` | Date the review was published, formatted as YYYY-MM-DD. |
| `reviews[].rating` | Star rating assigned by the reviewer, out of best_rating. |
| `reviews[].body` | Full text comment submitted by the customer. |

### Notes

- The `entity_id` parameter accepts numeric strings up to 9 digits, either zero-padded (such as `002131`) or unpadded (`2131`).
- Pagination is controlled using `offset` and `limit`, with `next_offset` indicating the index for subsequent requests up to the `inline_total` limit of 100 reviews.
- To look up facility details like address, hours, and equipment before pulling reviews, use [uhaul/get-location](get-location.md).
- Data comes from U-Haul and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/uhaul/get-location-reviews.json`](../../../catalog/models/uhaul/get-location-reviews.json) · Store page: https://www.sandbase.ai/model/uhaul/get-location-reviews
