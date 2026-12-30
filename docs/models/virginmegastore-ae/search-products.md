# Virgin Megastore UAE Search Products API: pricing, parameters and code examples

`virginmegastore-ae/search-products` · data API · Virgin Megastore UAE · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virgin-megastore-uae.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virginmegastore-ae%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find products by keyword and get their SKU codes for get_product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virginmegastore-ae/search-products", "query": "usb-c cable"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virginmegastore-ae/search-products', {'query': 'usb-c cable'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virginmegastore-ae/search-products", {
  "query": "usb-c cable"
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
	result, err := c.Run(ctx, "virginmegastore-ae/search-products", sandbase.Params{
		"query": "usb-c cable",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virginmegastore-ae/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page (48 products per page).  |
| `sort` | string |  | Sort order. Anything but `relevance` needs a second request for the site's search id.  |
| `query` | string | yes | Search text, e.g. `usb-c cable`.  |

## Details

This API performs full-text product searches on virginmegastore.ae and returns a list of matching items with their codes, brands, titles, AED prices, and product images. It requires a text search query and accepts optional parameters for pagination and sorting.

### Use cases

- Search for electronics, accessories, or media items by keyword to retrieve catalog SKU codes.
- Track search rank positions and visibility for specific brands on virginmegastore.ae.
- Monitor active and historical AED prices for products appearing in search results.
- Fetch product codes to supply as inputs for detailed product lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virginmegastore-ae/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "usb-c cable"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based results page (48 products per page). |
| `query` | string | Yes | Search text, e.g. `usb-c cable`. |
| `sort` | string | No | Sort order. Anything but `relevance` needs a second request for the site's search id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": true,
  "next_page": 2,
  "observed_at_ms": 1798474532065,
  "page": 1,
  "page_size": 48,
  "products": [
    {
      "brand": "SHARGE",
      "code": "1156209",
      "currency": "AED",
      "image": "https://www.virginmegastore.ae/medias/Detail-1156209-main.jpg?context=bWFzdGVyfHJvb3R8NTY5MzJ8aW1hZ2UvanBlZ3xhR1kxTDJnd05DOHhNVEE1TWpJeU5qazVPRE13TWk5RVpYUmh...",
      "name": "Sharge 240W USB-C To USB-C Cable 3m Black 480 Mbps Data Speed",
      "position": 1,
      "price_aed": 179,
      "url": "https://www.virginmegastore.ae/en/electronics-accessories/mobiles-accessories/mobile-accessories/mobile-cables-adaptors/sharge-240w-usb-c-to-usb-c-cable-3m-b...",
      "was_price_aed": null
    }
  ],
  "query": "usb-c cable",
  "sort": "relevance",
  "source_url": "https://www.virginmegastore.ae/en/search?text=usb-c+cable&page=0",
  "total_pages": 6,
  "total_results": 254
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].code` | Unique product SKU identifier used on virginmegastore.ae. |
| `products[].name` | Full display title of the product. |
| `products[].brand` | Manufacturer or brand name of the product. |
| `products[].price_aed` | Current selling price in United Arab Emirates Dirhams (AED). |
| `products[].was_price_aed` | Original struck-through price in AED if the product is discounted, otherwise null. |
| `products[].position` | 1-based ordinal ranking of the product tile within the current page of results. |
| `products[].url` | Direct canonical web address to the product details page on virginmegastore.ae. |
| `page` | Current 1-based page index of the search results. |
| `has_next` | Boolean flag indicating whether additional pages of search results are available. |
| `total_results` | Total count of matching products found for the given search query across all pages. |

### Notes

- Results are paginated at a fixed rate of 48 product tiles per page.
- Setting the `sort` parameter to any value other than `relevance` incurs an additional internal request to retrieve the session's search identifier.
- Use [virginmegastore-ae/suggest-products](suggest-products.md) for lightweight keyword-to-SKU lookups, or pass the returned `products[].code` to [virginmegastore-ae/get-product](get-product.md) to view complete product specifications.
- Data comes from Virgin Megastore UAE and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virginmegastore-ae/search-products.json`](../../../catalog/models/virginmegastore-ae/search-products.json) · Store page: https://www.sandbase.ai/model/virginmegastore-ae/search-products
