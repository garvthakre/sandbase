# FAA public records Tfr List API: pricing, parameters and code examples

`faa/tfr-list` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Ftfr-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List active FAA temporary flight restrictions and NOTAM numbers. Filter by geographic coordinates, radius, state code, or restriction type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Ftfr-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Ftfr-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/tfr-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/tfr-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/tfr-list", {});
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
	result, err := c.Run(ctx, "faa/tfr-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/tfr-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Case-insensitive type filter matched against the list label, e.g. SPACE OPERATIONS, SECURITY, HAZARDS, VIP.  |
| `state` | string |  | Two-letter state code, e.g. TX, FL.  |
| `latitude` | number |  | Point latitude for a distance filter (with longitude).  |
| `longitude` | number |  | Point longitude for a distance filter (with latitude).  |
| `radius_nm` | number |  | Distance filter radius in nautical miles. Default 50.  |

## Details

This API returns a list of currently active FAA Temporary Flight Restrictions (TFRs) alongside metadata such as NOTAM numbers, types, controlling facilities, and descriptions. Requests can be submitted without parameters to fetch all active restrictions or filtered using geographic coordinates, radius, two-letter state codes, or restriction types.

### Use cases

- Monitor upcoming airspace closures designated for space operations around rocket launch facilities.
- Check for active VIP, security, or hazard flight restrictions within a specific state before flight planning.
- Find active restrictions within a set radius in nautical miles from a given latitude and longitude coordinate.
- Retrieve NOTAM identifiers to look up specific boundary geometries and effective times using the detail endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/tfr-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `latitude` | number | No | Point latitude for a distance filter (with longitude). |
| `longitude` | number | No | Point longitude for a distance filter (with latitude). |
| `radius_nm` | number | No | Distance filter radius in nautical miles. Default 50. |
| `state` | string | No | Two-letter state code, e.g. TX, FL. |
| `type` | string | No | Case-insensitive type filter matched against the list label, e.g. SPACE OPERATIONS, SECURITY, HAZARDS, VIP. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 57,
  "filters": {
    "latitude": null,
    "longitude": null,
    "radius_nm": null,
    "state": null,
    "type": null
  },
  "observed_at_ms": 1798441147738,
  "source_url": "https://tfr.faa.gov/tfrapi/getTfrList",
  "tfrs": [
    {
      "description": "Cincinnati, OH, Monday, December 28, 2026 through Saturday, January 2, 2027 Local",
      "detail_url": "https://tfr.faa.gov/tfr3/?page=detail_6_5182",
      "distance_nm": null,
      "facility": "ZID",
      "is_new": true,
      "modified_at": "2026-12-28T03:05:00Z",
      "notam_id": "6/5182",
      "state": "OH",
      "type": "VIP"
    }
  ],
  "total_active": 57
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of active TFR records returned in the current response. |
| `total_active` | The total number of active TFRs tracked across the entire system. |
| `observed_at_ms` | The epoch timestamp in milliseconds when the TFR data was fetched. |
| `filters.state` | The two-letter US state code applied to filter the results, or null if unconstrained. |
| `tfrs[].notam_id` | The NOTAM identifier assigned to the temporary flight restriction, such as '6/5182'. |
| `tfrs[].type` | The category of the restriction, such as 'VIP', 'HAZARDS', or 'SPACE OPERATIONS'. |
| `tfrs[].facility` | The FAA air traffic control facility code managing the restricted airspace. |
| `tfrs[].state` | The two-letter postal abbreviation of the state where the restriction is located. |
| `tfrs[].modified_at` | The ISO 8601 UTC timestamp indicating when the restriction record was last updated. |
| `tfrs[].distance_nm` | The distance in nautical miles from the query coordinates, or null if coordinate filtering was not used. |

### Notes

- When querying by coordinate distance, both latitude and longitude are required; radius_nm defaults to 50 nautical miles if omitted.
- Coordinate queries only evaluate TFRs that have published geometry shapes on record and sort matches from nearest to farthest.
- Expired TFRs are automatically excluded from the list.
- To retrieve exact geographic boundaries, altitudes, and active time intervals for a NOTAM, query [faa/tfr-detail](tfr-detail.md).
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/tfr-list.json`](../../../catalog/models/faa/tfr-list.json) · Store page: https://www.sandbase.ai/model/faa/tfr-list
