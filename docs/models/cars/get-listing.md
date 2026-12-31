# Cars.com Vehicle Details API: pricing, parameters and code examples

`cars/get-listing` · data API · Cars.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cars-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cars%2Fget-listing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_listings, to read one vehicle in full.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cars%2Fget-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cars%2Fget-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cars/get-listing", "listing_id": "6cfc00f9-7f79-467e-8ae0-d921b8a464d0"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cars/get-listing', {'listing_id': '6cfc00f9-7f79-467e-8ae0-d921b8a464d0'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cars/get-listing", {
  "listing_id": "6cfc00f9-7f79-467e-8ae0-d921b8a464d0"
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
	result, err := c.Run(ctx, "cars/get-listing", sandbase.Params{
		"listing_id": "6cfc00f9-7f79-467e-8ae0-d921b8a464d0",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cars/get-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A cars.com /vehicledetail/{id}/ URL.  |
| `listing_id` | string |  | Cars.com listing UUID from search_listings. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |

## Details

This API returns comprehensive details for a single Cars.com vehicle listing, including pricing history, vehicle specifications, photos, feature lists, and dealer information. Requests require either a Cars.com listing UUID or a direct vehicle detail page URL.

### Use cases

- Fetching full vehicle specifications and options after selecting a result from search listings.
- Tracking price drops and listing date changes for a specific vehicle over time.
- Extracting high-resolution photo URLs and dealer location data for inventory catalogs.
- Verifying vehicle identification numbers (VIN), trim levels, and engine configurations from a pasted Cars.com URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cars/get-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "6cfc00f9-7f79-467e-8ae0-d921b8a464d0"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | string | No | Cars.com listing UUID from search_listings. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `url` | string | No | A cars.com /vehicledetail/{id}/ URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "badges": [
    "price_drop_in_cents"
  ],
  "body_style": "SUV",
  "certified": false,
  "drivetrain": "All-wheel Drive",
  "engine": "2.5L I-4 port/direct injection, DOHC, VVT-iE/VVT-i variable valv",
  "exterior_color": "Gray",
  "features": [
    "Adaptive Cruise Control"
  ],
  "fuel_type": "Gasoline",
  "history": {
    "no_accidents": null,
    "open_recall": null,
    "personal_use_only": null,
    "report_source": null,
    "single_owner": null
  },
  "interior_color": "Black",
  "listing_id": "6cfc00f9-7f79-467e-8ae0-d921b8a464d0",
  "make": "Toyota",
  "mileage": null,
  "model": "Grand Highlander",
  "mpg": "36-32",
  "msrp": 63114,
  "observed_at_ms": 1798478592173,
  "photo_count": 22,
  "photos": [
    "https://platform.cstatic-images.com/xxlarge/in/v2/68717a00-c5ec-5b49-b023-bbb0e783cffb/db374135-a0ae-47e4-9aa9-886d02fb7b05/f9oZJeZe64x6sbOwDorIdYKStJU.jpg"
  ],
  "price": 63491,
  "price_history": [
    {
      "change": "$1,167",
      "date": "12/22/26",
      "price": 63491
    }
  ],
  "seller": {
    "city": "Chicago",
    "customer_id": "5395685",
    "name": "Victory Toyota of Midtown",
    "rating": 4.6,
    "state": "IL",
    "type": "dealership"
  },
  "seller_notes": "Home of the CarDoc. See vehicle on dealership website",
  "stock_number": "VS03E906STK",
  "stock_type": "New",
  "title": "New 2027 Toyota Grand Highlander Limited",
  "transmission": "Automatic",
  "trim": "Limited",
  "url": "https://www.cars.com/vehicledetail/6cfc00f9-7f79-467e-8ae0-d921b8a464d0/",
  "vin": "5TDACAB53VS03E906",
  "year": 2027
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listing_id` | The unique UUID assigned to the vehicle listing on Cars.com. |
| `price` | The current asking price of the vehicle as an integer. |
| `price_history[].date` | The date of a recorded price change in MM/DD/YY format. |
| `price_history[].change` | The amount of the price adjustment formatted as currency or a status label such as 'Listed'. |
| `vin` | The 17-character Vehicle Identification Number. |
| `photos[]` | Direct URL to an image of the vehicle. |
| `seller.name` | The business name of the dealership listing the vehicle. |
| `seller.rating` | The seller's average customer rating out of 5 stars. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the listing data was recorded. |

### Notes

- You can supply either a `listing_id` matching a standard UUID pattern or a complete `url` in the format `https://www.cars.com/vehicledetail/{id}/`.
- To find listing IDs by make, model, or location, use [cars/search-listings](search-listings.md).
- Attributes such as `mileage` and subfields inside `history` return `null` when the dealer does not provide them or for new vehicles without history reports.
- Data comes from Cars.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cars/get-listing.json`](../../../catalog/models/cars/get-listing.json) · Store page: https://www.sandbase.ai/model/cars/get-listing
