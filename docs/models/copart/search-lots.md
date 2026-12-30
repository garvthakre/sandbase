# Copart Search Lots API: pricing, parameters and code examples

`copart/search-lots` · data API · Copart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/copart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=copart%2Fsearch-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find lots and their lot_number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=copart%2Fsearch-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=copart%2Fsearch-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "copart/search-lots", "make": "Nissan", "model_param": "Armada"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('copart/search-lots', {'make': 'Nissan', 'model_param': 'Armada'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("copart/search-lots", {
  "make": "Nissan",
  "model_param": "Armada"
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
	result, err := c.Run(ctx, "copart/search-lots", sandbase.Params{
		"make": "Nissan",
		"model_param": "Armada",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/copart/search-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string |  | Make as Copart lists it, case-insensitive (e.g. `Nissan`, `Mercedes-Benz`).  |
| `page` | number |  | 0-based page.  |
| `size` | number |  | Lots per page (Copart's web app uses 20, 50 and 100; 50 is the maximum here).  |
| `sort` | string |  | `auction_date`: lots with a scheduled sale first, soonest sale first (Copart's default for filtered searches). `relevance`: Copart's free-text ordering.  |
| `query` | string |  | Free text: keywords, a lot number or a VIN fragment. Omit for a pure filter search.  |
| `damage` | string |  | Primary damage: a Copart code (`DAMAGECODE_RR`) or its label (`Rear End`, `Front End`, `Side`, `Hail`, `Water/Flood`, `Rollover`, `Minor Dent/Scratches`, `Mechanical`, `Undercarriage`, `Vandalism`, `Top/Roof`, `Burn`,…  |
| `location` | string |  | Yard name exactly as Copart lists it, e.g. `TX - DALLAS SOUTH` (see locations or a lot's yard_name).  |
| `year_max` | number |  | Year max.  |
| `year_min` | number |  | Year min.  |
| `buy_it_now` | boolean |  | true: only lots with a Buy It Now price.  |
| `model_group` | string |  | Model group (`lmg`), e.g. `F150` covering every F-150 trim.  |
| `model_param` | string |  | Model as Copart lists it (e.g. `Armada`, `Silverado 1500`).  |
| `raw_filters` | object |  | Advanced: Copart facet filters as returned in `facets[].values[].query`, keyed by the facet key (e.g. {"PRID": ["damage_type_code:DAMAGECODE_RR"], "LOC": ["yard_name:\"TX - DALLAS SOUTH\""]}). Keys are 2-10 upper-case…  |
| `title_group` | string |  | Title group: a code (`TITLEGROUP_C`) or its label (`Clean Title`, `Salvage Title`, `Non Repairable`).  |
| `odometer_max` | number |  | Odometer max.  |
| `odometer_min` | number |  | Odometer min.  |
| `vehicle_type` | string |  | Vehicle type: a code (`VEHTYPE_V`) or a home-page label (`Automobiles`, `Pickup Trucks`, `Motorcycles`, `Boats`, `RVs`, `Heavy Duty Trucks`, `Trailers`, ...; see categories).  |
| `run_and_drive` | boolean |  | true: only lots Copart marks Run and Drive.  |
| `include_facets` | boolean |  | Also return Copart's facet counts for this result set (years, damage types, yards, models, sale dates, ...). Adds roughly 20-40 KB.  |

## Details

This API searches US Copart auction inventory using structured filters such as make, model, year, damage, title status, and yard location, or via free-text queries like VIN fragments and keywords. It returns a paginated list of vehicle lots containing bid amounts, odometer readings, estimated retail values, damage classifications, and auction scheduling. It can also return facet counts to help build dynamic search filters.

### Use cases

- Find active auction lots matching a specific vehicle make, model, and year range.
- Filter salvage inventory by primary damage type and yard location for parts sourcing.
- Identify vehicles eligible for immediate purchase using the Buy It Now filter.
- Retrieve lot numbers for a given VIN fragment to check auction status and estimated values.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/copart/search-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "Nissan", "model_param": "Armada"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buy_it_now` | boolean | No | true: only lots with a Buy It Now price. |
| `damage` | string | No | Primary damage: a Copart code (`DAMAGECODE_RR`) or its label (`Rear End`, `Front End`, `Side`, `Hail`, `Water/Flood`, `Rollover`, `Minor Dent/Scratches`, `Mechanical`, `Undercarriage`, `Vandalism`, `Top/Roof`, `Burn`, `All Over`, `Normal Wear`). |
| `include_facets` | boolean | No | Also return Copart's facet counts for this result set (years, damage types, yards, models, sale dates, ...). Adds roughly 20-40 KB. |
| `location` | string | No | Yard name exactly as Copart lists it, e.g. `TX - DALLAS SOUTH` (see locations or a lot's yard_name). |
| `make` | string | No | Make as Copart lists it, case-insensitive (e.g. `Nissan`, `Mercedes-Benz`). |
| `model_param` | string | No | Model as Copart lists it (e.g. `Armada`, `Silverado 1500`). |
| `model_group` | string | No | Model group (`lmg`), e.g. `F150` covering every F-150 trim. |
| `odometer_max` | number | No | Odometer max. |
| `odometer_min` | number | No | Odometer min. |
| `page` | number | No | 0-based page. |
| `query` | string | No | Free text: keywords, a lot number or a VIN fragment. Omit for a pure filter search. |
| `raw_filters` | object | No | Advanced: Copart facet filters as returned in `facets[].values[].query`, keyed by the facet key (e.g. {"PRID": ["damage_type_code:DAMAGECODE_RR"], "LOC": ["yard_name:\"TX - DALLAS SOUTH\""]}). Keys are 2-10 upper-case letters; values are arrays of Solr filter strings up to 200 characters. Merged with the structured filters. |
| `run_and_drive` | boolean | No | true: only lots Copart marks Run and Drive. |
| `size` | number | No | Lots per page (Copart's web app uses 20, 50 and 100; 50 is the maximum here). |
| `sort` | string | No | `auction_date`: lots with a scheduled sale first, soonest sale first (Copart's default for filtered searches). `relevance`: Copart's free-text ordering. |
| `title_group` | string | No | Title group: a code (`TITLEGROUP_C`) or its label (`Clean Title`, `Salvage Title`, `Non Repairable`). |
| `vehicle_type` | string | No | Vehicle type: a code (`VEHTYPE_V`) or a home-page label (`Automobiles`, `Pickup Trucks`, `Motorcycles`, `Boats`, `RVs`, `Heavy Duty Trucks`, `Trailers`, ...; see categories). |
| `year_max` | number | No | Year max. |
| `year_min` | number | No | Year min. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applied_filters": [
    {
      "key": "MAKE",
      "query": "lot_make_desc:\"NISSAN\""
    }
  ],
  "count": 20,
  "country": "US",
  "facets": null,
  "lots": [
    {
      "auction_date_ms": 1798470000000,
      "auction_name": "NC - CHINA GROVE",
      "auction_time": "10:00:00",
      "auction_time_zone": "EST",
      "body_style": "4DR SPORT UTILITY",
      "color": "WHITE",
      "condition": "ENHANCED VEHICLES",
      "currency": "USD",
      "current_bid": 300,
      "cylinders": "8",
      "drive": "4X4 W/REAR WHEEL DRV",
      "engine": "5.6L 8",
      "estimated_retail_value": 8082,
      "features": [
        "Hot Items"
      ],
      "fuel_type": "GAS",
      "has_keys": "NO",
      "highlights": [
        "CERT-E"
      ],
      "location_city": "CHINA GROVE",
      "location_country": "USA",
      "location_state": "NC",
      "lot_number": "63618916",
      "lot_status": "O",
      "make": "NISSAN",
      "model": "ARMADA",
      "model_group": "ARMADA",
      "odometer": 0,
      "odometer_status": "NOT ACTUAL",
      "primary_damage": "FRONT END",
      "repair_cost": 0,
      "sale_status": "Pure Sale",
      "secondary_damage": "SIDE",
      "seller_brand": "COPART",
      "thumbnail_url": "https://cs.copart.com/v1/AUTH_svc.pdoc00001/lpp/0826/046a8f5ed3774d32b41b553ba5798c61_thb.jpg",
      "title": "2015 NISSAN ARMADA PLATINUM",
      "title_description": "SALVAGE CERTIFICATE OF TITLE",
      "title_group": "SALVAGE TITLE",
      "title_group_code": "TITLEGROUP_S",
      "transmission": "AUTOMATIC",
      "trim": "PLATINUM",
      "url": "https://www.copart.com/lot/63618916/salvage-2015-nissan-armada-platinum-nc-china-grove"
    }
  ],
  "next_page": 1,
  "observed_at_ms": 1798478641854,
  "page": 0,
  "query": null,
  "size": 20,
  "total": 614
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of lots matching the search criteria across all pages. |
| `next_page` | Zero-based index for the next page of results, or null on the final page. |
| `lots[].lot_number` | Copart identifier for the vehicle lot. |
| `lots[].auction_date_ms` | Scheduled sale date and time as a Unix timestamp in milliseconds. |
| `lots[].current_bid` | Current highest bid placed on the lot in the lot's currency. |
| `lots[].estimated_retail_value` | Estimated pre-accident retail replacement value in USD. |
| `lots[].odometer` | Recorded odometer reading as an integer. |
| `lots[].primary_damage` | Primary damage reported for the vehicle, such as FRONT END or HAIL. |
| `lots[].secondary_damage` | Secondary damage reported for the vehicle, or null if none is recorded. |
| `lots[].yard_name` | Name of the Copart auction facility storing the vehicle, prefixed by state. |

### Notes

- Pagination is zero-based via the `page` parameter, and the `size` parameter allows up to 50 lots per request.
- The `damage` request parameter filters exclusively by primary damage; secondary damage can only be verified within the lot response objects.
- Use the returned `lots[].lot_number` with [copart/lot](lot.md) to get full vehicle details or [copart/lot-images](lot-images.md) to retrieve photo galleries.
- Data comes from Copart and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/copart/search-lots.json`](../../../catalog/models/copart/search-lots.json) · Store page: https://www.sandbase.ai/model/copart/search-lots
