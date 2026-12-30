# Trader Joe's Stores API: pricing, parameters and code examples

`traderjoes/stores` · data API · Trader Joe's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trader-joe-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=traderjoes%2Fstores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Trader Joe's stores near a US ZIP code: store code (used by search and product), address, coordinates, distance, phone, weekly hours and alcohol availability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=traderjoes%2Fstores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=traderjoes%2Fstores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "traderjoes/stores", "postal_code": "94103"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('traderjoes/stores', {'postal_code': '94103'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("traderjoes/stores", {
  "postal_code": "94103"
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
	result, err := c.Run(ctx, "traderjoes/stores", sandbase.Params{
		"postal_code": "94103",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/traderjoes/stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum stores returned, nearest first.  |
| `postal_code` | string | yes | Five-digit US ZIP code to search around. Pattern: ^[0-9]{5}$.  |
| `radius_miles` | number |  | Search radius in miles.  |

## Details

Returns Trader Joe's grocery store locations within a specified radius of a US ZIP code. Each record includes the store identifier, street address, geographic coordinates, operating hours, distance, and alcohol sales availability. The request requires a five-digit US postal code and accepts optional radius and limit constraints.

### Use cases

- Find the nearest Trader Joe's stores and their operating hours for a given postal code.
- Retrieve unique store codes needed to query location-specific inventory using [traderjoes/search](search.md) and [traderjoes/product](product.md).
- Filter local stores that sell beer, wine, or liquor.
- Calculate distance and display local store coordinates on a map.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/traderjoes/stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"postal_code": "94103"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum stores returned, nearest first. |
| `postal_code` | string | Yes | Five-digit US ZIP code to search around. Pattern: ^[0-9]{5}$. |
| `radius_miles` | number | No | Search radius in miles. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chain": "trader-joes",
  "count": 10,
  "observed_at_ms": 1798474233941,
  "postal_code": "94103",
  "radius_miles": 50,
  "resolved_location": {
    "city": "San Francisco",
    "latitude": 37.7726402,
    "longitude": -122.4099154,
    "state": "CA"
  },
  "source_url": "https://locations.traderjoes.com/",
  "stores": [
    {
      "address1": "555 9th St",
      "address2": null,
      "alcohol": {
        "beer": true,
        "liquor": true,
        "wine": true
      },
      "city": "San Francisco",
      "coming_soon": false,
      "country": "US",
      "distance_miles": 0.17,
      "hours": {
        "friday": {
          "close": "21:00",
          "open": "09:00"
        },
        "monday": {
          "close": "21:00",
          "open": "09:00"
        },
        "saturday": {
          "close": "21:00",
          "open": "09:00"
        },
        "sunday": {
          "close": "21:00",
          "open": "09:00"
        },
        "thursday": {
          "close": "21:00",
          "open": "09:00"
        },
        "tuesday": {
          "close": "21:00",
          "open": "09:00"
        },
        "wednesday": {
          "close": "21:00",
          "open": "09:00"
        }
      },
      "latitude": 37.77111,
      "longitude": -122.40738,
      "name": "San Francisco - 9th St (78)",
      "phone": "415-863-1292",
      "postal_code": "94103",
      "state": "CA",
      "store_code": "78",
      "url": "https://locations.traderjoes.com/ca/san-francisco/78/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of store locations returned in the response. |
| `resolved_location.latitude` | Latitude of the center point for the searched ZIP code in decimal degrees. |
| `stores[].store_code` | Unique string identifier for the store location, used in search and product APIs. |
| `stores[].distance_miles` | Straight-line distance from the resolved ZIP code center to the store, measured in miles. |
| `stores[].address1` | Primary street address line for the store location. |
| `stores[].alcohol.liquor` | Boolean flag indicating whether the store sells hard liquor. |
| `stores[].hours.monday.open` | Monday opening time in 24-hour HH:MM format. |
| `stores[].coming_soon` | Boolean flag indicating if the location is planned but not yet open. |
| `stores[].url` | Full web URL to the store location page on the official website. |

### Notes

- The `postal_code` parameter must be a 5-digit string matching the pattern `^[0-9]{5}$`.
- If no stores exist within the requested `radius_miles`, the API returns HTTP 200 with `count` set to 0 and an empty `stores` array.
- Use the returned `store_code` to localize queries in [traderjoes/search](search.md) and [traderjoes/product](product.md).
- Data comes from Trader Joe's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/traderjoes/stores.json`](../../../catalog/models/traderjoes/stores.json) · Store page: https://www.sandbase.ai/model/traderjoes/stores
