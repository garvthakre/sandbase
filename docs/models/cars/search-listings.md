# Cars.com Search Listings API: pricing, parameters and code examples

`cars/search-listings` · data API · Cars.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cars-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cars%2Fsearch-listings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find vehicles for sale on Cars.com near a ZIP code, compare asking prices across dealers, or get listing ids for get_listing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cars%2Fsearch-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cars%2Fsearch-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cars/search-listings", "zip": "60409"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cars/search-listings', {'zip': '60409'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cars/search-listings", {
  "zip": "60409"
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
	result, err := c.Run(ctx, "cars/search-listings", sandbase.Params{
		"zip": "60409",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cars/search-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string | yes | 5-digit US ZIP code the radius is measured from. Pattern: ^[0-9]{5}$.  |
| `make` | string |  | Make name or cars.com slug, e.g. Toyota, Land Rover, mercedes_benz.  |
| `page` | number |  | Results page, 24 listings each (default 1).  |
| `sort` | string |  | Default best_match_desc.  |
| `max_year` | number |  | Max year.  |
| `min_year` | number |  | Min year.  |
| `max_price` | number |  | Maximum list price in USD.  |
| `min_price` | number |  | Minimum list price in USD.  |
| `stock_type` | string |  | all (default), new, used or cpo (certified pre-owned).  |
| `max_mileage` | number |  | Maximum odometer miles.  |
| `model_param` | string |  | Model name or slug, e.g. Camry, F-150, Range Rover. Needs make.  |
| `radius_miles` | number |  | Search radius in miles (default 30). The site snaps to its own steps; 9999 searches nationwide.  |

## Details

This API returns vehicle inventory listings from Cars.com matching search criteria near a specified location. Results include vehicle specifications, VIN, price, mileage, dealership information, and pagination metadata. Searches require a 5-digit US ZIP code and can be filtered by make, model, year, price, mileage, radius, and vehicle condition.

### Use cases

- Compare asking prices and dealer markups against MSRP for specific models within a local market.
- Monitor new, used, and certified pre-owned inventory additions around a designated ZIP code.
- Collect vehicle identification numbers (VINs) and dealer locations for automotive market research.
- Obtain listing identifiers to fetch comprehensive vehicle records via detail endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cars/search-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"zip": "60409"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | No | Make name or cars.com slug, e.g. Toyota, Land Rover, mercedes_benz. |
| `max_mileage` | number | No | Maximum odometer miles. |
| `max_price` | number | No | Maximum list price in USD. |
| `max_year` | number | No | Max year. |
| `min_price` | number | No | Minimum list price in USD. |
| `min_year` | number | No | Min year. |
| `model_param` | string | No | Model name or slug, e.g. Camry, F-150, Range Rover. Needs make. |
| `page` | number | No | Results page, 24 listings each (default 1). |
| `radius_miles` | number | No | Search radius in miles (default 30). The site snaps to its own steps; 9999 searches nationwide. |
| `sort` | string | No | Default best_match_desc. |
| `stock_type` | string | No | all (default), new, used or cpo (certified pre-owned). |
| `zip` | string | Yes | 5-digit US ZIP code the radius is measured from. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "listings": [
    {
      "body_style": "SUV",
      "certified": false,
      "drivetrain": "All-wheel Drive",
      "exterior_color": "gray",
      "fuel_type": "Gasoline",
      "listing_id": "6cfc00f9-7f79-467e-8ae0-d921b8a464d0",
      "make": "Toyota",
      "mileage": null,
      "model": "Grand Highlander",
      "msrp": 63114,
      "placement": "LISTING_1_PRIORITY",
      "price": 63491,
      "seller": {
        "city": "Chicago",
        "customer_id": "68717a00-c5ec-5b49-b023-bbb0e783cffb",
        "name": "Victory Toyota of Midtown",
        "state": "IL",
        "zip": "60641"
      },
      "sponsored": false,
      "stock_type": "New",
      "thumbnail_url": "https://platform.cstatic-images.com/in/v2/68717a00-c5ec-5b49-b023-bbb0e783cffb/db374135-a0ae-47e4-9aa9-886d02fb7b05/f9oZJeZe64x6sbOwDorIdYKStJU.jpg",
      "trim": "Limited",
      "url": "https://www.cars.com/vehicledetail/6cfc00f9-7f79-467e-8ae0-d921b8a464d0/",
      "vin": "5TDACAB53VS03E906",
      "year": 2027
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798476100901,
  "page": 1,
  "page_size": 24,
  "radius_miles": 30,
  "search_url": "https://www.cars.com/shopping/results/?stock_type=all&maximum_distance=30&zip=60409&sort=best_match_desc",
  "sort": "best_match_desc",
  "title": "New and used vehicles for sale near Calumet City, IL",
  "total_pages": 416,
  "total_results": 10000,
  "zip": "60409"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listings[].listing_id` | Unique UUID identifier assigned to the Cars.com vehicle listing. |
| `listings[].vin` | Standard 17-character Vehicle Identification Number. |
| `listings[].price` | Current advertised asking price in USD. |
| `listings[].msrp` | Manufacturer's suggested retail price in USD, when provided. |
| `listings[].mileage` | Current odometer reading in miles, or null for new vehicles without recorded mileage. |
| `listings[].stock_type` | Vehicle inventory category, such as New, Used, or CPO. |
| `listings[].seller.name` | Business name of the dealership offering the vehicle. |
| `total_results` | Total number of listings matching the query criteria across all pages. |
| `next_page` | Page number to pass into the page parameter for the subsequent batch of results. |

### Notes

- Each page returns up to 24 listings; paginate through results using the page parameter.
- The radius_miles parameter snaps to predefined platform thresholds; use 9999 to search nationwide.
- The model_param parameter requires the make parameter to also be provided.
- To retrieve complete vehicle history and full feature lists, pass listings[].listing_id to [cars/get-listing](get-listing.md).
- Data comes from Cars.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cars/search-listings.json`](../../../catalog/models/cars/search-listings.json) · Store page: https://www.sandbase.ai/model/cars/search-listings
