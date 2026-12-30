# Virgin Megastore UAE Suggest Products API: pricing, parameters and code examples

`virginmegastore-ae/suggest-products` · data API · Virgin Megastore UAE · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virgin-megastore-uae.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virginmegastore-ae%2Fsuggest-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a product name or partial term to SKU codes cheaply before calling get_product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Fsuggest-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Fsuggest-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virginmegastore-ae/suggest-products", "term": "usb-c Cable"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virginmegastore-ae/suggest-products', {'term': 'usb-c Cable'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virginmegastore-ae/suggest-products", {
  "term": "usb-c Cable"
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
	result, err := c.Run(ctx, "virginmegastore-ae/suggest-products", sandbase.Params{
		"term": "usb-c Cable",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virginmegastore-ae/suggest-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Partial or full search term.  |

## Details

The Virgin Megastore UAE Suggest Products API provides search autocomplete suggestions along with product matches for a given keyword query. It takes a single partial or complete search term string and returns up to five matching product records alongside recommended search terms and their result counts.

### Use cases

- Populate real-time search box suggestions and direct product shortcuts in storefront user interfaces.
- Resolve partial or informal product names to exact SKU codes before querying detailed item data.
- Analyze consumer search query volume and term variants using autocomplete suggestion counts.
- Fetch quick price quotes and primary image assets for high-relevance catalog items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virginmegastore-ae/suggest-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "usb-c Cable"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `term` | string | Yes | Partial or full search term. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798474535020,
  "products": [
    {
      "brand": "SHARGE",
      "code": "1156209",
      "currency": "AED",
      "image": "https://www.virginmegastore.ae/medias/Detail-1156209-main.jpg?context=bWFzdGVyfHJvb3R8NTY5MzJ8aW1hZ2UvanBlZ3xhR1kxTDJnd05DOHhNVEE1TWpJeU5qazVPRE13TWk5RVpYUmh...",
      "name": "Sharge 240W USB-C To USB-C Cable 3m Black 480 Mbps Data Speed",
      "price_aed": 179,
      "url": "https://www.virginmegastore.ae/en/electronics-accessories/mobiles-accessories/mobile-accessories/mobile-cables-adaptors/sharge-240w-usb-c-to-usb-c-cable-3m-b..."
    }
  ],
  "source_url": "https://www.virginmegastore.ae/en/search/autocomplete/SearchBox?term=usb-c+Cable",
  "suggestions": [
    {
      "count": 255,
      "term": "usb-c Cable"
    }
  ],
  "term": "usb-c Cable"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `term` | The search string submitted in the query. |
| `source_url` | The Virgin Megastore search autocomplete endpoint URL queried for the response. |
| `suggestions[].term` | A suggested complete search query matching the input text. |
| `suggestions[].count` | The number of catalog results available for the suggested search term. |
| `products[].code` | The unique product or SKU identifier. |
| `products[].name` | The full title or display name of the matched product. |
| `products[].brand` | The manufacturer or brand name associated with the product. |
| `products[].price_aed` | The retail price of the item formatted in UAE Dirhams (AED). |
| `products[].image` | The URL to the main product thumbnail image. |

### Notes

- Product results are limited to a maximum of five items per search autocomplete query.
- SKU identifiers retrieved from `products[].code` can be used to query full product specifications via [virginmegastore-ae/get-product](get-product.md).
- For broader catalog queries returning more than five results with pagination, use [virginmegastore-ae/search-products](search-products.md).
- Data comes from Virgin Megastore UAE and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virginmegastore-ae/suggest-products.json`](../../../catalog/models/virginmegastore-ae/suggest-products.json) · Store page: https://www.sandbase.ai/model/virginmegastore-ae/suggest-products
