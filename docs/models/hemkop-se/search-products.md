# Hemköp Search Products API: pricing, parameters and code examples

`hemkop-se/search-products` · data API · Hemköp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hemk-p.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hemkop-se%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for a Swedish grocery price lookup: find a product code, then get_product for full details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hemkop-se/search-products", "query": "mjölk"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hemkop-se/search-products', {'query': 'mjölk'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hemkop-se/search-products", {
  "query": "mjölk"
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
	result, err := c.Run(ctx, "hemkop-se/search-products", sandbase.Params{
		"query": "mjölk",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hemkop-se/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index; default 0. Use next_page from the previous call.  |
| `size` | number |  | Results per page; default 30.  |
| `sort` | string |  | Sort order as offered by the site; default relevance.  |
| `query` | string | yes | Free-text search in Swedish, e.g. 'mjölk'.  |

## Details

This API searches Hemköp's grocery assortment by free text and returns product cards with prices, unit comparisons, and active promotions. It accepts a Swedish text query alongside pagination and sorting options. Prices and availability reflect Hemköp's national online store (storeId 4003).

### Use cases

- Look up product codes by search terms like 'mjölk' or 'kaffe' to fetch full item details.
- Compare unit prices (compare_price per liter or kilogram) across different brands for a grocery category.
- Identify active product discounts, savings amounts, and manufacturer promotional tags.
- Check online inventory status and whether specific items are currently out of stock.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hemkop-se/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "mjölk"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Zero-based page index; default 0. Use next_page from the previous call. |
| `query` | string | Yes | Free-text search in Swedish, e.g. 'mjölk'. |
| `size` | number | No | Results per page; default 30. |
| `sort` | string | No | Sort order as offered by the site; default relevance. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "country": "SE",
  "currency": "SEK",
  "language": "sv",
  "next_page": 1,
  "observed_at_ms": 1798474474807,
  "page": 0,
  "page_size": 30,
  "products": [
    {
      "basket_type": "ST",
      "category_path": "mejeri-ost-och-agg/mjolk/mellanmjolk",
      "code": "101233933_ST",
      "compare_price": "11,63 kr",
      "compare_price_unit": "l",
      "deposit_price": null,
      "display_volume": "1,5l",
      "image_url": "https://assets.axfood.se/image/upload/f_auto,t_200/07340083443893_C1L1_s06",
      "labels": [
        "swedish_flag"
      ],
      "lowest_historical_price": null,
      "manufacturer": "Garant",
      "name": "Mellanmjölk Längre Hållbarhet 1,5%",
      "online": true,
      "out_of_stock": false,
      "price": "17,45 kr",
      "price_unit": "kr/st",
      "price_value": 17.45,
      "promotions": [],
      "savings_amount": null,
      "url": "https://www.hemkop.se/produkt/mellanmjolk-langre-hallbarhet-1-5procent-101233933_ST"
    }
  ],
  "query": "mjölk",
  "sort": "relevance",
  "sorts": [
    {
      "code": "relevance",
      "name": "Relevans"
    }
  ],
  "spelling_suggestion": null,
  "suggestions": [
    "mjölk"
  ],
  "total_pages": 6,
  "total_results": 160
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].code` | Unique product identifier string used to look up detailed product information. |
| `products[].name` | Full product title including packaging or fat content details. |
| `products[].price_value` | Current sale price formatted as a numeric float in SEK. |
| `products[].compare_price` | Comparison unit price formatted as a string including currency, such as '11,63 kr'. |
| `products[].compare_price_unit` | The unit of measure for the comparison price, such as 'l' for liters or 'kg' for kilograms. |
| `products[].out_of_stock` | Boolean flag indicating whether the item is unavailable for purchase. |
| `products[].labels[]` | List of string identifiers for certifications and origin badges, such as 'krav' or 'from_sweden'. |
| `total_results` | Total count of products matching the search query across all pages. |
| `next_page` | Zero-based index of the next page of results, or null if on the last page. |
| `suggestions[]` | Array of alternative or related search query strings in Swedish. |

### Notes

- Queries should be submitted in Swedish (e.g., 'mjölk', 'ost') for accurate results.
- Pagination is zero-based via the `page` parameter, with page size defaulting to 30 items.
- You can use the retrieved `products[].code` to fetch complete nutritional and package details via [hemkop-se/get-product](get-product.md).
- Data comes from Hemköp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hemkop-se/search-products.json`](../../../catalog/models/hemkop-se/search-products.json) · Store page: https://www.sandbase.ai/model/hemkop-se/search-products
