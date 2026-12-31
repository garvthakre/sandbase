# USACE National Inventory of Dams Filtered Directory API: pricing, parameters and code examples

`nid-sec-usace-army-mil/dams-list-dams` · data API · USACE National Inventory of Dams · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usace-national-inventory-of-dams.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nid-sec-usace-army-mil%2Fdams-list-dams#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search dams by state code, county, name, or hazard level. Access coordinates, structural heights, owner names, and emergency action plan statuses.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nid-sec-usace-army-mil%2Fdams-list-dams#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nid-sec-usace-army-mil%2Fdams-list-dams#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nid-sec-usace-army-mil/dams-list-dams", "state_code": "DE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nid-sec-usace-army-mil/dams-list-dams', {'state_code': 'DE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nid-sec-usace-army-mil/dams-list-dams", {
  "state_code": "DE"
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
	result, err := c.Run(ctx, "nid-sec-usace-army-mil/dams-list-dams", sandbase.Params{
		"state_code": "DE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nid-sec-usace-army-mil/dams-list-dams` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Optional case-insensitive dam name substring filter.  |
| `limit` | number |  | Limit.  |
| `county` | string |  | Optional case-insensitive county substring filter.  |
| `hazard` | string |  | Optional hazard potential filter.  |
| `offset` | number |  | Offset.  |
| `state_code` | string | yes | Two-letter US state or territory postal code (e.g. DE, NV, TX). Pattern: ^[A-Za-z]{2}$.  |

## Details

This API retrieves records from the National Inventory of Dams for a specified US state or territory. Requests require a two-letter state postal code, with optional filters for dam name, county, hazard classification, and pagination. Returned data includes geographic coordinates, structural heights, owner names, and emergency action plan statuses.

### Use cases

- Cataloging all high-hazard potential dams within a state for regional flood risk assessments.
- Locating all dams within a specific county to verify local water infrastructure inventory.
- Plotting state dam locations on GIS maps using latitude and longitude coordinates.
- Filtering state-level dams by name substrings to find specific reservoirs or barriers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nid-sec-usace-army-mil/dams-list-dams" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state_code": "DE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `county` | string | No | Optional case-insensitive county substring filter. |
| `hazard` | string | No | Optional hazard potential filter. |
| `limit` | number | No | Limit. |
| `name` | string | No | Optional case-insensitive dam name substring filter. |
| `offset` | number | No | Offset. |
| `state_code` | string | Yes | Two-letter US state or territory postal code (e.g. DE, NV, TX). Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "has_more": true,
    "next_offset": 50
  },
  "dams": [
    {
      "county": "Kent",
      "data_updated": "02/12/2025",
      "eap_status": "Not Required",
      "federal_id": "DE00035",
      "hazard_potential": "High",
      "id": "467513",
      "latitude": 39.09594,
      "longitude": -75.52848,
      "name": "Voshell Pond Dam",
      "nid_height_ft": 14,
      "nid_id": "DE00035",
      "owner_names": "MARGARET LINGO"
    }
  ],
  "returned_count": 50,
  "state_code": "DE",
  "total_count": 83
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dams[].name` | The official or common name of the dam. |
| `dams[].nid_id` | The National Inventory of Dams identifier assigned to the structure. |
| `dams[].hazard_potential` | The hazard potential rating indicating downstream risk level, such as 'High' or 'Low'. |
| `dams[].nid_height_ft` | The structural height of the dam in feet. |
| `dams[].latitude` | The latitude coordinate of the dam in decimal degrees. |
| `dams[].longitude` | The longitude coordinate of the dam in decimal degrees. |
| `dams[].county` | The county in which the dam is located. |
| `dams[].owner_names` | The recorded names of the entities or individuals that own the dam. |
| `continuation.next_offset` | The offset value to provide in the next request to fetch the subsequent page of results. |
| `total_count` | The total number of dams matching the query within the specified state. |

### Notes

- The `state_code` parameter requires a two-letter US postal code matching the pattern ^[A-Za-z]{2}$.
- Pagination uses `limit` and `offset`, with `continuation.has_more` indicating whether further records exist.
- The `county` and `name` filters are case-insensitive substring matches.
- To fetch detailed data for an individual dam by its identifier, use [nid-sec-usace-army-mil/dams-get-dam](dams-get-dam.md).
- Data comes from USACE National Inventory of Dams and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nid-sec-usace-army-mil/dams-list-dams.json`](../../../catalog/models/nid-sec-usace-army-mil/dams-list-dams.json) · Store page: https://www.sandbase.ai/model/nid-sec-usace-army-mil/dams-list-dams
