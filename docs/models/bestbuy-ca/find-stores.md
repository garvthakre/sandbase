# Best Buy Canada Store Locations API: pricing, parameters and code examples

`bestbuy-ca/find-stores` · data API · Best Buy Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/best-buy-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bestbuy-ca%2Ffind-stores#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding a Canadian Best Buy, its hours, or the store number for check_stock.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Ffind-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Ffind-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bestbuy-ca/find-stores", "postal_code": "M5V 3L9"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bestbuy-ca/find-stores', {'postal_code': 'M5V 3L9'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bestbuy-ca/find-stores", {
  "postal_code": "M5V 3L9"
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
	result, err := c.Run(ctx, "bestbuy-ca/find-stores", sandbase.Params{
		"postal_code": "M5V 3L9",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bestbuy-ca/find-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Default 5.  |
| `store_id` | string |  | Store number, e.g. 931.  |
| `postal_code` | string |  | Full Canadian postal code, e.g. H3A 0G4. Give postal_code or store_id. City names are not accepted.  |

## Details

This API retrieves Best Buy and Best Buy Express store locations in Canada ordered by distance. It requires either a Canadian postal code to search within approximately 50 km or a specific store ID to retrieve a single location's details.

### Use cases

- Find the nearest Best Buy locations and their straight-line distances from a customer's postal code.
- Look up weekly opening and closing hours for a specific Best Buy retail location.
- Retrieve a store's ID to check in-store product availability using the inventory API.
- Display store contact details, geographical coordinates, and available in-store services on a map.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bestbuy-ca/find-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"postal_code": "M5V 3L9"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Default 5. |
| `postal_code` | string | No | Full Canadian postal code, e.g. H3A 0G4. Give postal_code or store_id. City names are not accepted. |
| `store_id` | string | No | Store number, e.g. 931. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "observed_at_ms": 1798477305504,
  "postal_code": "M5V 3L9",
  "stores": [
    {
      "address": "#406 Level Bay Street Promenade, 65 Front Street",
      "city": "Toronto",
      "distance_km": 0.56,
      "hours": [
        "Monday Dec 28 10 AM - 7 PM"
      ],
      "landmark": "Union Station Toronto",
      "latitude": 43.644833,
      "longitude": -79.379433,
      "name": "Best Buy Express Union Station",
      "phone": "416-603-7825",
      "postal_code": "M5J 1E3",
      "province": "ON",
      "services": [
        "Best Buy Mobile"
      ],
      "store_id": "259",
      "type": "express"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of store locations returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the store data was retrieved. |
| `postal_code` | The Canadian postal code queried in the request. |
| `stores[].store_id` | Unique numeric string identifier for the store. |
| `stores[].name` | The display name of the store location. |
| `stores[].distance_km` | Straight-line distance from the requested postal code to the store, measured in kilometers. |
| `stores[].hours[]` | Daily operating schedule string detailing the day of the week, date, and open/close times. |
| `stores[].latitude` | Geographic latitude coordinate of the store location in decimal degrees. |
| `stores[].longitude` | Geographic longitude coordinate of the store location in decimal degrees. |
| `stores[].services[]` | List of specific retail services offered at the location, such as Best Buy Mobile. |

### Notes

- Provide either `postal_code` or `store_id`; city names and general addresses are not supported.
- Canadian postal codes must be provided as full standard codes (for example, `M5V 3L9`).
- Results default to 5 locations when querying by postal code, but can be adjusted using the `limit` parameter.
- You can use the returned `stores[].store_id` with [bestbuy-ca/check-stock](check-stock.md) to verify local inventory.
- Data comes from Best Buy Canada and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bestbuy-ca/find-stores.json`](../../../catalog/models/bestbuy-ca/find-stores.json) · Store page: https://www.sandbase.ai/model/bestbuy-ca/find-stores
