# EPA Envirofacts Toxic Releases Search TRI Facilities API: pricing, parameters and code examples

`data-epa/toxic-releases-search-tri-facilities` · data API · EPA Envirofacts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/epa-envirofacts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-epa%2Ftoxic-releases-search-tri-facilities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a manufacturer's or an area's TRI-reporting plants with their TRI facility ids and FRS registry ids: "Honda's plants in Ohio", "chemical plants in Harris County, Texas", "TRI facilities in ZIP 45714".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Ftoxic-releases-search-tri-facilities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Ftoxic-releases-search-tri-facilities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-epa/toxic-releases-search-tri-facilities", "name": "HONDA", "state": "OH"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-epa/toxic-releases-search-tri-facilities', {'name': 'HONDA', 'state': 'OH'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-epa/toxic-releases-search-tri-facilities", {
  "name": "HONDA",
  "state": "OH"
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
	result, err := c.Run(ctx, "data-epa/toxic-releases-search-tri-facilities", sandbase.Params{
		"name": "HONDA",
		"state": "OH",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-epa/toxic-releases-search-tri-facilities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | ZIP code, or its first 3 or 4 digits. Pattern: ^[0-9]{3,5}$.  |
| `city` | string |  | Words of the city name, matched in order.  |
| `name` | string |  | Words of the facility name, matched in order ("honda of america").  |
| `limit` | number |  | Results per page, 1 to 100.  |
| `naics` | string |  | NAICS code or prefix of the facility's primary NAICS code in FRS: 31 to 33 manufacturing, 325 chemicals, 3361 motor vehicles, 331 primary metals. Pattern: ^[0-9]{2,6}$.  |
| `state` | string |  | Two-letter code of a state, DC or territory (PR, GU, VI, AS, MP). Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | Words of the county name, matched in order ("harris").  |
| `offset` | number |  | Results to skip; pass the previous page's `next_offset`.  |
| `active_only` | boolean |  | Leave out facilities TRI marks closed.  |
| `parent_company` | string |  | Words of the US parent company, matched against the reported and the EPA-standardized parent name.  |

## Details

This API searches facilities in the EPA Toxics Release Inventory (TRI) database that have submitted reporting forms since 1987. It requires at least one search filter, such as facility name, parent company, location fields, or NAICS industry classification. Responses return matching plants sorted by name, including facility identifiers, street addresses, parent entities, and geographic coordinates.

### Use cases

- Locate all active manufacturing plants operated by a specific parent company within a state.
- Identify chemical or industrial facilities reporting toxic releases in a specific county or ZIP code prefix.
- Retrieve TRI facility IDs to fetch release amounts using the toxic releases endpoint.
- Find FRS registry IDs for facilities to cross-reference EPA compliance and enforcement records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-epa/toxic-releases-search-tri-facilities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "HONDA", "state": "OH"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_only` | boolean | No | Leave out facilities TRI marks closed. |
| `city` | string | No | Words of the city name, matched in order. |
| `county` | string | No | Words of the county name, matched in order ("harris"). |
| `limit` | number | No | Results per page, 1 to 100. |
| `naics` | string | No | NAICS code or prefix of the facility's primary NAICS code in FRS: 31 to 33 manufacturing, 325 chemicals, 3361 motor vehicles, 331 primary metals. Pattern: ^[0-9]{2,6}$. |
| `name` | string | No | Words of the facility name, matched in order ("honda of america"). |
| `offset` | number | No | Results to skip; pass the previous page's `next_offset`. |
| `parent_company` | string | No | Words of the US parent company, matched against the reported and the EPA-standardized parent name. |
| `state` | string | No | Two-letter code of a state, DC or territory (PR, GU, VI, AS, MP). Pattern: ^[A-Za-z]{2}$. |
| `zip` | string | No | ZIP code, or its first 3 or 4 digits. Pattern: ^[0-9]{3,5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_offset": null,
  "results": [
    {
      "city": "EAST LIBERTY",
      "closed": false,
      "county": "LOGAN",
      "county_fips": "39091",
      "epa_region": 5,
      "foreign_parent_company": "HONDA MOTOR CO LTD",
      "frs_registry_id": "110000382979",
      "latitude": 40.328889,
      "longitude": -83.545833,
      "name": "HONDA DEVELOPMENT & MANUFACTURING OF AMERICA LLC",
      "parent_company": "AMERICAN HONDA MOTOR CO INC",
      "primary_naics": "336110",
      "standardized_foreign_parent_company": "HONDA MOTOR CO LTD",
      "standardized_parent_company": "AMERICAN HONDA MOTOR CO INC",
      "state": "OH",
      "street_address": "11000 STATE RT 347",
      "tri_facility_id": "43319HNDFM11000",
      "zip": "43319"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_offset` | The numeric offset to provide in subsequent requests to retrieve the next page of results, or null if on the last page. |
| `results[].tri_facility_id` | The unique identifier assigned to the facility by the Toxics Release Inventory program. |
| `results[].frs_registry_id` | The 12-digit Facility Registry Service identifier used across EPA databases. |
| `results[].name` | The operating name of the facility as reported to the TRI program. |
| `results[].closed` | Boolean flag indicating whether the TRI program records the facility as closed. |
| `results[].county_fips` | The 5-digit Federal Information Processing Standard (FIPS) code for the facility's county. |
| `results[].primary_naics` | The 6-digit North American Industry Classification System code representing the facility's primary industrial activity. |
| `results[].standardized_parent_company` | The EPA-standardized name of the facility's ultimate US parent corporation. |
| `results[].latitude` | The geographic latitude coordinate of the facility location in decimal degrees. |
| `results[].longitude` | The geographic longitude coordinate of the facility location in decimal degrees. |

### Notes

- At least one filter parameter is required; string filters match words in order, case-insensitively, anywhere in the target field.
- Pagination uses `limit` (between 1 and 100) and `offset`, with `next_offset` indicating the value for the next batch.
- Use the returned `tri_facility_id` with [data-epa/toxic-releases-tri-releases](toxic-releases-tri-releases.md) to look up specific chemical release amounts, or follow `frs_registry_id` to [data-epa/facility-registry-frs-facility](facility-registry-frs-facility.md) for comprehensive EPA facility records.
- Data comes from EPA Envirofacts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-epa/toxic-releases-search-tri-facilities.json`](../../../catalog/models/data-epa/toxic-releases-search-tri-facilities.json) · Store page: https://www.sandbase.ai/model/data-epa/toxic-releases-search-tri-facilities
