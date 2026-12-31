# willhaben Property Search API: pricing, parameters and code examples

`willhaben-at/search-homes` · data API · willhaben · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/willhaben.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=willhaben-at%2Fsearch-homes#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding homes to rent or buy in an Austrian town, district or state.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Fsearch-homes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Fsearch-homes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "willhaben-at/search-homes", "home_type": "apartment", "offer": "for_sale"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('willhaben-at/search-homes', {'home_type': 'apartment', 'offer': 'for_sale'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("willhaben-at/search-homes", {
  "home_type": "apartment",
  "offer": "for_sale"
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
	result, err := c.Run(ctx, "willhaben-at/search-homes", sandbase.Params{
		"home_type": "apartment",
		"offer": "for_sale",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/willhaben-at/search-homes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based, 30 listings each. At most 600 pages can be read; narrow the filters to go further.  |
| `sort` | string |  | Default newest. price sorts by asking price or rent. Promoted ads stay on top.  |
| `offer` | string | yes | Buy or rent.  |
| `query` | string |  | Free text, e.g. balkon. Put places, makes and prices in their own fields.  |
| `rooms` | array |  | Results match any.  |
| `home_type` | string | yes | Which willhaben market to search.  |
| `locations` | array |  | willhaben place codes, up to 10; results match any of them. States: 1 Burgenland, 2 Kärnten, 3 Niederösterreich, 4 Oberösterreich, 5 Salzburg, 6 Steiermark, 7 Tirol, 8 Vorarlberg, 900 Wien, 22000 outside Austria.…  |
| `max_price` | number |  | EUR, inclusive: asking price for sale, monthly rent to rent.  |
| `min_price` | number |  | EUR, inclusive: asking price for sale, monthly rent to rent.  |
| `postcodes` | array |  | Austrian postcodes, up to 10, e.g. 2340 for Mödling. Results match any.  |
| `max_area_m2` | number |  | Living area.  |
| `min_area_m2` | number |  | Living area.  |
| `last_48_hours` | boolean |  | true keeps only listings from the last 48 hours.  |

## Details

This API searches real estate listings for apartments and houses on willhaben in Austria for sale or rent. It returns up to 30 matching properties per page with pricing, location, room counts, living area, and preview images based on filters like property type, transaction type, locations, and price ranges.

### Use cases

- Monitor newly published rental apartments in specific Austrian postal codes.
- Track price changes and square-meter costs for houses for sale within a district.
- Aggregate active real estate listings to compare housing supply across Austrian federal states.
- Retrieve listing IDs matching specific criteria to fetch full property descriptions and floor plans.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/willhaben-at/search-homes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"home_type": "apartment", "offer": "for_sale"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `home_type` | string | Yes | Which willhaben market to search. |
| `last_48_hours` | boolean | No | true keeps only listings from the last 48 hours. |
| `locations` | array<string> | No | willhaben place codes, up to 10; results match any of them. States: 1 Burgenland, 2 Kärnten, 3 Niederösterreich, 4 Oberösterreich, 5 Salzburg, 6 Steiermark, 7 Tirol, 8 Vorarlberg, 900 Wien, 22000 outside Austria. District codes (e.g. 317 Mödling, 401 Linz) come from filter_values. Municipality codes also work here: they are the area_code of any home already found, e.g. 31723 Vösendorf. Results match any place in locations and postcodes; places inside one another are refused. |
| `max_area_m2` | number | No | Living area. |
| `max_price` | number | No | EUR, inclusive: asking price for sale, monthly rent to rent. |
| `min_area_m2` | number | No | Living area. |
| `min_price` | number | No | EUR, inclusive: asking price for sale, monthly rent to rent. |
| `offer` | string | Yes | Buy or rent. |
| `page` | number | No | 1-based, 30 listings each. At most 600 pages can be read; narrow the filters to go further. |
| `postcodes` | array<string> | No | Austrian postcodes, up to 10, e.g. 2340 for Mödling. Results match any. |
| `query` | string | No | Free text, e.g. balkon. Put places, makes and prices in their own fields. |
| `rooms` | array<string> | No | Results match any. |
| `sort` | string | No | Default newest. price sorts by asking price or rent. Promoted ads stay on top. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "currency": "EUR",
  "next_page": 2,
  "observed_at_ms": 1798473059131,
  "page": 1,
  "page_count": 600,
  "results": [
    {
      "area_code": "117233",
      "area_m2": 57,
      "floor": null,
      "image_url": "https://cache.willhaben.at/mmo/1/834/945/531_968898768.jpg",
      "is_project": false,
      "listing_id": 834945531,
      "location": {
        "country": "Österreich",
        "place": "Wien, 11. Bezirk, Simmering",
        "postal_code": "1110",
        "state": "Wien"
      },
      "outdoor_areas": [
        "Balkon"
      ],
      "photo_count": 6,
      "previous_price_eur": null,
      "price_eur": 424900,
      "price_per_m2_eur": 7454.3857,
      "price_text": "€ 424.900",
      "price_to_eur": null,
      "promoted": false,
      "property_type": "Wohnung",
      "published_at": "2026-12-28T15:50:24Z",
      "rooms": "3",
      "seller_name": "auritas finanzmanagement gmbh",
      "seller_type": "business",
      "status": "active",
      "title": "3 Zimmer zum Ankommen - mit Balkon und ohne Maklerprovision",
      "url": "https://www.willhaben.at/iad/object?adId=834945531"
    }
  ],
  "total_count": 43840
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of listing items returned in the current response page. |
| `total_count` | The total number of properties matching the search criteria across all pages. |
| `results[].listing_id` | The unique numeric identifier for the willhaben property listing. |
| `results[].price_eur` | The total asking price for sales or total monthly rent for rentals in EUR. |
| `results[].price_per_m2_eur` | The calculated cost per square meter in EUR. |
| `results[].area_m2` | The usable living area of the property in square meters. |
| `results[].rooms` | The total number of rooms in the property as a string. |
| `results[].location.postal_code` | The 4-digit Austrian postal code where the property is located. |
| `results[].outdoor_areas[]` | List of outdoor space features included with the property, such as balcony or terrace. |
| `results[].image_url` | The direct URL to the primary preview photo of the property. |

### Notes

- Pagination uses 1-based indexing returning 30 items per page up to a maximum limit of 600 pages.
- You can specify up to 10 entries in `locations` or `postcodes`, but nested overlapping areas (such as specifying both a district and a municipality inside it) are rejected.
- District place codes for the `locations` filter can be found using the [willhaben-at/filter-values](filter-values.md) endpoint.
- To retrieve full property descriptions, complete image sets, and floor plans for a result, use the [willhaben-at/listing](listing.md) API with the `listing_id`.
- Data comes from willhaben and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/willhaben-at/search-homes.json`](../../../catalog/models/willhaben-at/search-homes.json) · Store page: https://www.sandbase.ai/model/willhaben-at/search-homes
