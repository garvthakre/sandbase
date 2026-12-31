# bid.cars Lot Details API: pricing, parameters and code examples

`bid-cars/get-lot` · data API · bid.cars · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bid-cars.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bid-cars%2Fget-lot#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read one lot in full after `search_lots`, or from a VIN or a bid.cars lot URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bid-cars%2Fget-lot#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bid-cars%2Fget-lot#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bid-cars/get-lot", "lot": "1-51374586"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bid-cars/get-lot', {'lot': '1-51374586'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bid-cars/get-lot", {
  "lot": "1-51374586"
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
	result, err := c.Run(ctx, "bid-cars/get-lot", sandbase.Params{
		"lot": "1-51374586",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bid-cars/get-lot` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lot` | string |  | bid.cars lot id `{source}-{number}` as returned by `search_lots`. Pattern: ^[0-9]-[0-9]{1,12}$.  |
| `url` | string |  | A bid.cars lot page URL. Pattern: ^https?://(www\.)?bid\.cars/[a-z]{2}/lot/[0-9]-[0-9]{1,12}(/.*)?$.  |
| `vin` | string |  | Vehicle identification number; resolved to the lot through the site's VIN lookup. Pattern: ^[A-HJ-NPR-Za-hj-npr-z0-9]{11,17}$.  |

## Details

This API retrieves complete lot and vehicle details for a single auction listing on bid.cars. It accepts a lot identifier, a full vehicle identification number (VIN), or a bid.cars lot URL to resolve the entry. The response includes vehicle specifications, auction status, damage reports, photo galleries, and past sales history.

### Use cases

- Inspect full vehicle damage reports and odometer readings for a lot discovered through search.
- Check auction status and vehicle specs using a 17-character VIN.
- Retrieve image gallery URLs for a specific salvage or clean-title auction listing.
- Review historical auction appearances and previous sales events for a vehicle.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bid-cars/get-lot" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lot": "1-51374586"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lot` | string | No | bid.cars lot id `{source}-{number}` as returned by `search_lots`. Pattern: ^[0-9]-[0-9]{1,12}$. |
| `url` | string | No | A bid.cars lot page URL. Pattern: ^https?://(www\.)?bid\.cars/[a-z]{2}/lot/[0-9]-[0-9]{1,12}(/.*)?$. |
| `vin` | string | No | Vehicle identification number; resolved to the lot through the site's VIN lookup. Pattern: ^[A-HJ-NPR-Za-hj-npr-z0-9]{11,17}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "archived": true,
  "auction_ended_on": "Tuesday, June 16, 2026",
  "color": "Gray",
  "country": "US",
  "currency": "USD",
  "current_bid_usd": null,
  "estimated_max_usd": null,
  "estimated_min_usd": null,
  "final_bid_hidden": true,
  "final_bid_usd": null,
  "image": "https://mercury.bid.cars/1-51374586/2017-BMW-3-Series-WBA8B9G33HNU55874-1.jpg",
  "images": [
    "https://mercury.bid.cars/1-51374586/2017-BMW-3-Series-WBA8B9G33HNU55874-1.jpg"
  ],
  "images_large": [
    "https://pluto.bid.car/1-51374586/2017-BMW-3-Series-WBA8B9G33HNU55874-1.jpg"
  ],
  "known_damages": "Front end",
  "live_auction_at": null,
  "location": "Hayward (CA)",
  "lot": "1-51374586",
  "make": "BMW",
  "model": "3 Series",
  "observed_at_ms": 1798478619421,
  "sale_date": "2026-06-16",
  "sale_document": "Salvage certificate (CA)",
  "sales_history": [
    {
      "auction": "Copart",
      "date": "2026-06-16",
      "final_bid_masked": true,
      "final_bid_usd": null,
      "lot": "1-51374586",
      "odometer_mi": 86213,
      "seller": "GEICO",
      "status": "Sold"
    }
  ],
  "seller": "Geico",
  "seller_trusted": true,
  "shipping_from": "Los Angeles (CA)",
  "source": "Copart",
  "source_details": [
    {
      "label": "Model",
      "value": "3 series"
    }
  ],
  "source_lot_number": "51374586",
  "source_url": "https://copart.com/lot/51374586",
  "time_left": null,
  "title": "2017 BMW 3 Series, 330 I",
  "transmission": "Automatic",
  "url": "https://bid.cars/en/lot/1-51374586/2017-BMW-3-Series-WBA8B9G33HNU55874",
  "vehicle": {
    "acv_usd": 15140,
    "body_style": "Sedan",
    "drive_type": "All wheel drive",
    "engine": "2.0L, 4 cyl., 248HP",
    "erc_usd": 16987,
    "exterior_color": "Gray",
    "fuel_type": "Gasoline",
    "key": "Present",
    "loss_type": null,
    "odometer_km": 138746,
    "odometer_mi": 86213,
    "primary_damage": "Front end",
    "secondary_damage": "Roof",
    "start_code": null,
    "transmission": "Automatic"
  },
  "vin": "WBA8B9G33HNU55874",
  "year": 2017
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lot` | The bid.cars lot identifier in `{source}-{number}` format. |
| `vin` | The 11- to 17-character vehicle identification number. |
| `archived` | Boolean indicating whether the auction has ended and the listing is archived. |
| `sale_date` | The scheduled or completed sale date formatted as YYYY-MM-DD. |
| `images[]` | List of standard-resolution image URLs for the vehicle listing. |
| `images_large[]` | List of high-resolution image URLs for the vehicle listing. |
| `vehicle.odometer_mi` | The vehicle's recorded mileage in miles. |
| `vehicle.acv_usd` | The estimated actual cash value of the vehicle in USD. |
| `sales_history[].status` | The recorded auction outcome for each historical sale record, such as 'Sold'. |
| `source_details[].value` | The value string corresponding to a specific vehicle or auction label reported by the source auction house. |

### Notes

- You must provide one of `lot`, `vin`, or `url` in the request.
- If the requested lot does not exist or cannot be resolved from the VIN, the API returns an HTTP 410 error status.
- Final sale bids on archived lots are masked and returned as null with `final_bid_hidden: true`.
- Lot identifiers can be retrieved from [bid-cars/search-lots](search-lots.md) before querying this endpoint.
- Data comes from bid.cars and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bid-cars/get-lot.json`](../../../catalog/models/bid-cars/get-lot.json) · Store page: https://www.sandbase.ai/model/bid-cars/get-lot
