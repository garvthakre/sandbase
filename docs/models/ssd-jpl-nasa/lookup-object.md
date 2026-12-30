# JPL Horizons ephemerides Lookup Object API: pricing, parameters and code examples

`ssd-jpl-nasa/lookup-object` · data API · JPL Horizons ephemerides · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jpl-horizons-ephemerides.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ssd-jpl-nasa%2Flookup-object#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First step when you have a name (Mars, Voyager, Apophis, Halley, JWST) and need the exact Horizons target ID for object_data or an ephemeris.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ssd-jpl-nasa%2Flookup-object#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ssd-jpl-nasa%2Flookup-object#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ssd-jpl-nasa/lookup-object", "query": "voyager"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ssd-jpl-nasa/lookup-object', {'query': 'voyager'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ssd-jpl-nasa/lookup-object", {
  "query": "voyager"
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
	result, err := c.Run(ctx, "ssd-jpl-nasa/lookup-object", sandbase.Params{
		"query": "voyager",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ssd-jpl-nasa/lookup-object` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `group` | string |  | Limit to one group: ast asteroids, com comets, pln planets, sat natural satellites, sct spacecraft, mb major bodies, sb small bodies.  |
| `query` | string | yes | Name, designation (2004 MN4, 1P), SPK ID or MPC packed designation. Space sensitive.  |

## Details

This endpoint searches the JPL Horizons database to resolve names, designations, or aliases into cataloged solar system bodies and spacecraft. It takes a query string and an optional group filter, returning matched objects with their SPK IDs, classifications, and designations. These SPK IDs provide the exact identifiers needed to query detailed ephemerides or physical data.

### Use cases

- Resolving ambiguous names like 'Mars' into specific targets such as the planet body, barycenter, or associated spacecraft.
- Retrieving the negative SPK ID assigned to a specific space mission before calculating trajectory tables.
- Looking up minor planets by provisional or packed designations like '2004 MN4'.
- Filtering celestial searches strictly to specific categories such as comets or natural satellites.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ssd-jpl-nasa/lookup-object" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "voyager"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Limit to one group: ast asteroids, com comets, pln planets, sat natural satellites, sct spacecraft, mb major bodies, sb small bodies. |
| `query` | string | Yes | Name, designation (2004 MN4, 1P), SPK ID or MPC packed designation. Space sensitive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "group": null,
  "observed_at_ms": 1798473488540,
  "query": "voyager",
  "results": [
    {
      "aliases": [],
      "designation": "1977-084A",
      "name": "Voyager 1 (spacecraft)",
      "spkid": "-31",
      "type": "spacecraft"
    }
  ],
  "returned": 2,
  "source_url": "https://ssd.jpl.nasa.gov/api/horizons_lookup.api?sstr=voyager",
  "total": 2,
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search string submitted in the request. |
| `group` | The group filter applied to constrain object types, or null if no group was specified. |
| `results[].spkid` | The Horizons SPK identifier string used for subsequent ephemeris requests, where spacecraft often have negative IDs. |
| `results[].name` | The standard display name of the object, often including classification markers. |
| `results[].designation` | The primary international designation or catalog identifier for the body. |
| `results[].type` | The classification of the object, such as spacecraft, planet, or asteroid. |
| `returned` | The number of matching items included in the results array. |
| `total` | The total number of matching objects found across the database. |
| `truncated` | Boolean flag indicating whether matches exceeded the maximum return limit of 50 records. |

### Notes

- The query field is space-sensitive and supports common names, SPK IDs, standard designations (e.g., '1P', '2004 MN4'), and MPC packed designations.
- Use the group parameter to narrow results using codes: ast (asteroids), com (comets), pln (planets), sat (natural satellites), sct (spacecraft), mb (major bodies), or sb (small bodies).
- Responses return a maximum of 50 objects; if truncated is true, refine the search with a more specific query or a group filter.
- Data comes from JPL Horizons ephemerides and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ssd-jpl-nasa/lookup-object.json`](../../../catalog/models/ssd-jpl-nasa/lookup-object.json) · Store page: https://www.sandbase.ai/model/ssd-jpl-nasa/lookup-object
