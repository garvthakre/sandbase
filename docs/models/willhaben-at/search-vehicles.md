# willhaben Search Vehicles API: pricing, parameters and code examples

`willhaben-at/search-vehicles` · data API · willhaben · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/willhaben.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=willhaben-at%2Fsearch-vehicles#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding or comparing cars, caravans and motorhomes for sale in Austria.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Fsearch-vehicles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Fsearch-vehicles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "willhaben-at/search-vehicles", "vehicle_type": "car"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('willhaben-at/search-vehicles', {'vehicle_type': 'car'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("willhaben-at/search-vehicles", {
  "vehicle_type": "car"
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
	result, err := c.Run(ctx, "willhaben-at/search-vehicles", sandbase.Params{
		"vehicle_type": "car",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/willhaben-at/search-vehicles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string |  | willhaben make code: for cars e.g. 1065 VW, 1003 Audi, 1005 BMW, 1036 Mercedes-Benz, 1057 Skoda; for caravans e.g. 230 Hobby, 250 Hymer, 50 Bürstner. Look the rest up with filter_values, filter car_makes or…  |
| `page` | number |  | 1-based, 30 listings each. At most 600 pages can be read; narrow the filters to go further.  |
| `sort` | string |  | Default newest. Promoted ads stay on top.  |
| `fuels` | array |  | Cars only. Results match any.  |
| `query` | string |  | Free text, e.g. panoramadach. Put places, makes and prices in their own fields.  |
| `models` | array |  | Cars only: willhaben model codes of this make, e.g. 2089 VW Arteon. Look them up with filter_values, filter car_models and the make as parent. For caravans, put the model in query.  |
| `max_year` | number |  | First registration.  |
| `min_year` | number |  | First registration.  |
| `locations` | array |  | willhaben place codes, up to 10; results match any of them. States: 1 Burgenland, 2 Kärnten, 3 Niederösterreich, 4 Oberösterreich, 5 Salzburg, 6 Steiermark, 7 Tirol, 8 Vorarlberg, 900 Wien, 22000 outside Austria.…  |
| `max_price` | number |  | EUR, inclusive.  |
| `min_price` | number |  | EUR, inclusive.  |
| `body_types` | array |  | Cars only. Results match any.  |
| `conditions` | array |  | Results match any. Caravans: new, used and demonstration only.  |
| `seller_type` | string |  | Who is selling.  |
| `wheel_drive` | string |  | Cars only.  |
| `max_power_kw` | number |  | Cars only.  |
| `min_power_kw` | number |  | Cars only. 1 kW is 1.36 PS.  |
| `transmission` | string |  | Cars only.  |
| `vehicle_type` | string | yes | caravan covers caravans, motorhomes and camper vans.  |
| `caravan_types` | array |  | Caravans only: caravan is towed, the others are motorhomes. Results match any.  |
| `last_48_hours` | boolean |  | true keeps only listings from the last 48 hours.  |
| `max_mileage_km` | number |  | Max mileage km.  |
| `min_mileage_km` | number |  | Min mileage km.  |

## Details

This API searches new and used cars, caravans, and motorhomes listed on willhaben in Austria. It accepts filter parameters such as vehicle type, make, model codes, price, mileage, first registration year, location, and mechanical specifications. Responses provide paginated summaries containing vehicle details, pricing in EUR, seller classification, location data, and primary image URLs.

### Use cases

- Monitoring used car pricing trends and depreciation by make, model, and mileage across Austrian regions.
- Alerting prospective buyers when motorhomes or caravans matching specific year and price constraints appear on the market.
- Comparing inventory volume and price distribution between private sellers and commercial dealerships.
- Feeding vehicle search aggregators that filter listings by fuel type, transmission, and drive type.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/willhaben-at/search-vehicles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"vehicle_type": "car"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `body_types` | array<string> | No | Cars only. Results match any. |
| `caravan_types` | array<string> | No | Caravans only: caravan is towed, the others are motorhomes. Results match any. |
| `conditions` | array<string> | No | Results match any. Caravans: new, used and demonstration only. |
| `fuels` | array<string> | No | Cars only. Results match any. |
| `last_48_hours` | boolean | No | true keeps only listings from the last 48 hours. |
| `locations` | array<string> | No | willhaben place codes, up to 10; results match any of them. States: 1 Burgenland, 2 Kärnten, 3 Niederösterreich, 4 Oberösterreich, 5 Salzburg, 6 Steiermark, 7 Tirol, 8 Vorarlberg, 900 Wien, 22000 outside Austria. District codes (e.g. 317 Mödling, 401 Linz) come from filter_values. A state together with a district inside it is refused. |
| `make` | string | No | willhaben make code: for cars e.g. 1065 VW, 1003 Audi, 1005 BMW, 1036 Mercedes-Benz, 1057 Skoda; for caravans e.g. 230 Hobby, 250 Hymer, 50 Bürstner. Look the rest up with filter_values, filter car_makes or caravan_makes. |
| `max_mileage_km` | number | No | Max mileage km. |
| `max_power_kw` | number | No | Cars only. |
| `max_price` | number | No | EUR, inclusive. |
| `max_year` | number | No | First registration. |
| `min_mileage_km` | number | No | Min mileage km. |
| `min_power_kw` | number | No | Cars only. 1 kW is 1.36 PS. |
| `min_price` | number | No | EUR, inclusive. |
| `min_year` | number | No | First registration. |
| `models` | array<string> | No | Cars only: willhaben model codes of this make, e.g. 2089 VW Arteon. Look them up with filter_values, filter car_models and the make as parent. For caravans, put the model in query. |
| `page` | number | No | 1-based, 30 listings each. At most 600 pages can be read; narrow the filters to go further. |
| `query` | string | No | Free text, e.g. panoramadach. Put places, makes and prices in their own fields. |
| `seller_type` | string | No | Who is selling. |
| `sort` | string | No | Default newest. Promoted ads stay on top. |
| `transmission` | string | No | Cars only. |
| `vehicle_type` | string | Yes | caravan covers caravans, motorhomes and camper vans. |
| `wheel_drive` | string | No | Cars only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "currency": "EUR",
  "next_page": 2,
  "observed_at_ms": 1798473061124,
  "page": 1,
  "page_count": 600,
  "results": [
    {
      "berths": null,
      "condition": "Gebrauchtwagen",
      "fuel": "Benzin",
      "image_url": "https://cache.willhaben.at/mmo/6/192/341/7356_1187329833.jpg",
      "inspection_valid": true,
      "listing_id": 1923417356,
      "location": {
        "country": "Österreich",
        "place": "Liebenau",
        "postal_code": "8041",
        "state": "Steiermark"
      },
      "make": "VW",
      "mileage_km": 69500,
      "model": "Polo",
      "photo_count": 8,
      "power_kw": 70,
      "previous_price_eur": null,
      "price_eur": 15990,
      "price_text": "€ 15.990",
      "promoted": false,
      "published_at": "2026-12-28T15:50:45Z",
      "seats": 5,
      "seller_name": null,
      "seller_type": "private",
      "status": "active",
      "title": "VW Polo iQ Drive TSI DSG OPF 4-türig",
      "transmission": "Automatik",
      "url": "https://www.willhaben.at/iad/object?adId=1923417356",
      "year": 2019
    }
  ],
  "total_count": 153385
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of vehicle listings returned in the current response page. |
| `page` | Current 1-based page number. |
| `page_count` | Total number of accessible pages for this query, capped at a maximum of 600. |
| `total_count` | Total count of listings matching the search criteria across all pages. |
| `results[].listing_id` | Unique numerical identifier for the listing on willhaben. |
| `results[].price_eur` | Listing price in EUR as an integer. |
| `results[].mileage_km` | Vehicle odometer reading in kilometers. |
| `results[].power_kw` | Engine power output measured in kilowatts (kW). |
| `results[].location.postal_code` | Four-digit Austrian postal code where the vehicle is located. |
| `results[].seller_type` | Classification of the seller, such as 'private'. |

### Notes

- Pagination returns 30 listings per page up to page 600; narrower filters must be used to view listings beyond this threshold.
- Codes for `make`, `models`, and `locations` must be queried using [willhaben-at/filter-values](filter-values.md); supplying unknown codes or combining a state code with an internal district code returns an error.
- Full descriptions, equipment lists, and additional photos are not returned in search results and must be retrieved using [willhaben-at/listing](listing.md).
- Motorcycles, heavy commercial trucks, and auto parts are excluded from this endpoint.
- Data comes from willhaben and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/willhaben-at/search-vehicles.json`](../../../catalog/models/willhaben-at/search-vehicles.json) · Store page: https://www.sandbase.ai/model/willhaben-at/search-vehicles
