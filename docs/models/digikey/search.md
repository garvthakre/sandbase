# DigiKey US Product Search API: pricing, parameters and code examples

`digikey/search` · data API · DigiKey US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/digikey-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=digikey%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a product name or part of a part number, such as raspberry pi pico.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=digikey%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=digikey%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "digikey/search", "keywords": "raspberry pi pico"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('digikey/search', {'keywords': 'raspberry pi pico'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("digikey/search", {
  "keywords": "raspberry pi pico"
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
	result, err := c.Run(ctx, "digikey/search", sandbase.Params{
		"keywords": "raspberry pi pico",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/digikey/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keywords` | string | yes | Words or part of a part number, e.g. raspberry pi pico.  |
| `category_id` | number |  | A category_id from the categories of an earlier search, e.g. 786 for embedded evaluation boards.  |

## Details

This API searches the DigiKey US catalog using keywords or partial part numbers. When matches span multiple categories, it returns the matching categories and their product counts; when a query resolves to a single category or includes a category_id, it returns up to 25 products with stock and volume pricing. It requires a keywords string and accepts an optional category_id number.

### Use cases

- Find DigiKey product categories matching a general component description or brand name.
- Narrow down broad search results to a single category using an identified category_id.
- Locate components when only an incomplete or partial manufacturer part number is available.
- Check current stock availability and pricing across matching components within a target category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/digikey/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keywords": "raspberry pi pico"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | No | A category_id from the categories of an earlier search, e.g. 786 for embedded evaluation boards. |
| `keywords` | string | Yes | Words or part of a part number, e.g. raspberry pi pico. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category_id": 975,
      "name": "Evaluation, Development Board Enclosures",
      "product_count": 1
    }
  ],
  "category": null,
  "currency": "USD",
  "exact_matches": [],
  "observed_at_ms": 1798474180776,
  "products": [],
  "total_count": 183
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].category_id` | Unique numeric identifier for the category, used to filter subsequent searches. |
| `categories[].name` | Name of the component category containing matching products. |
| `categories[].product_count` | Total number of products in this category that match the keyword query. |
| `currency` | Three-letter currency code applied to product pricing, such as USD. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the search results were fetched. |
| `total_count` | Total count of matching products found across all categories. |

### Notes

- When a search matches multiple categories, products[] is empty; use one of the returned category_id values in a subsequent query to retrieve product listings.
- Results for a specific category are capped at 25 products per request.
- If you have an exact part number rather than a keyword, use [digikey/product](product.md) instead.
- Data comes from DigiKey US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/digikey/search.json`](../../../catalog/models/digikey/search.json) · Store page: https://www.sandbase.ai/model/digikey/search
