# carsales.com.au Owner Reviews API: pricing, parameters and code examples

`carsales-com-au/owner-reviews` · data API · carsales.com.au · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carsales-com-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsales-com-au%2Fowner-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Owner sentiment and ratings for a vehicle; use `year` to narrow, since the page inlines at most 10 reviews.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Fowner-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Fowner-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsales-com-au/owner-reviews", "make": "toyota", "model_param": "rav4"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsales-com-au/owner-reviews', {'make': 'toyota', 'model_param': 'rav4'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsales-com-au/owner-reviews", {
  "make": "toyota",
  "model_param": "rav4"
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
	result, err := c.Run(ctx, "carsales-com-au/owner-reviews", sandbase.Params{
		"make": "toyota",
		"model_param": "rav4",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsales-com-au/owner-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make slug, e.g. `toyota`.  |
| `year` | number |  | Year.  |
| `model_param` | string | yes | Model slug, e.g. `rav4`.  |

## Details

This API retrieves vehicle owner reviews and aggregate ratings from carsales.com.au for a specified make and model, with an optional model year filter. It returns overall model ratings, historical counts by year, and up to 10 inline individual reviews with detailed category breakdowns.

### Use cases

- Displaying real-world driver sentiment and star ratings on car research pages.
- Evaluating vehicle reliability and driving experience scores across specific model years.
- Benchmarking customer satisfaction metrics between competing vehicle models.
- Analyzing historical review counts and score trends over multiple production years.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsales-com-au/owner-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "toyota", "model_param": "rav4"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make slug, e.g. `toyota`. |
| `model_param` | string | Yes | Model slug, e.g. `rav4`. |
| `year` | number | No | Year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_ratings": [],
  "count": 124,
  "country": "AU",
  "image_url": "https://carsales.pxcrush.net/carsales/car/spec/S000A5RI.jpg?width=480&height=320&pxc_method=crop",
  "make": "toyota",
  "make_name": "Toyota",
  "model": "rav4",
  "model_name": "RAV4",
  "model_rating": 90.4113,
  "model_review_count": 124,
  "observed_at_ms": 1798474358885,
  "rating_distribution": [],
  "reviews": [
    {
      "average_rating": 4.8,
      "content": "Own the 2022 Edge, recently drove the 2026 update.\nWhat improved, the adaptive cruise control and the infotainment unit ??\nWhat didn't improve, the looks, Go...",
      "created_at": "2026-09-01T09:08:01.85+00:00",
      "id": "OWNR-ITM-15372",
      "image_url": "https://carsales.pxcrush.net/carsales/car/spec/S000A5A7.jpg?width=480&height=320&pxc_method=crop",
      "likes": 0,
      "rating_breakdown": [
        {
          "name": "How it drives",
          "rating": 5
        }
      ],
      "reviewer": "Chris",
      "summary": "Series 5 V' Series 6",
      "title": "2022 Toyota RAV4 Edge AXAH54R",
      "url": "https://www.carsales.com.au/owner-reviews/toyota/rav4/2022/?scrollToResult=OWNR-ITM-15372"
    }
  ],
  "shown": 10,
  "url": "https://www.carsales.com.au/owner-reviews/toyota/rav4/",
  "year": null,
  "years": [
    {
      "count": 2,
      "rating": 96,
      "year": 2025
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `model_rating` | Overall model rating score on a 0 to 100 scale. |
| `count` | Total number of owner reviews available for the vehicle model. |
| `shown` | Number of individual reviews returned in the current response, capped at 10. |
| `reviews[].id` | Unique identifier string for the review, starting with the OWNR-ITM prefix. |
| `reviews[].average_rating` | Reviewer's overall score for the vehicle on a 0 to 5 scale. |
| `reviews[].rating_breakdown[].name` | Category name for the specific rating dimension, such as Practicality or Reliability. |
| `reviews[].rating_breakdown[].rating` | Numerical score given for the named category, typically from 1 to 5. |
| `reviews[].created_at` | ISO 8601 timestamp with UTC offset indicating when the review was submitted. |
| `years[].year` | Four-digit vehicle manufacturing year. |
| `years[].rating` | Aggregated satisfaction rating for that specific model year on a 0 to 100 scale. |

### Notes

- The API returns at most 10 inline reviews in the `reviews` array; supply the `year` parameter to retrieve reviews specific to a model year.
- Make and model slugs can be discovered using [carsales-com-au/list-makes](list-makes.md) and [carsales-com-au/list-models](list-models.md).
- Individual review scores use a 0–5 scale, whereas overall model and annual ratings (`model_rating`, `years[].rating`) are reported on a 0–100 scale.
- Data comes from carsales.com.au and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsales-com-au/owner-reviews.json`](../../../catalog/models/carsales-com-au/owner-reviews.json) · Store page: https://www.sandbase.ai/model/carsales-com-au/owner-reviews
