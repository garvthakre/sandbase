# Tweakers Pricewatch Product Search API: pricing, parameters and code examples

`tweakers/search` · data API · Tweakers Pricewatch · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tweakers-pricewatch.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tweakers%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding products sold in the Netherlands and their lowest prices by keyword, then narrowing: call once, pick a category from `categories` and/or values from `filters`, and call again with `category_id`, `filters`…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tweakers%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tweakers%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tweakers/search", "query": "iphone 15"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tweakers/search', {'query': 'iphone 15'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tweakers/search", {
  "query": "iphone 15"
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
	result, err := c.Run(ctx, "tweakers/search", sandbase.Params{
		"query": "iphone 15",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tweakers/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 40 products per page.  |
| `sort` | string |  | Result order (Tweakers' sort menu): most viewed, price low to high, price high to low, user score, newest or oldest available. Default is Tweakers' own order.  |
| `query` | string |  | Search keywords as typed in the Pricewatch search box, e.g. 'iphone 15' or 'rtx 5070'. Optional when category_id is given.  |
| `filters` | object |  | Chosen filters as Tweakers query parameters, passed through untouched: keys are a returned filter's `param`, `min_param` or `max_param`, values one of its `values[].value` (or an array of them for checkbox filters; for…  |
| `max_price` | number |  | Highest price in whole euros (Tweakers' `pa`).  |
| `min_price` | number |  | Lowest price in whole euros (Tweakers' `pi`).  |
| `category_id` | number |  | Pricewatch category id from `categories` (or a category filter value). Reads that category's listing, which offers its specification filters.  |

## Details

This API searches the Dutch price comparison platform Tweakers Pricewatch and returns up to 40 products per page along with available facets and filters. It requires either a search query string, a category identifier, or both. Results include product IDs, names, lowest available prices in EUR, shop counts, and applicable filter parameters for refining subsequent queries.

### Use cases

- Search consumer hardware by keyword to retrieve current minimum market prices across Dutch retailers.
- Browse product listings within a specific category using category IDs returned from initial keyword searches.
- Refine broad product catalogs using dynamically returned specification and price filters.
- Discover product IDs to pass to the product details endpoint for individual retailer offers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tweakers/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "iphone 15"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | No | Pricewatch category id from `categories` (or a category filter value). Reads that category's listing, which offers its specification filters. |
| `filters` | object | No | Chosen filters as Tweakers query parameters, passed through untouched: keys are a returned filter's `param`, `min_param` or `max_param`, values one of its `values[].value` (or an array of them for checkbox filters; for range filters any value on the filter's scale). Example: {"b": ["122", "1006"], "f764": "13263", "i763": "6.1"}. |
| `max_price` | number | No | Highest price in whole euros (Tweakers' `pa`). |
| `min_price` | number | No | Lowest price in whole euros (Tweakers' `pi`). |
| `page` | number | No | Result page, 40 products per page. |
| `query` | string | No | Search keywords as typed in the Pricewatch search box, e.g. 'iphone 15' or 'rtx 5070'. Optional when category_id is given. |
| `sort` | string | No | Result order (Tweakers' sort menu): most viewed, price low to high, price high to low, user score, newest or oldest available. Default is Tweakers' own order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category_id": 1010,
      "count": 24,
      "name": "Opladers"
    }
  ],
  "category_id": null,
  "count": 40,
  "country": "NL",
  "currency": "EUR",
  "filters": [
    {
      "id": "priceFilter",
      "label": "Prijs",
      "max_param": "pa",
      "min_param": "pi",
      "param": null,
      "type": "range",
      "values": [
        {
          "count": null,
          "label": "Prijsloos",
          "value": "-1"
        }
      ],
      "values_truncated": false
    }
  ],
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798477272950,
  "page": 1,
  "query": "iphone 15",
  "results": [
    {
      "image_url": "https://tweakers.net/i/NWT757ap4gPDZYl3Nzzk_Yxf54Q=/fit-in/84x63/filters:strip_icc():fill(white):strip_exif()/i/2006486222.jpeg?f=thumbsmall",
      "lowest_price": 36.95,
      "lowest_price_refurbished": false,
      "name": "i-Blason IPHONE 15 PRO 6.1 INCH UNICORN BEETLE MAG XT MAGSAFE CASE (iPhone 15 Pro) Zwart",
      "product_id": 2048498,
      "rating": null,
      "review_count": 0,
      "shop_count": 2,
      "specs_summary": "Soft case (TPU) • Apple compatible",
      "tested": false,
      "url": "https://tweakers.net/pricewatch/2048498/i-blason-iphone-15-pro-61-inch-unicorn-beetle-mag-xt-magsafe-case-iphone-15-pro-zwart.html"
    }
  ],
  "url": "https://tweakers.net/pricewatch/zoeken/?keyword=iphone+15"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].product_id` | Unique numeric identifier for the product on Tweakers Pricewatch. |
| `results[].name` | Full display name of the product, including model and variant details. |
| `results[].lowest_price` | Lowest available offer price for the product, represented in EUR. |
| `results[].shop_count` | Number of retailers currently offering the product. |
| `results[].specs_summary` | Bullet-delimited string summarizing key technical specifications or features. |
| `categories[].category_id` | Category identifier that can be supplied in the `category_id` parameter to isolate results. |
| `filters[].min_param` | Query parameter key used by Tweakers for setting the lower bound of a range filter. |
| `filters[].values[].value` | Exact value string to pass inside the `filters` object to activate this option. |
| `has_more` | Boolean flag indicating whether additional pages of results are available. |

### Notes

- At least one of `query` or `category_id` must be provided; supplying a `category_id` exposes category-specific technical specification filters in the response.
- Pagination is controlled via the `page` parameter up to a maximum of 50, returning 40 items per page.
- The `filters` object expects keys matching a filter's `param`, `min_param`, or `max_param` mapped to selected `values[].value` strings or arrays of strings.
- You can pass `results[].product_id` to [tweakers/product](product.md) to inspect per-shop pricing, availability, and delivery conditions.
- Data comes from Tweakers Pricewatch and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tweakers/search.json`](../../../catalog/models/tweakers/search.json) · Store page: https://www.sandbase.ai/model/tweakers/search
