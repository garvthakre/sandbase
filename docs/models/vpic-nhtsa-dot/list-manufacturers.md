# NHTSA vPIC vehicle decoder List Manufacturers API: pricing, parameters and code examples

`vpic-nhtsa-dot/list-manufacturers` · data API · NHTSA vPIC vehicle decoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa-vpic-vehicle-decoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vpic-nhtsa-dot%2Flist-manufacturers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate the registry page by page; use get_manufacturer to search by name instead.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-manufacturers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-manufacturers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vpic-nhtsa-dot/list-manufacturers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vpic-nhtsa-dot/list-manufacturers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vpic-nhtsa-dot/list-manufacturers", {});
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
	result, err := c.Run(ctx, "vpic-nhtsa-dot/list-manufacturers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vpic-nhtsa-dot/list-manufacturers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 100 rows.  |
| `manufacturer_type` | string |  | vPIC ManufacturerType filter, e.g. `Intermediate`, `Completed Vehicle Manufacturer`, `Incomplete Vehicles`, `Alterer`.  |

## Details

Returns a paginated list of vehicle manufacturers registered with the NHTSA, providing 100 records per page. It optionally accepts a manufacturer type filter and a 1-based page number to navigate the registry. Each entry includes the manufacturer ID, registered legal and common names, country of origin, and associated vehicle types.

### Use cases

- Enumerate all registered vehicle manufacturers page by page to populate a local automotive database.
- Filter manufacturers by category, such as Alterer or Incomplete Vehicles, to analyze specialized builders.
- Retrieve the unique manufacturer ID needed to query make or WMI endpoints.
- Inspect the primary and secondary vehicle types produced by registered manufacturers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vpic-nhtsa-dot/list-manufacturers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `manufacturer_type` | string | No | vPIC ManufacturerType filter, e.g. `Intermediate`, `Completed Vehicle Manufacturer`, `Incomplete Vehicles`, `Alterer`. |
| `page` | number | No | 1-based page of 100 rows. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://vpic.nhtsa.dot.gov/api/vehicles/GetAllManufacturers?format=json&page=1",
  "count": 100,
  "manufacturer_type": null,
  "manufacturers": [
    {
      "common_name": "Tesla",
      "country": "UNITED STATES (USA)",
      "manufacturer_id": 955,
      "name": "TESLA, INC.",
      "vehicle_types": [
        {
          "is_primary": true,
          "name": "Passenger Car"
        }
      ]
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798476172911,
  "page": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of manufacturer records returned in the current page of results. |
| `page` | The current 1-based page number returned by the query. |
| `next_page` | The page number for the subsequent page of results, or null if no further pages exist. |
| `manufacturers[].manufacturer_id` | The unique NHTSA integer identifier for the manufacturer, also accepted as Mfr_ID in related endpoints. |
| `manufacturers[].name` | The full legal name of the registered manufacturing organization. |
| `manufacturers[].common_name` | The commercial or commonly recognized brand name of the manufacturer. |
| `manufacturers[].country` | The primary country where the manufacturer is registered or headquartered. |
| `manufacturers[].vehicle_types[].name` | The descriptive category of vehicle produced, such as Passenger Car or Truck. |
| `manufacturers[].vehicle_types[].is_primary` | A boolean indicating whether this vehicle type is the manufacturer's primary manufacturing focus. |

### Notes

- Pagination uses 1-based indexing via the `page` parameter, returning up to 100 records per response.
- To search for a specific manufacturer by name instead of paging through the full list, use [vpic-nhtsa-dot/get-manufacturer](get-manufacturer.md).
- The `manufacturer_id` returned for each entry can be passed directly to [vpic-nhtsa-dot/list-makes](list-makes.md) and [vpic-nhtsa-dot/list-wmis](list-wmis.md).
- Data comes from NHTSA vPIC vehicle decoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vpic-nhtsa-dot/list-manufacturers.json`](../../../catalog/models/vpic-nhtsa-dot/list-manufacturers.json) · Store page: https://www.sandbase.ai/model/vpic-nhtsa-dot/list-manufacturers
