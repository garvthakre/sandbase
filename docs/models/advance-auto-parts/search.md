# Advance Auto Parts Catalog Search API: pricing, parameters and code examples

`advance-auto-parts/search` · data API · Advance Auto Parts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/advance-auto-parts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=advance-auto-parts%2Fsearch#inspect)

**Price:** $0.01 per call · **Modes:** sync

Search Advance Auto Parts catalog listings by keyword, part number, or vehicle specification, returning pricing, stock availability, and delivery options for specific store locations.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=advance-auto-parts%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=advance-auto-parts%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "advance-auto-parts/search", "q": "Mobil 1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('advance-auto-parts/search', {'q': 'Mobil 1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("advance-auto-parts/search", {
  "q": "Mobil 1"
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
	result, err := c.Run(ctx, "advance-auto-parts/search", sandbase.Params{
		"q": "Mobil 1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/advance-auto-parts/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Parameter defines the search query. You can use anything that you would use in a regular Advance Auto Parts search: a part name, a brand, a part number, or a vehicle with a part (e.g., oil filter, Mobil 1, PH3614, or…  |
| `page` | string |  | Value is used to get results on a specific page. (e.g., 1 (default) is the first page of results, 2 is the 2nd page of results, 3 is the 3rd page of results, etc.). Advance Auto Parts returns up to 18 results per page.  |
| `sort` | string |  | Parameter defines the sorting of the results. It defaults to best_match. Available options: best_match - Best match (default) most_popular - Most popular top_rated - Top rated price_low_to_high - Price (low to high)…  |
| `store_id` | string |  | Parameter defines the Advance Auto Parts store to get the prices and the store pickup availability from. It's the store number shown on the store's page (e.g., 4710 for Store # 4710 at…  |

## Details

This endpoint returns product listings, localized inventory, and fulfillment methods from Advance Auto Parts. Users query items using a text query, part number, or brand name, with an optional store identifier to inspect local pickup and delivery options. Responses include item attributes, user ratings, warranty terms, and pricing.

### Use cases

- Check localized part availability and in-store pickup readiness across retail branches.
- Monitor retail part prices and delivery options against competing automotive stores.
- Map interchangeable part numbers when specific original replacement parts are discontinued.
- Aggregate customer review scores and warranty coverage for automotive lubricants and hardware.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/advance-auto-parts/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "Mobil 1", "store_id": "8319"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Parameter defines the search query. You can use anything that you would use in a regular Advance Auto Parts search: a part name, a brand, a part number, or a vehicle with a part (e.g., oil filter, Mobil 1, PH3614, or 2015 Toyota Camry brake pads). **Most part names lead to a category of products (e.g., oil filter leads to Oil Filter), returned in search_information.category. Part numbers that Advance Auto Parts doesn't sell return the parts that replace them, with search_information.interchangeable_parts.** |
| `store_id` | string | No | Parameter defines the Advance Auto Parts store to get the prices and the store pickup availability from. It's the store number shown on the store's page (e.g., 4710 for Store # 4710 at https://stores.advanceautoparts.com/nc/raleigh/3922-western-blvd). It defaults to 8319, a store in Chicago, IL. The same day delivery availability is for the store's ZIP code. |
| `sort` | string | No | Parameter defines the sorting of the results. It defaults to best_match. Available options: best_match - Best match (default) most_popular - Most popular top_rated - Top rated price_low_to_high - Price (low to high) price_high_to_low - Price (high to low) brand_a_to_z - Brand (A-Z) brand_z_to_a - Brand (Z-A) |
| `page` | string | No | Value is used to get results on a specific page. (e.g., 1 (default) is the first page of results, 2 is the 2nd page of results, 3 is the 3rd page of results, etc.). Advance Auto Parts returns up to 18 results per page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "organic_results": [
    {
      "brand": "Mobil 1",
      "delivery": {
        "availability": "Standard Delivery Available",
        "extracted_free_delivery_threshold": 35.0,
        "free_delivery_threshold": "$35"
      },
      "excluded_from_discounts": true,
      "extracted_price": 46.99,
      "link": "https://shop.advanceautoparts.com/p/mobil-1-high-mileage-full-synthetic-motor-oil-5w-30-5-quart-120769/11153436-P",
      "part_number": "120769",
      "pickup": {
        "availability": "Pickup in 30 mins",
        "extracted_price": 0.0,
        "price": "Free",
        "store_address": "2604 N Elston Ave, Chicago, IL"
      },
      "price": "$46.99",
      "product_id": "11153436",
      "rating": 4.9,
      "reviews": 1529,
      "same_day_delivery": {
        "availability": "Not available in 60647",
        "extracted_price": 8.99,
        "price": "$8.99",
        "zip_code": "60647"
      },
      "thumbnail": "https://shop.advanceautoparts.com/wcsstore/CVWEB/staticproductimage/13630/large/11153436_mbi_120769_pri_larg.jpg",
      "title": "Mobil 1 High Mileage Full Synthetic Motor Oil 5W-30, 5 Quart",
      "warranty": "30 Day Warranty"
    }
  ],
  "search_information": {
    "query_displayed": "mobil 1",
    "total_results": 165
  },
  "search_metadata": {
    "advance_auto_parts_url": "https://shop.advanceautoparts.com/web/SearchResults?searchTerm=Mobil+1",
    "created_at": "2026-12-27 18:33:43 UTC",
    "id": "6b315a074bd8579447719855",
    "json_endpoint": "https://serpapi.com/searches/otbeS9Dqmqh9gG_vk7wwCKjYj7tcQ_Z3w7ldsBddziw/6b315a074bd8579447719855.json",
    "markdown_endpoint": "https://serpapi.com/searches/otbeS9Dqmqh9gG_vk7wwCKjYj7tcQ_Z3w7ldsBddziw/6b315a074bd8579447719855.md",
    "prettify_html_file": "https://serpapi.com/searches/otbeS9Dqmqh9gG_vk7wwCKjYj7tcQ_Z3w7ldsBddziw/6b315a074bd8579447719855.prettify",
    "processed_at": "2026-12-27 18:33:43 UTC",
    "raw_html_file": "https://serpapi.com/searches/otbeS9Dqmqh9gG_vk7wwCKjYj7tcQ_Z3w7ldsBddziw/6b315a074bd8579447719855.html",
    "status": "Success",
    "total_time_taken": 1.95
  },
  "search_parameters": {
    "engine": "advance_auto_parts",
    "q": "Mobil 1",
    "store_id": "8319"
  },
  "serpapi_pagination": {
    "current": 1,
    "next": "https://serpapi.com/search.json?engine=advance_auto_parts&page=2&q=Mobil+1&store_id=8319",
    "other_pages": {
      "2": "https://serpapi.com/search.json?engine=advance_auto_parts&page=2&q=Mobil+1&store_id=8319",
      "3": "https://serpapi.com/search.json?engine=advance_auto_parts&page=3&q=Mobil+1&store_id=8319",
      "4": "https://serpapi.com/search.json?engine=advance_auto_parts&page=4&q=Mobil+1&store_id=8319",
      "5": "https://serpapi.com/search.json?engine=advance_auto_parts&page=5&q=Mobil+1&store_id=8319"
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `organic_results[].title` | The full product name and specification description. |
| `organic_results[].part_number` | The manufacturer or retailer part number assigned to the item. |
| `organic_results[].extracted_price` | The current retail cost of the product as a numeric value. |
| `organic_results[].pickup.availability` | The in-store pickup status and estimated preparation time at the selected location. |
| `organic_results[].same_day_delivery.availability` | The availability status of immediate same-day delivery for the store's postal code. |
| `organic_results[].delivery.free_delivery_threshold` | The minimum order amount required to qualify for free standard delivery. |
| `organic_results[].rating` | The average customer review rating score on a scale up to 5.0. |
| `organic_results[].warranty` | The manufacturer or retailer warranty period attached to the item. |
| `search_information.total_results` | The total count of matching products found for the search query. |

### Notes

- Pagination delivers up to 18 product results per page via the page parameter.
- Results default to store ID 8319 in Chicago, IL if no specific store identifier is passed.
- Searches using standard part terms map to broader categories, while missing part numbers return interchangeable substitutes.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/advance-auto-parts/search.json`](../../../catalog/models/advance-auto-parts/search.json) · Store page: https://www.sandbase.ai/model/advance-auto-parts/search
