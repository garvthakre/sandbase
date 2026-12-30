# National Laboratory of the Rockies Search Alt Fuel Stations API: pricing, parameters and code examples

`nlr/search-alt-fuel-stations` · data API · National Laboratory of the Rockies · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-laboratory-of-the-rockies.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nlr%2Fsearch-alt-fuel-stations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching US EV charging, CNG, hydrogen, E85, or biodiesel stations from NLR's AFDC open data API.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nlr%2Fsearch-alt-fuel-stations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nlr%2Fsearch-alt-fuel-stations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nlr/search-alt-fuel-stations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nlr/search-alt-fuel-stations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nlr/search-alt-fuel-stations", {});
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
	result, err := c.Run(ctx, "nlr/search-alt-fuel-stations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nlr/search-alt-fuel-stations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | US ZIP code filter.  |
| `limit` | number |  | Maximum stations per page (default 20, max 100).  |
| `state` | string |  | Two-letter US state code (e.g. CO, CA, TX).  |
| `access` | string |  | Station access type.  |
| `offset` | number |  | Zero-based offset (default 0).  |
| `status` | string |  | Station status: E (Available), P (Planned), T (Temporarily Unavailable).  |
| `fuel_type` | string |  | Alternative fuel type code.  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API returns location, status, and technical data for alternative fuel and electric vehicle charging stations across the United States. Requests accept optional filters such as fuel type, two-letter state code, ZIP code, operational status, and access type. Results include geographic coordinates, street addresses, and network identifiers.

### Use cases

- Locating active public electric vehicle charging stations within a specific ZIP code.
- Mapping compressed natural gas (CNG) stations across a given US state.
- Identifying planned or temporarily unavailable fueling infrastructure for fleet route planning.
- Filtering private versus public alternative fueling sites for commercial fleet operations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nlr/search-alt-fuel-stations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `access` | string | No | Station access type. |
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `fuel_type` | string | No | Alternative fuel type code. |
| `limit` | number | No | Maximum stations per page (default 20, max 100). |
| `offset` | number | No | Zero-based offset (default 0). |
| `state` | string | No | Two-letter US state code (e.g. CO, CA, TX). |
| `status` | string | No | Station status: E (Available), P (Planned), T (Temporarily Unavailable). |
| `zip` | string | No | US ZIP code filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "items": [
    {
      "access_code": "private",
      "city": "Montgomery",
      "ev_network": null,
      "fuel_type_code": "CNG",
      "id": 17,
      "latitude": 32.367916,
      "longitude": -86.267021,
      "open_date": "2010-12-01",
      "state": "AL",
      "station_name": "Spire - Montgomery Operations Center",
      "status_code": "E",
      "street_address": "2951 Chestnut St",
      "zip": "36107"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://developer.nlr.gov/api/alt-fuel-stations/v1.json",
  "total": 105568
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of stations matching the query criteria. |
| `continuation` | Cursor string used to retrieve the subsequent page of results. |
| `items[].id` | Unique integer identifier for the station record. |
| `items[].station_name` | Name of the station or host facility. |
| `items[].fuel_type_code` | Abbreviation representing the alternative fuel type, such as CNG or ELEC. |
| `items[].status_code` | Operating status indicator, such as E for available, P for planned, or T for temporarily unavailable. |
| `items[].access_code` | Access category for the location, such as public or private. |
| `items[].latitude` | Latitude coordinate of the station in decimal degrees. |
| `items[].longitude` | Longitude coordinate of the station in decimal degrees. |
| `items[].open_date` | Date the station commenced operation, formatted as YYYY-MM-DD. |

### Notes

- Results are paginated using the limit parameter (default 20, maximum 100) alongside offset or the continuation token.
- The state parameter requires a standard two-letter US state abbreviation (such as AL, CA, or TX).
- Stations can be filtered by specific operational states using status codes: E (available), P (planned), and T (temporarily unavailable).
- To search related lab research and reports, see [nlr/list-publications](list-publications.md).
- Data comes from National Laboratory of the Rockies and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nlr/search-alt-fuel-stations.json`](../../../catalog/models/nlr/search-alt-fuel-stations.json) · Store page: https://www.sandbase.ai/model/nlr/search-alt-fuel-stations
