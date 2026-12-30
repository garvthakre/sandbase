# NHTSA vPIC vehicle decoder List Makes API: pricing, parameters and code examples

`vpic-nhtsa-dot/list-makes` · data API · NHTSA vPIC vehicle decoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa-vpic-vehicle-decoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vpic-nhtsa-dot%2Flist-makes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery before list_models: find the make ID or exact make name vPIC uses.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-makes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Flist-makes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vpic-nhtsa-dot/list-makes", "manufacturer": "honda"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vpic-nhtsa-dot/list-makes', {'manufacturer': 'honda'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vpic-nhtsa-dot/list-makes", {
  "manufacturer": "honda"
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
	result, err := c.Run(ctx, "vpic-nhtsa-dot/list-makes", sandbase.Params{
		"manufacturer": "honda",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vpic-nhtsa-dot/list-makes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Only with `query`: maximum rows returned.  |
| `query` | string |  | Substring to match against make names (case-insensitive) over the full make list.  |
| `model_year` | number |  | Only with `manufacturer`: makes that manufacturer reported for this model year.  |
| `manufacturer` | string |  | Manufacturer name fragment (`honda`) or numeric Mfr_ID (`987`).  |
| `vehicle_type` | string |  | Vehicle type name or fragment as vPIC accepts it: `car`, `truck`, `motorcycle`, `bus`, `trailer`, `mpv`, `low speed vehicle`, `incomplete vehicle`.  |

## Details

This API returns vehicle makes registered in the NHTSA vPIC database. Requests can look up makes by manufacturer name or ID, by vehicle category, or through a free-text search across all make records. It provides the standardized make names and make IDs needed for downstream model lookups.

### Use cases

- Find the official make ID for a vehicle brand before querying model catalogs.
- List all brand makes registered to a specific manufacturing entity.
- Discover makes producing a specific vehicle class such as motorcycles or trailers.
- Power make-selection search dropdowns in automotive catalog interfaces.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vpic-nhtsa-dot/list-makes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"manufacturer": "honda"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Only with `query`: maximum rows returned. |
| `manufacturer` | string | No | Manufacturer name fragment (`honda`) or numeric Mfr_ID (`987`). |
| `model_year` | number | No | Only with `manufacturer`: makes that manufacturer reported for this model year. |
| `query` | string | No | Substring to match against make names (case-insensitive) over the full make list. |
| `vehicle_type` | string | No | Vehicle type name or fragment as vPIC accepts it: `car`, `truck`, `motorcycle`, `bus`, `trailer`, `mpv`, `low speed vehicle`, `incomplete vehicle`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://vpic.nhtsa.dot.gov/api/vehicles/GetMakeForManufacturer/honda?format=json",
  "count": 16,
  "makes": [
    {
      "make_id": 474,
      "make_name": "HONDA",
      "manufacturer_id": null,
      "manufacturer_name": "HONDA MOTOR CO., LTD.",
      "vehicle_type": null,
      "vehicle_type_id": null
    }
  ],
  "manufacturer": "honda",
  "mode": "manufacturer",
  "model_year": null,
  "observed_at_ms": 1798478653531,
  "query": null,
  "total_matches": null,
  "vehicle_type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of make records returned in the current response. |
| `makes[]` | Array of make records matching the request parameters. |
| `makes[].make_id` | The unique numeric identifier assigned to the make by vPIC. |
| `makes[].make_name` | The standardized name of the vehicle make, typically in uppercase. |
| `makes[].manufacturer_name` | The registered legal name of the manufacturer associated with the make entry, or null if not applicable. |
| `mode` | The execution mode determined by the request parameters, such as 'manufacturer'. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the response was retrieved. |
| `api_url` | The underlying NHTSA vPIC query URL used to generate the result set. |

### Notes

- The `manufacturer` parameter accepts either an alphanumeric name fragment or a numeric manufacturer ID, and can be optionally combined with `model_year`.
- When using `query` for substring search across the complete make database, pass `limit` to control the maximum number of results returned.
- Make IDs retrieved from this endpoint can be passed directly to [vpic-nhtsa-dot/list-models](list-models.md) to inspect specific vehicle models.
- The `vehicle_type` parameter accepts defined vPIC categories such as `car`, `truck`, `motorcycle`, `bus`, `trailer`, and `mpv`.
- Data comes from NHTSA vPIC vehicle decoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vpic-nhtsa-dot/list-makes.json`](../../../catalog/models/vpic-nhtsa-dot/list-makes.json) · Store page: https://www.sandbase.ai/model/vpic-nhtsa-dot/list-makes
