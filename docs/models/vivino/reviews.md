# Vivino Reviews API: pricing, parameters and code examples

`vivino/reviews` · data API · Vivino · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vivino.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vivino%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What drinkers say about a wine found with `search`, `explore` or `wine`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vivino%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vivino%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vivino/reviews", "wine_id": 13689}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vivino/reviews', {'wine_id': 13689})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vivino/reviews", {
  "wine_id": 13689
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
	result, err := c.Run(ctx, "vivino/reviews", sandbase.Params{
		"wine_id": 13689,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vivino/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A vivino.com wine page URL; its `?year=` selects the vintage.  |
| `page` | number |  | Page.  |
| `year` | number |  | Only reviews of this vintage. The site pads a page with the wine's other vintages once this vintage's reviews run out; those are dropped, so the page then holds fewer than `per_page` rows and `next` is null.  |
| `wine_id` | number |  | Wine id.  |
| `per_page` | number |  | Per page.  |

## Details

This API returns user-submitted reviews and ratings for a specific wine, with optional filtering by vintage year. Requests require either a numeric `wine_id` or a Vivino wine page `url`. Responses include reviewer names, review text, ratings, submission timestamps, and language codes.

### Use cases

- Displaying community tasting notes and ratings on wine e-commerce product pages.
- Extracting recurring tasting descriptors and aroma notes for specific vintages.
- Analyzing consumer perception and score distribution for a targeted winery.
- Tracking user feedback over time to assess how older vintages are currently drinking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vivino/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"wine_id": 13689}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `per_page` | number | No | Per page. |
| `url` | string | No | A vivino.com wine page URL; its `?year=` selects the vintage. |
| `wine_id` | number | No | Wine id. |
| `year` | number | No | Only reviews of this vintage. The site pads a page with the wine's other vintages once this vintage's reviews run out; those are dropped, so the page then holds fewer than `per_page` rows and `next` is null. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "next": {
    "page": 2,
    "per_page": 10,
    "wine_id": 13689
  },
  "observed_at_ms": 1798477253619,
  "page": 1,
  "per_page": 10,
  "reviews": [
    {
      "created_at": "2021-05-16T02:45:44.000Z",
      "id": 205341639,
      "language": "en",
      "note": "2011 - this is wonderful.  Bright red fruit and oak, classic dusty profile of licorice and raspberry, cardboard and pencil shavings.  4.4*. RP90",
      "rating": 4.5,
      "user": "Lucas Boyd",
      "vintage_id": 1852703,
      "year": null
    }
  ],
  "wine_id": 13689,
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of review records returned in the current page. |
| `next` | An object with pagination parameters for the next page, or null if no more reviews exist. |
| `reviews[].id` | Unique identifier for the individual review. |
| `reviews[].rating` | Rating score submitted by the user on a scale up to 5.0. |
| `reviews[].note` | Text content of the review containing the user's tasting notes and comments. |
| `reviews[].user` | Display name of the reviewer who posted the review. |
| `reviews[].language` | Two-letter language code detected for the review text. |
| `reviews[].created_at` | Date and time the review was published, in ISO 8601 format. |
| `reviews[].vintage_id` | Identifier for the specific wine vintage associated with the review. |

### Notes

- Target wines can be identified beforehand using [vivino/search](search.md) or [vivino/explore](explore.md).
- Pagination supports up to 50 items per page via `per_page`; follow the `next` object to retrieve subsequent pages.
- When filtering by `year`, reviews from other vintages that pad the source page are removed, which can result in fewer items than `per_page` on the final page.
- Data comes from Vivino and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vivino/reviews.json`](../../../catalog/models/vivino/reviews.json) · Store page: https://www.sandbase.ai/model/vivino/reviews
