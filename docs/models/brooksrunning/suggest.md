# Brooks Running Suggest API: pricing, parameters and code examples

`brooksrunning/suggest` · data API · Brooks Running · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brooks-running.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brooksrunning%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get query autocomplete suggestions and matching product previews for Brooks Running search boxes using a text prefix and optional result count limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brooksrunning/suggest", "prefix": "gho"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brooksrunning/suggest', {'prefix': 'gho'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brooksrunning/suggest", {
  "prefix": "gho"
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
	result, err := c.Run(ctx, "brooksrunning/suggest", sandbase.Params{
		"prefix": "gho",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brooksrunning/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `count` | number |  | Maximum suggestions and maximum products.  |
| `prefix` | string | yes | Typed prefix, 1-100 characters.  |

## Details

This API returns query autocomplete recommendations and matching product previews for partial text queries on Brooks Running. It requires a text prefix of 1 to 100 characters and optionally accepts a limit for the maximum number of results. It is designed for interactive search boxes prior to calling full product search endpoints.

### Use cases

- Populating search dropdowns with completed search phrases as users type.
- Displaying instant product preview cards alongside suggested search keywords.
- Disambiguating multi-edition shoe lines like Ghost versus Ghost Max before querying the full catalog.
- Directing shoppers straight to specific product variations via the returned URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brooksrunning/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "gho"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | number | No | Maximum suggestions and maximum products. |
| `prefix` | string | Yes | Typed prefix, 1-100 characters. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "market": "us",
  "observed_at_ms": 1798474500513,
  "prefix": "gho",
  "products": [
    {
      "gender": "womens",
      "image_url": "https://www.brooksrunning.com/on/demandware.static/-/Sites-brooks-master-catalog/default/dw5f4c1d87/original/120482/120482-087-l-ghost-18-womens-road-shoes.png",
      "name": "Ghost 18",
      "pid": "120482",
      "url": "https://www.brooksrunning.com/en_us/womens/shoes/road-running-shoes/ghost-18/1204821B087.085.html",
      "variation_id": "1204821B087.085"
    }
  ],
  "suggestions": [
    "ghost 18"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `market` | Two-letter country code for the storefront market, such as "us". |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the suggestion response was generated. |
| `prefix` | The search prefix string submitted in the request. |
| `suggestions[]` | A recommended search term string that completes or relates to the prefix. |
| `products[].pid` | The base product catalog identifier. |
| `products[].name` | The commercial name of the matched product. |
| `products[].gender` | Gender category assigned to the product, such as "womens" or "mens". |
| `products[].variation_id` | The specific style, color, and size variant code for the featured product. |
| `products[].url` | Direct URL to the product page on the Brooks Running website. |
| `products[].image_url` | Direct image URL for the product photograph. |

### Notes

- The `prefix` parameter must be between 1 and 100 characters long.
- Use the optional `count` parameter to bound both the number of search phrases and product items returned.
- To retrieve full search result listings and faceted filters for a selected suggestion, pass the term to [brooksrunning/search-products](search-products.md).
- Individual product specifications can be looked up using the `pid` field with [brooksrunning/product-detail](product-detail.md).
- Data comes from Brooks Running and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brooksrunning/suggest.json`](../../../catalog/models/brooksrunning/suggest.json) · Store page: https://www.sandbase.ai/model/brooksrunning/suggest
