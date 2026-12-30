# FINN.no Search Cars API: pricing, parameters and code examples

`finn-no/search-cars` · data API · FINN.no · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finn-no.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finn-no%2Fsearch-cars#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding or pricing used, new or leased cars and vans in Norway.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Fsearch-cars#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Fsearch-cars#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finn-no/search-cars"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finn-no/search-cars', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finn-no/search-cars", {});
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
	result, err := c.Run(ctx, "finn-no/search-cars", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finn-no/search-cars` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based. FINN serves at most 50 pages per search; narrow the filters to go further.  |
| `sort` | string |  | Default newest. closest needs a radius.  |
| `fuels` | array |  | Results match any.  |
| `query` | string |  | Free text matched against the car listing, e.g. panoramatak. Put make and model in models.  |
| `models` | array |  | FINN make or model codes; results match any. Makes: 0.744 Audi, 0.749 BMW, 0.8101 BYD, 0.757 Citroen, 0.818 Volvo; models such as 1.818.7651 (Volvo XC90) and every other make come from filter_values.  |
| `latitude` | number |  | Centre of a radius search; needs longitude and radius_km.  |
| `max_year` | number |  | Model year.  |
| `min_year` | number |  | Model year.  |
| `locations` | array |  | FINN place codes, up to 10; results match any of them. Counties: 0.22042 Agder, 0.20003 Akershus, 0.20007 Buskerud, 0.20020 Finnmark, 0.22034 Innlandet, 0.20015 Møre og Romsdal, 0.20018 Nordland, 0.20061 Oslo, 0.20012…  |
| `longitude` | number |  | Centre of a radius search, e.g. 10.75.  |
| `max_price` | number |  | NOK, inclusive.  |
| `min_price` | number |  | NOK, inclusive.  |
| `radius_km` | number |  | Radius around latitude and longitude, in kilometres.  |
| `body_types` | array |  | Results match any.  |
| `sales_form` | string |  | Default: all of them.  |
| `seller_type` | string |  | Seller type.  |
| `wheel_drive` | string |  | all is four-wheel drive.  |
| `max_power_hp` | number |  | Horsepower.  |
| `min_power_hp` | number |  | Horsepower.  |
| `transmission` | string |  | Transmission.  |
| `vehicle_class` | string |  | Vehicle class.  |
| `max_mileage_km` | number |  | Kilometres.  |
| `min_mileage_km` | number |  | Kilometres.  |
| `published_today` | boolean |  | true keeps only listings published today.  |

## Details

This API searches new, used, and leased car and van listings on FINN.no in Norway. It returns paginated listing summaries containing vehicle specifications, pricing in NOK, location data, and photo URLs. Queries can be filtered by attributes such as make and model codes, price, model year, mileage, fuel type, transmission, or geographic location and radius.

### Use cases

- Tracking market valuations and price trends for specific used car makes and models in Norway.
- Alerting buyers to newly listed vehicles posted today within a specific travel radius.
- Benchmarking local dealership inventory against private seller listings by county or municipality.
- Filtering national vehicle inventory by strict technical criteria such as electric vehicles with all-wheel drive.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finn-no/search-cars" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `body_types` | array<string> | No | Results match any. |
| `fuels` | array<string> | No | Results match any. |
| `latitude` | number | No | Centre of a radius search; needs longitude and radius_km. |
| `locations` | array<string> | No | FINN place codes, up to 10; results match any of them. Counties: 0.22042 Agder, 0.20003 Akershus, 0.20007 Buskerud, 0.20020 Finnmark, 0.22034 Innlandet, 0.20015 Møre og Romsdal, 0.20018 Nordland, 0.20061 Oslo, 0.20012 Rogaland, 0.20506 Svalbard, 0.20009 Telemark, 0.20019 Troms, 0.20016 Trøndelag, 0.20008 Vestfold, 0.22046 Vestland, 0.20002 Østfold. Municipalities and districts (e.g. 1.20061.20507 for Bygdøy - Frogner) come from filter_values. Not combinable with a radius. |
| `longitude` | number | No | Centre of a radius search, e.g. 10.75. |
| `max_mileage_km` | number | No | Kilometres. |
| `max_power_hp` | number | No | Horsepower. |
| `max_price` | number | No | NOK, inclusive. |
| `max_year` | number | No | Model year. |
| `min_mileage_km` | number | No | Kilometres. |
| `min_power_hp` | number | No | Horsepower. |
| `min_price` | number | No | NOK, inclusive. |
| `min_year` | number | No | Model year. |
| `models` | array<string> | No | FINN make or model codes; results match any. Makes: 0.744 Audi, 0.749 BMW, 0.8101 BYD, 0.757 Citroen, 0.818 Volvo; models such as 1.818.7651 (Volvo XC90) and every other make come from filter_values. |
| `page` | number | No | 1-based. FINN serves at most 50 pages per search; narrow the filters to go further. |
| `published_today` | boolean | No | true keeps only listings published today. |
| `query` | string | No | Free text matched against the car listing, e.g. panoramatak. Put make and model in models. |
| `radius_km` | number | No | Radius around latitude and longitude, in kilometres. |
| `sales_form` | string | No | Default: all of them. |
| `seller_type` | string | No | Seller type. |
| `sort` | string | No | Default newest. closest needs a radius. |
| `transmission` | string | No | Transmission. |
| `vehicle_class` | string | No | Vehicle class. |
| `wheel_drive` | string | No | all is four-wheel drive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 49,
  "currency": "NOK",
  "next_page": 2,
  "observed_at_ms": 1798436929993,
  "page": 1,
  "page_count": 50,
  "results": [
    {
      "electric_range_km": null,
      "fuel": "Bensin",
      "labels": [],
      "listed_at_ms": 1798435464000,
      "listing_id": 483429234,
      "location": "Trondheim",
      "make": "Volvo",
      "mileage_km": 257800,
      "model": "V70",
      "model_specification": "2,0 T JUBILEUM AUT EUGOKJENT TIL 28.06.2028!!",
      "photos": [
        "https://images.finncdn.no/dynamic/default/item/483429234/4aca3f4c-3ba4-480c-9512-c0c2f5591680"
      ],
      "price_nok": 40942,
      "sales_form": "used",
      "seller_name": null,
      "seller_type": "private",
      "title": "Volvo V70",
      "transmission": "Automat",
      "url": "https://www.finn.no/mobility/item/483429234",
      "vehicle_class": "Personbil",
      "year": 2003
    }
  ],
  "total_count": 75731
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of car listings matching the query criteria across all pages. |
| `results[].listing_id` | Unique numeric identifier for the FINN listing. |
| `results[].title` | Title of the vehicle listing. |
| `results[].price_nok` | Advertised vehicle price in Norwegian kroner (NOK). |
| `results[].year` | Model year of the vehicle. |
| `results[].mileage_km` | Odometer reading in kilometres. |
| `results[].photos[]` | URL to a hosted image of the vehicle. |
| `results[].listed_at_ms` | Listing publication time represented as a Unix timestamp in milliseconds. |

### Notes

- Pagination is 1-based through the `page` parameter and returns up to 50 listings per page, capped at 50 pages total; narrow your query filters to access further inventory.
- An unrecognized parameter or invalid filter code produces an API error instead of returning an unfiltered or empty response.
- Make, model, and municipal location codes can be looked up using [finn-no/filter-values](filter-values.md).
- Detailed specifications, equipment lists, and seller descriptions for an individual car can be retrieved via [finn-no/listing](listing.md).
- Data comes from FINN.no and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finn-no/search-cars.json`](../../../catalog/models/finn-no/search-cars.json) · Store page: https://www.sandbase.ai/model/finn-no/search-cars
