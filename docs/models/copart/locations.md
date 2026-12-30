# Copart Locations API: pricing, parameters and code examples

`copart/locations` · data API · Copart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/copart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=copart%2Flocations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a yard's facility_id for location, or a yard_name for search_lots.location.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=copart%2Flocations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=copart%2Flocations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "copart/locations", "state": "TX"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('copart/locations', {'state': 'TX'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("copart/locations", {
  "state": "TX"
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
	result, err := c.Run(ctx, "copart/locations", sandbase.Params{
		"state": "TX",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/copart/locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring of the yard name or city, e.g. `dallas`.  |
| `state` | string |  | US state or Canadian province code, e.g. `TX`. Pattern: ^[A-Za-z]{2}$.  |
| `country` | string |  | Copart country code, e.g. `USA`. Pattern: ^[A-Za-z]{3}$.  |

## Details

This API returns a directory of Copart physical auction yards, providing each facility's ID, name, city, state, country, and website URL. Requests accept optional filter parameters for country code, two-letter state or province code, and a text query substring. If no query parameters are provided, the API returns all approximately 220 auction locations.

### Use cases

- Find a yard's numeric facility ID to retrieve operating details from copart/location.
- Look up exact yard name strings to filter inventory searches in copart/search-lots.
- List all active salvage yards operating within a specific state or province.
- Search for nearby Copart facilities by typing a city or yard name fragment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/copart/locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state": "TX"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Copart country code, e.g. `USA`. Pattern: ^[A-Za-z]{3}$. |
| `query` | string | No | Case-insensitive substring of the yard name or city, e.g. `dallas`. |
| `state` | string | No | US state or Canadian province code, e.g. `TX`. Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 18,
  "locations": [
    {
      "city": "WILMER",
      "country_code": "USA",
      "facility_id": 181,
      "name": "TX - Dallas South",
      "state_code": "TX",
      "state_name": "TEXAS",
      "url": "https://www.copart.com/locations/dallas-south-tx-181"
    }
  ],
  "observed_at_ms": 1798478635467
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of auction yard locations returned in the response. |
| `locations[]` | A list of Copart physical auction facilities matching the search criteria. |
| `locations[].facility_id` | The unique numeric identifier assigned to the auction yard by Copart. |
| `locations[].name` | The standard display name of the yard, typically including the state code prefix. |
| `locations[].city` | The city where the physical auction yard is located. |
| `locations[].state_code` | The two-letter postal code for the state or province. |
| `locations[].state_name` | The full name of the state or province in uppercase. |
| `locations[].country_code` | The three-letter ISO country code for the facility location, such as USA. |
| `locations[].url` | The direct web address to the facility's detail page on Copart's website. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data snapshot was generated. |

### Notes

- The `state` parameter requires a two-letter code (like `TX`), and `country` requires a three-letter code (like `USA`).
- The `query` parameter matches substrings case-insensitively against both the yard name and city fields.
- Pass `facility_id` into [copart/location](location.md) for complete yard details, or use `name` in [copart/search-lots](search-lots.md) to filter lot inventory by location.
- Data comes from Copart and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/copart/locations.json`](../../../catalog/models/copart/locations.json) · Store page: https://www.sandbase.ai/model/copart/locations
