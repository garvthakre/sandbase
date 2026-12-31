# Costco Canada Warehouse Locations API: pricing, parameters and code examples

`costco-ca/find-warehouses` · data API · Costco Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/costco-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=costco-ca%2Ffind-warehouses#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding a Canadian Costco, its hours or its services, or the warehouse number for search_products and check_stock.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Ffind-warehouses#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Ffind-warehouses#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "costco-ca/find-warehouses", "postal_code": "H3A 0G4"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('costco-ca/find-warehouses', {'postal_code': 'H3A 0G4'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("costco-ca/find-warehouses", {
  "postal_code": "H3A 0G4"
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
	result, err := c.Run(ctx, "costco-ca/find-warehouses", sandbase.Params{
		"postal_code": "H3A 0G4",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/costco-ca/find-warehouses` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Default 5.  |
| `latitude` | number |  | With longitude, e.g. 45.50.  |
| `longitude` | number |  | With latitude, e.g. -73.57.  |
| `postal_code` | string |  | Full Canadian postal code, e.g. H3A 0G4. Give one of postal_code, coordinates or warehouse_id. City names are not accepted.  |
| `warehouse_id` | string |  | Costco warehouse number, e.g. 1316.  |

## Details

Returns location details, operating hours, holiday schedules, and department services for Costco warehouses and business centres in Canada. Requests require one lookup method: a full Canadian postal code, latitude and longitude coordinates, or a specific warehouse ID. Results for location searches are ordered nearest first.

### Use cases

- Find the nearest Costco warehouse and straight-line distance from a customer's postal code.
- Look up opening and closing hours for specific warehouse departments like the gas station, optical center, or pharmacy.
- Check upcoming holiday operating schedules and closure dates for a store.
- Retrieve warehouse IDs required to query local inventory with costco-ca/check-stock.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/costco-ca/find-warehouses" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"postal_code": "H3A 0G4"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `latitude` | number | No | With longitude, e.g. 45.50. |
| `limit` | number | No | Default 5. |
| `longitude` | number | No | With latitude, e.g. -73.57. |
| `postal_code` | string | No | Full Canadian postal code, e.g. H3A 0G4. Give one of postal_code, coordinates or warehouse_id. City names are not accepted. |
| `warehouse_id` | string | No | Costco warehouse number, e.g. 1316. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "observed_at_ms": 1798477499213,
  "postal_code": "H3A 0G4",
  "warehouses": [
    {
      "address": "300 RUE BRIDGE",
      "city": "MONTREAL",
      "distance_km": 2.7,
      "holidays": [
        {
          "closed": false,
          "closes": "17:00",
          "date": "2026-12-31",
          "name": "New Year's Eve",
          "opens": "08:00"
        }
      ],
      "hours": [
        {
          "closes": "20:30",
          "days": "Mon-Fri",
          "opens": "09:00"
        }
      ],
      "latitude": 45.48598782,
      "longitude": -73.55264623,
      "name": "Montreal",
      "opened_on": "1992-09-30",
      "phone": "(514) 938-5170",
      "postal_code": "H3K 2C3",
      "province": "QC",
      "services": [
        {
          "hours": [],
          "name": "Food Court",
          "phone": null
        }
      ],
      "type": "warehouse",
      "url": "https://www.costco.ca/w/-/qc/montreal/515",
      "warehouse_id": "515"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of warehouse locations returned in the response array. |
| `observed_at_ms` | Unix timestamp in milliseconds when the warehouse data was captured. |
| `warehouses[].warehouse_id` | Unique numeric string identifying the Costco warehouse. |
| `warehouses[].distance_km` | Distance from the requested postal code or coordinate pair to the warehouse in kilometers. |
| `warehouses[].hours[].days` | Day or range of days for the standard warehouse operating schedule, such as Mon-Fri or Sat. |
| `warehouses[].holidays[].closed` | Boolean indicating whether the warehouse is completely closed on the specified holiday date. |
| `warehouses[].services[].name` | Name of the on-site department or service, such as Gas Station, Pharmacy, or Optical Department. |
| `warehouses[].services[].hours[].opens` | Opening time for the specific department in 24-hour HH:MM format. |

### Notes

- Supply exactly one search parameter: postal_code (e.g. H3A 0G4), coordinates (latitude and longitude), or warehouse_id; city names are not supported.
- The limit parameter defaults to 5 results, though queries within 50 km of the US border may return fewer warehouses since US locations are excluded.
- Warehouse IDs retrieved from this endpoint can be used with [costco-ca/check-stock](check-stock.md) and [costco-ca/search-products](search-products.md).
- Data comes from Costco Canada and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/costco-ca/find-warehouses.json`](../../../catalog/models/costco-ca/find-warehouses.json) · Store page: https://www.sandbase.ai/model/costco-ca/find-warehouses
