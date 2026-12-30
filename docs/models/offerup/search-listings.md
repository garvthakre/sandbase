# OfferUp Search Listings API: pricing, parameters and code examples

`offerup/search-listings` · data API · OfferUp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/offerup.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=offerup%2Fsearch-listings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find local used items: pass the query, the coordinates of the place to search around and optional filters; take listing_id into `listing` to verify availability and read the full record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fsearch-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fsearch-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "offerup/search-listings", "latitude": 47.608013, "longitude": -122.335167}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('offerup/search-listings', {'latitude': 47.608013, 'longitude': -122.335167})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("offerup/search-listings", {
  "latitude": 47.608013,
  "longitude": -122.335167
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
	result, err := c.Run(ctx, "offerup/search-listings", sandbase.Params{
		"latitude": 47.608013,
		"longitude": -122.335167,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/offerup/search-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort order as OfferUp names it: best_match, -posted (newest first), distance (closest first), price (low to high), -price (high to low).  |
| `query` | string |  | Free-text search, e.g. `table tennis`. Optional when `category_id` is given.  |
| `latitude` | number | yes | Latitude of the point to search around (OfferUp is US-only).  |
| `condition` | array |  | Condition filter values as OfferUp's condition filter names them (BROKEN is shown as `For parts`).  |
| `longitude` | number | yes | Longitude of the point to search around.  |
| `price_max` | number |  | Maximum price in whole US dollars.  |
| `price_min` | number |  | Minimum price in whole US dollars.  |
| `category_id` | string |  | OfferUp taxonomy id from `categories` (dotted: `6` = Toys, Games & Hobbies, `6.1` = Toys). Sent as the `cid` search parameter. Pattern: ^[0-9]{1,4}(\.[0-9]{1,4}){0,2}$.  |
| `continuation` | string |  | Opaque `continuation` from a previous page of the same search. return it together with the same query, coordinates and filters.  |
| `radius_miles` | number |  | Search radius in miles; the values OfferUp's distance filter offers. 50 is OfferUp's maximum.  |

## Details

Returns one page of OfferUp item listings matching a text query or category near specified geographic coordinates. Accepts search radius, price bounds, item condition, and sort order as optional filters. Each result includes item metadata, pricing in USD, fulfillment options, and a continuation token for fetching subsequent pages.

### Use cases

- Search for specific used goods available for local pickup within a given radius of a US location.
- Monitor newly posted items in a specific OfferUp category by sorting by newest listings.
- Track second-hand market prices for products by querying with minimum and maximum price thresholds.
- Extract listing IDs to retrieve full item details and seller information using the listing endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/offerup/search-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 47.608013, "longitude": -122.335167, "query": "table tennis"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | No | OfferUp taxonomy id from `categories` (dotted: `6` = Toys, Games & Hobbies, `6.1` = Toys). Sent as the `cid` search parameter. Pattern: ^[0-9]{1,4}(\.[0-9]{1,4}){0,2}$. |
| `condition` | array<string> | No | Condition filter values as OfferUp's condition filter names them (BROKEN is shown as `For parts`). |
| `continuation` | string | No | Opaque `continuation` from a previous page of the same search. return it together with the same query, coordinates and filters. |
| `latitude` | number | Yes | Latitude of the point to search around (OfferUp is US-only). |
| `longitude` | number | Yes | Longitude of the point to search around. |
| `price_max` | number | No | Maximum price in whole US dollars. |
| `price_min` | number | No | Minimum price in whole US dollars. |
| `query` | string | No | Free-text search, e.g. `table tennis`. Optional when `category_id` is given. |
| `radius_miles` | number | No | Search radius in miles; the values OfferUp's distance filter offers. 50 is OfferUp's maximum. |
| `sort` | string | No | Sort order as OfferUp names it: best_match, -posted (newest first), distance (closest first), price (low to high), -price (high to low). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applied_query": null,
  "category_id": null,
  "continuation": "H4sIAAAAAAAAAI1WTY9ctxH8K8ac1QDJJpukboq0MgTIlmHJh8ArLJpkczPQemYyH7FlY_-7i7MKYjs55LT73jT7o6q6-H7bnEyP_R_v7XTa7ndvxub55oTnXv2cs7bGrLFVa8UV18bsHPoMs2yefTn42my8v...",
  "count": 49,
  "currency": "USD",
  "filters": [
    {
      "lower_bound": null,
      "name": "DISTANCE",
      "options": [
        {
          "default": false,
          "label": "5 miles",
          "selected": false,
          "value": "5"
        }
      ],
      "title": "Local distance",
      "type": "slider",
      "upper_bound": null
    }
  ],
  "latitude": 47.608013,
  "listings": [
    {
      "condition_text": null,
      "flags": [
        "LOCAL_PICKUP"
      ],
      "image_url": "https://images.offerup.com/yFyXw7IJmldnNKuB0zXirU1Tyk0=/250x333/9f0d/9f0d8f42243245f0b7bbe087709cc2e5.jpg",
      "is_firm_price": null,
      "listing_id": "6b13d9b9-acc5-3a22-bea5-127b5f992e88",
      "location_name": "Auburn, WA",
      "price": "75",
      "price_amount": 75,
      "title": "Ping Pong Table",
      "url": "https://offerup.com/item/detail/6b13d9b9-acc5-3a22-bea5-127b5f992e88",
      "vehicle_miles": null
    }
  ],
  "longitude": -122.335167,
  "observed_at_ms": 1798477217335,
  "query": "table tennis",
  "radius_miles": 30,
  "skipped_tiles": 1,
  "sort": "best_match",
  "suggested_query": null,
  "url": "https://offerup.com/search?q=table+tennis&radius=30"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of listings returned on the current page. |
| `continuation` | Opaque pagination cursor string to pass into subsequent requests to retrieve the next page of results, or null when results are exhausted. |
| `listings[].listing_id` | The UUID of the listing, used to look up full item details. |
| `listings[].title` | The listing title as entered by the seller. |
| `listings[].price_amount` | The item price as an integer amount in US dollars. |
| `listings[].location_name` | The city and state where the item is located. |
| `listings[].flags[]` | Fulfillment methods available for the item, such as LOCAL_PICKUP or SHIPPING. |
| `listings[].url` | The public web URL for the item detail page on OfferUp. |
| `filters[].options[].value` | The parameter value accepted by the search endpoint for a specific filter choice. |

### Notes

- Latitude and longitude coordinates are required and must represent locations within the United States.
- To paginate, pass the string from `continuation` into the `continuation` parameter alongside the exact same query, coordinates, and filters from the initial request.
- Category taxonomy IDs can be discovered using [offerup/categories](categories.md).
- Pass `listings[].listing_id` into [offerup/listing](listing.md) to retrieve complete item descriptions, seller profiles, and availability status.
- Data comes from OfferUp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/offerup/search-listings.json`](../../../catalog/models/offerup/search-listings.json) · Store page: https://www.sandbase.ai/model/offerup/search-listings
