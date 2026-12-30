# Kijiji Canada Lookup Location API: pricing, parameters and code examples

`kijiji-ca/lookup-location` · data API · Kijiji Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kijiji-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kijiji-ca%2Flookup-location#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get a location_id for search_listings from coordinates, or expand an id seen in results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Flookup-location#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Flookup-location#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kijiji-ca/lookup-location", "location_id": 1700203}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kijiji-ca/lookup-location', {'location_id': 1700203})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kijiji-ca/lookup-location", {
  "location_id": 1700203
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
	result, err := c.Run(ctx, "kijiji-ca/lookup-location", sandbase.Params{
		"location_id": 1700203,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kijiji-ca/lookup-location` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `latitude` | number |  | Latitude.  |
| `longitude` | number |  | Longitude.  |
| `location_id` | number |  | Kijiji location id (0 = Canada).  |

## Details

This API resolves either a numeric Kijiji location ID or a latitude and longitude coordinate pair into full location details. It returns localized English and French names along with the complete regional hierarchy from national level down to the specified area.

### Use cases

- Convert user GPS coordinates into a location ID to filter queries in search APIs.
- Resolve a location ID extracted from a listing into human-readable English and French place names.
- Determine parent administrative boundaries, such as province and metro area, for a given city.
- Verify the official Kijiji location hierarchy before submitting search requests.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kijiji-ca/lookup-location" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_id": 1700203}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `latitude` | number | No | Latitude. |
| `location_id` | number | No | Kijiji location id (0 = Canada). |
| `longitude` | number | No | Longitude. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "CA",
  "location": {
    "id": 1700203,
    "latitude": null,
    "longitude": null,
    "name": "Edmonton",
    "name_fr": "Ville d’Edmonton",
    "path": [
      {
        "id": 0,
        "name": "Canada",
        "name_fr": "Canada"
      }
    ]
  },
  "observed_at_ms": 1798478587898,
  "place": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code for the location, such as CA. |
| `location.id` | Unique integer identifier for the resolved Kijiji location. |
| `location.name` | English display name of the resolved location. |
| `location.name_fr` | French display name of the resolved location. |
| `location.path` | Ordered list of ancestor geographic divisions, ordered from country down to the immediate parent region. |
| `location.path[].id` | Unique integer identifier of an ancestor location in the hierarchy. |
| `location.path[].name` | English name of an ancestor location in the hierarchy. |
| `location.path[].name_fr` | French name of an ancestor location in the hierarchy. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the lookup record was processed. |

### Notes

- Requests require either a valid location_id integer or both latitude and longitude floating-point values; free-text place searches are not supported.
- A location_id value of 0 corresponds to the top-level national entity for Canada.
- Location IDs resolved through this endpoint can be passed directly to the location parameter in [kijiji-ca/search-listings](search-listings.md).
- Data comes from Kijiji Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kijiji-ca/lookup-location.json`](../../../catalog/models/kijiji-ca/lookup-location.json) · Store page: https://www.sandbase.ai/model/kijiji-ca/lookup-location
