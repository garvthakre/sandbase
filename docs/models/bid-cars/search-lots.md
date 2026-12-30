# bid.cars Search Lots API: pricing, parameters and code examples

`bid-cars/search-lots` · data API · bid.cars · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bid-cars.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bid-cars%2Fsearch-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or filter lots currently at auction; find the lot id or VIN for `get_lot` and `similar_sold_lots`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bid-cars%2Fsearch-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bid-cars%2Fsearch-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bid-cars/search-lots"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bid-cars/search-lots', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bid-cars/search-lots", {});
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
	result, err := c.Run(ctx, "bid-cars/search-lots", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bid-cars/search-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string |  | Make as listed by `makes_models` (e.g. `BMW`); default `All`.  |
| `page` | number |  | 1-based page of 50 lots (default 1).  |
| `limit` | number |  | Return at most this many lots from the page (the site always serves 50 per page; the rest of the page is dropped). Pagination is unaffected.  |
| `query` | string |  | Free-text search (`search-type=typing`): make/model/type words, a VIN or a lot number. `auction_type`, `status`, `year_from`/`year_to`, `estimated_min`/`estimated_max`, `loss_type`, `fuel_type`, `body_style` and…  |
| `status` | string |  | Site status filter: All (default), Active (pre-bid open), Live (auction in progress), Ended (finished today), Fast-buy (Buy Now lots).  |
| `year_to` | number |  | Model year upper bound (default 2027).  |
| `order_by` | string |  | Site sort key (filter mode); omitted means the site's default order (sale date).  |
| `fuel_type` | string |  | Site fuel-type filter value (Diesel, Electric, Hybrid).  |
| `loss_type` | string |  | Site loss-type filter value (Biohazard, Fire, Hail, Mechanical, Repossession, Theft, Vandalized, Water).  |
| `year_from` | number |  | Model year lower bound (default 1900).  |
| `body_style` | string |  | Site body-style filter value (Sedan, SUV, Pickup, Hatchback, Coupe, Minivan, Crossover, Convertible, Cargo-Van, Van, Wagon).  |
| `model_param` | string |  | Model as listed by `makes_models` (e.g. `3 Series`); default `All`. Requires `make`.  |
| `auction_type` | string |  | Source auction house (default All).  |
| `continuation` | string |  | Continuation from a previous call (`next_cursor`): the next page number. Overrides `page`. Pattern: ^[0-9]{1,4}$.  |
| `vehicle_type` | string |  | Site vehicle type for filter mode, as the site spells it: Automobile (default), Motorcycle, Atv, Personal-watercraft, Snowmobile, Trailer, Truck, Boat, ... Not combinable with `query` (the site ignores it there).  |
| `estimated_max` | number |  | Upper bound of the site's estimated value (USD).  |
| `estimated_min` | number |  | Lower bound of the site's estimated value (USD).  |

## Details

Returns a paginated list of active auction lots from bid.cars, with up to 50 lots per page. It accepts either free-text searches such as VINs and lot numbers, or structured attributes like make, model, year range, and auction house. Every record provides core lot identifiers, bidding status, vehicle specifications, valuation ranges, and image URLs.

### Use cases

- Search for live or upcoming salvage auction listings by specific VIN or lot number.
- Filter active inventory by make, model, year range, and loss type to monitor market availability.
- Retrieve lot identifiers needed to inspect full lot details via [bid-cars/get-lot](get-lot.md).
- Find vehicles with fast-buy options or specific run-and-drive conditions across IAAI and Copart.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bid-cars/search-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_type` | string | No | Source auction house (default All). |
| `body_style` | string | No | Site body-style filter value (Sedan, SUV, Pickup, Hatchback, Coupe, Minivan, Crossover, Convertible, Cargo-Van, Van, Wagon). |
| `continuation` | string | No | Continuation from a previous call (`next_cursor`): the next page number. Overrides `page`. Pattern: ^[0-9]{1,4}$. |
| `estimated_max` | number | No | Upper bound of the site's estimated value (USD). |
| `estimated_min` | number | No | Lower bound of the site's estimated value (USD). |
| `fuel_type` | string | No | Site fuel-type filter value (Diesel, Electric, Hybrid). |
| `limit` | number | No | Return at most this many lots from the page (the site always serves 50 per page; the rest of the page is dropped). Pagination is unaffected. |
| `loss_type` | string | No | Site loss-type filter value (Biohazard, Fire, Hail, Mechanical, Repossession, Theft, Vandalized, Water). |
| `make` | string | No | Make as listed by `makes_models` (e.g. `BMW`); default `All`. |
| `model_param` | string | No | Model as listed by `makes_models` (e.g. `3 Series`); default `All`. Requires `make`. |
| `order_by` | string | No | Site sort key (filter mode); omitted means the site's default order (sale date). |
| `page` | number | No | 1-based page of 50 lots (default 1). |
| `query` | string | No | Free-text search (`search-type=typing`): make/model/type words, a VIN or a lot number. `auction_type`, `status`, `year_from`/`year_to`, `estimated_min`/`estimated_max`, `loss_type`, `fuel_type`, `body_style` and `order_by` may be combined with it (only the filters given are sent, none of the filter-mode defaults). `vehicle_type`, `make` and `model` cannot: the site ignores them on a typed query, so they are `invalid_input` here; put the words in `query` or use filter mode. |
| `status` | string | No | Site status filter: All (default), Active (pre-bid open), Live (auction in progress), Ended (finished today), Fast-buy (Buy Now lots). |
| `vehicle_type` | string | No | Site vehicle type for filter mode, as the site spells it: Automobile (default), Motorcycle, Atv, Personal-watercraft, Snowmobile, Trailer, Truck, Boat, ... Not combinable with `query` (the site ignores it there). |
| `year_from` | number | No | Model year lower bound (default 1900). |
| `year_to` | number | No | Model year upper bound (default 2027). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "US",
  "currency": "USD",
  "filters": {
    "auction_type": "All",
    "make": "All",
    "model": "All",
    "order_by": null,
    "status": "All",
    "vehicle_type": "Automobile",
    "year_from": 1900,
    "year_to": 2027
  },
  "from": 1,
  "lots": [
    {
      "bid_closes": "Mon 28 Dec, 15:30 GMT+1",
      "buy_now_price_usd": null,
      "current_bid_usd": 825,
      "engine": "2.0L, 4 cyl., 228HP",
      "estimated_max_usd": 3900,
      "estimated_min_usd": 1700,
      "final_bid_usd": 21650,
      "has_360_view": true,
      "has_video": false,
      "image": "https://images.bid.cars/046942777_6b2e414874296/2017-BMW-X1-WBXHT3C3XH5F83859-1.jpg",
      "images": [
        "https://pluto.bid.car/0-46942777/2017-BMW-X1-WBXHT3C3XH5F83859-1.jpg"
      ],
      "location": "Elkton (MD)",
      "loss_type": "Other",
      "lot": "0-46942777",
      "name": "2017 BMW X1, Xdrive28I",
      "odometer_mi": 234915,
      "primary_damage": "Normal wear / tear",
      "sale_document": "Clear (Pennsylvania)",
      "seller": "Non-insurance Company",
      "seller_trusted": false,
      "sold_before": false,
      "source": "IAAI",
      "start_code": "Run / Drive",
      "status": "ended",
      "tag": "2017-BMW-X1-WBXHT3C3XH5F83859",
      "time_left": "0",
      "time_left_seconds": 0,
      "title_has_lien": false,
      "url": "https://bid.cars/en/lot/0-46942777/2017-BMW-X1-WBXHT3C3XH5F83859",
      "vehicle_type": "Automobile",
      "video_url": null,
      "vin": "WBXHT3C3XH5F83859"
    }
  ],
  "mode": "filters",
  "next_page": 2,
  "observed_at_ms": 1798476070184,
  "page": 1,
  "per_page": 50,
  "result_count": 50,
  "to": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lots[].lot` | The unique lot identifier prefixed by source type (0 for IAAI stock numbers, 1 for Copart lot numbers). |
| `lots[].vin` | The 17-character Vehicle Identification Number. |
| `lots[].current_bid_usd` | The current pre-bid amount in USD. |
| `lots[].estimated_min_usd` | Lower bound of the estimated value range in USD. |
| `lots[].estimated_max_usd` | Upper bound of the estimated value range in USD. |
| `lots[].odometer_mi` | Recorded vehicle odometer reading in miles. |
| `lots[].start_code` | Operational status reported by the auction yard, such as 'Run / Drive' or 'Stationary'. |
| `lots[].location` | Auction yard location formatted as City and two-letter state code in parentheses. |
| `lots[].images[]` | List of direct URLs to vehicle auction photographs. |
| `next_page` | The integer page number to supply for fetching the next set of results, or null when on the final page. |

### Notes

- When using the free-text `query` parameter, do not combine it with `vehicle_type`, `make`, or `model_param`, as the search engine ignores them; valid make and model values for filter mode can be retrieved using [bid-cars/makes-models](makes-models.md).
- Each page always serves up to 50 lots, but setting `limit` truncates the returned list without altering pagination cursors.
- Paginate by setting `page` or by passing the value of `next_page` into the `continuation` parameter; requesting a page beyond the final results returns an empty `lots` array.
- Data comes from bid.cars and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bid-cars/search-lots.json`](../../../catalog/models/bid-cars/search-lots.json) · Store page: https://www.sandbase.ai/model/bid-cars/search-lots
