# Blocket Search Cars API: pricing, parameters and code examples

`blocket-se/search-cars` · data API · Blocket · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blocket.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=blocket-se%2Fsearch-cars#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding or pricing used, new or leased cars and vans in Sweden.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=blocket-se%2Fsearch-cars#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=blocket-se%2Fsearch-cars#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "blocket-se/search-cars"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('blocket-se/search-cars', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("blocket-se/search-cars", {});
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
	result, err := c.Run(ctx, "blocket-se/search-cars", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/blocket-se/search-cars` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based. Blocket serves at most 50 pages per search; narrow the filters to go further.  |
| `sort` | string |  | Default newest. closest needs a radius.  |
| `fuels` | array |  | Results match any.  |
| `query` | string |  | Free text matched against the car listing, e.g. dragkrok. Put make and model in models.  |
| `models` | array |  | Blocket make, series or model codes; results match any. Makes: 0.744 Audi, 0.749 BMW, 0.8078 Tesla, 0.818 Volvo; models such as 2.818.2843.2000172 (Volvo V60) and every other make come from filter_values.  |
| `latitude` | number |  | Centre of a radius search; needs longitude and radius_km.  |
| `max_year` | number |  | Model year.  |
| `min_year` | number |  | Model year.  |
| `locations` | array |  | Blocket place codes, up to 10; results match any of them. Counties: 0.300010 Blekinge, 0.300020 Dalarna, 0.300009 Gotland, 0.300021 Gävleborg, 0.300013 Halland, 0.300023 Jämtland, 0.300006 Jönköping, 0.300008 Kalmar,…  |
| `longitude` | number |  | Centre of a radius search, e.g. 18.07 for Stockholm.  |
| `max_price` | number |  | SEK, inclusive.  |
| `min_price` | number |  | SEK, inclusive.  |
| `radius_km` | number |  | Radius around latitude and longitude, in kilometres.  |
| `body_types` | array |  | Results match any.  |
| `sales_form` | string |  | Default: all of them.  |
| `seller_type` | string |  | Seller type.  |
| `wheel_drive` | string |  | all is four-wheel drive. Blocket files some cars only as two (two-wheel drive) without naming the axle; front and rear leave those out.  |
| `max_power_hp` | number |  | Horsepower.  |
| `min_power_hp` | number |  | Horsepower.  |
| `transmission` | string |  | Transmission.  |
| `max_mileage_mil` | number |  | Swedish mil, as Blocket counts: 1 mil is 10 km, so 100,000 km is 10000.  |
| `min_mileage_mil` | number |  | Swedish mil, as Blocket counts: 1 mil is 10 km, so 100,000 km is 10000.  |
| `published_today` | boolean |  | true keeps only listings published today.  |

## Details

This API searches car and van listings on Blocket in Sweden using filters such as make, model, price, mileage, fuel type, transmission, and location. It returns paginated batches of listing summaries containing vehicle specifications, seller information, prices in SEK, and image URLs. Location criteria can be specified via Blocket place codes or a geographic coordinate radius.

### Use cases

- Track newly listed used cars matching specific model and mileage limits across Swedish counties.
- Benchmark vehicle prices and evaluate fair market value between private and business sellers.
- Locate electric and hybrid cars available within a defined kilometre radius of a specific coordinate.
- Collect vehicle IDs to ingest active inventory into an automotive valuation pipeline.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/blocket-se/search-cars" \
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
| `locations` | array<string> | No | Blocket place codes, up to 10; results match any of them. Counties: 0.300010 Blekinge, 0.300020 Dalarna, 0.300009 Gotland, 0.300021 Gävleborg, 0.300013 Halland, 0.300023 Jämtland, 0.300006 Jönköping, 0.300008 Kalmar, 0.300007 Kronoberg, 0.300025 Norrbotten, 0.300012 Skåne, 0.300001 Stockholm, 0.300004 Södermanland, 0.300003 Uppsala, 0.300017 Värmland, 0.300024 Västerbotten, 0.300022 Västernorrland, 0.300019 Västmanland, 0.300014 Västra Götaland, 0.300018 Örebro, 0.300005 Östergötland. Municipalities (e.g. 1.300010.311080 for Karlskrona) come from filter_values. Not combinable with a radius. |
| `longitude` | number | No | Centre of a radius search, e.g. 18.07 for Stockholm. |
| `max_mileage_mil` | number | No | Swedish mil, as Blocket counts: 1 mil is 10 km, so 100,000 km is 10000. |
| `max_power_hp` | number | No | Horsepower. |
| `max_price` | number | No | SEK, inclusive. |
| `max_year` | number | No | Model year. |
| `min_mileage_mil` | number | No | Swedish mil, as Blocket counts: 1 mil is 10 km, so 100,000 km is 10000. |
| `min_power_hp` | number | No | Horsepower. |
| `min_price` | number | No | SEK, inclusive. |
| `min_year` | number | No | Model year. |
| `models` | array<string> | No | Blocket make, series or model codes; results match any. Makes: 0.744 Audi, 0.749 BMW, 0.8078 Tesla, 0.818 Volvo; models such as 2.818.2843.2000172 (Volvo V60) and every other make come from filter_values. |
| `page` | number | No | 1-based. Blocket serves at most 50 pages per search; narrow the filters to go further. |
| `published_today` | boolean | No | true keeps only listings published today. |
| `query` | string | No | Free text matched against the car listing, e.g. dragkrok. Put make and model in models. |
| `radius_km` | number | No | Radius around latitude and longitude, in kilometres. |
| `sales_form` | string | No | Default: all of them. |
| `seller_type` | string | No | Seller type. |
| `sort` | string | No | Default newest. closest needs a radius. |
| `transmission` | string | No | Transmission. |
| `wheel_drive` | string | No | all is four-wheel drive. Blocket files some cars only as two (two-wheel drive) without naming the axle; front and rear leave those out. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 49,
  "currency": "SEK",
  "next_page": 2,
  "observed_at_ms": 1798473085741,
  "page": 1,
  "page_count": 50,
  "results": [
    {
      "electric_range_km": null,
      "fuel": "Diesel",
      "labels": [],
      "listed_at_ms": 1798473010000,
      "listing_id": 29244478,
      "location": "Kåge",
      "make": "Volkswagen",
      "mileage_km": 153000,
      "mileage_mil": 15300,
      "model": "Passat Alltrack",
      "model_specification": "2.0 TDI DPF SCR 4Motion DSG Sekventiell",
      "photos": [
        "https://images.blocketcdn.se/dynamic/default/item/29244478/35cbb9df-6756-4c1d-8db8-68b11e72b91e"
      ],
      "price_sek": 190000,
      "sales_form": "used",
      "seller_name": null,
      "seller_type": "private",
      "title": "Volkswagen Passat Alltrack",
      "transmission": "Automatisk",
      "url": "https://www.blocket.se/mobility/item/29244478",
      "vehicle_class": "Personbil",
      "year": 2019
    }
  ],
  "total_count": 161457
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of car listings returned in the current response page. |
| `total_count` | Total number of listings matching the search criteria across all pages. |
| `page` | Current 1-based page number of the results. |
| `results[].listing_id` | Unique integer identifier for the vehicle listing. |
| `results[].price_sek` | Asking price of the vehicle in Swedish Kronor (SEK). |
| `results[].mileage_mil` | Odometer reading in Swedish mil, where 1 mil equals 10 kilometres. |
| `results[].mileage_km` | Odometer reading converted into kilometres. |
| `results[].year` | Model year of the vehicle. |
| `results[].seller_type` | Classification of the seller, typically 'private' or 'business'. |
| `results[].photos[]` | Direct URLs to photos uploaded with the listing. |

### Notes

- Pagination is limited to at most 50 pages (around 50 items per page); narrow search parameters such as year or mileage to access deeper results.
- Mileage filters (min_mileage_mil and max_mileage_mil) use Swedish mil rather than kilometres (for example, 10,000 mil equals 100,000 km).
- County and municipality codes, as well as make and model codes, can be looked up using [blocket-se/filter-values](filter-values.md).
- Passing an unknown filter code or a filter Blocket does not support results in an API error rather than an empty list; full vehicle equipment and inspection data can be retrieved via [blocket-se/listing](listing.md).
- Data comes from Blocket and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/blocket-se/search-cars.json`](../../../catalog/models/blocket-se/search-cars.json) · Store page: https://www.sandbase.ai/model/blocket-se/search-cars
