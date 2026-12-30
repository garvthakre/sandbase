# U-Haul Suggest Locations API: pricing, parameters and code examples

`uhaul/suggest-locations` · data API · U-Haul · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-haul.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=uhaul%2Fsuggest-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Normalise a free-text place into the exact `pickup_location` / `dropoff_location` string before calling `search_truck_rates`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=uhaul%2Fsuggest-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=uhaul%2Fsuggest-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "uhaul/suggest-locations", "term": "Phoenix, AZ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('uhaul/suggest-locations', {'term': 'Phoenix, AZ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("uhaul/suggest-locations", {
  "term": "Phoenix, AZ"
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
	result, err := c.Run(ctx, "uhaul/suggest-locations", sandbase.Params{
		"term": "Phoenix, AZ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/uhaul/suggest-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Partial or full place name or postal code, e.g. `Phoen` or `Phoenix, AZ`.  |
| `max_results` | number |  | Maximum suggestions to ask for (the site form uses 15).  |

## Details

This API returns canonical location suggestions matching a partial or full city, state, or postal code. It requires a text search term and can optionally take a maximum result count. The output provides standardized location strings designed for downstream search queries.

### Use cases

- Powering autocomplete dropdowns in moving truck booking interfaces.
- Resolving postal codes into canonical city and state combinations.
- Validating user-entered place names against valid U-Haul service areas.
- Normalizing free-text inputs prior to calling [uhaul/search-truck-rates](search-truck-rates.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/uhaul/suggest-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "Phoenix, AZ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_results` | number | No | Maximum suggestions to ask for (the site form uses 15). |
| `term` | string | Yes | Partial or full place name or postal code, e.g. `Phoen` or `Phoenix, AZ`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "observed_at_ms": 1798473230887,
  "source_url": "https://www.uhaul.com/suggest.axd?maxResults=15&type=geo-all&term=Phoenix%2C+AZ",
  "suggestions": [
    {
      "label": "Phoenix, AZ",
      "value": "Phoenix, AZ"
    }
  ],
  "term": "Phoenix, AZ"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of location suggestions returned in the response. |
| `observed_at_ms` | Timestamp of the request expressed as Unix epoch time in milliseconds. |
| `source_url` | The underlying request URL including query string parameters. |
| `suggestions[]` | Array of matching location suggestion objects. |
| `suggestions[].label` | Display text for the matched location, typically in 'City, ST' format. |
| `suggestions[].value` | Canonical location string accepted as an exact parameter value by U-Haul search forms. |
| `term` | The original query string submitted for auto-suggestion. |

### Notes

- Unrecognized or invalid query terms return an empty `suggestions` array with a `count` of 0.
- The `term` parameter accepts partial place names like 'Phoen' as well as full names or postal codes.
- Pass the resulting `suggestions[].value` string into [uhaul/search-truck-rates](search-truck-rates.md) as the pickup or drop-off location.
- Data comes from U-Haul and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/uhaul/suggest-locations.json`](../../../catalog/models/uhaul/suggest-locations.json) · Store page: https://www.sandbase.ai/model/uhaul/suggest-locations
