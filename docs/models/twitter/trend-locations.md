# Twitter Trend Locations API: pricing, parameters and code examples

`twitter/trend-locations` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Ftrend-locations#inspect)

**Price:** variable (reference: $0.0007) · **Modes:** sync

List all geographical locations where X (Twitter) tracks trending topics, including cities, countries, and global regions. Requires no input parameters.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0007**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Ftrend-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Ftrend-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/trend-locations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/trend-locations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/trend-locations", {});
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
	result, err := c.Run(ctx, "twitter/trend-locations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/trend-locations` with the body above minus `model`.

## Details

This endpoint returns the complete list of places available for trending topic queries on X (Twitter). Each record includes place names, country codes, parent identifiers, and unique location IDs. No input parameters are required to retrieve the list.

### Use cases

- Map user-selected cities or countries to specific location IDs for trend queries.
- Discover which global cities and countries currently support trend tracking.
- Build location selection dropdowns for social media analytics tools.
- Group regional cities under their parent country IDs for hierarchical filtering.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/trend-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "locations": [
      {
        "country": null,
        "countryCode": null,
        "id": "1",
        "name": "Worldwide",
        "parentId": null,
        "placeType": "Supername"
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Boolean indicator showing if location data was retrieved. |
| `data.locations[]` | Array of geographic locations where trends are tracked. |
| `data.locations[].country` | Name of the country where the place resides, or null for worldwide entries. |
| `data.locations[].countryCode` | Two-letter ISO country code for the location, or null if not applicable. |
| `data.locations[].id` | Unique location identifier (WOEID) used in trend queries. |
| `data.locations[].name` | Display name of the city, country, or territory. |
| `data.locations[].parentId` | Identifier of the enclosing parent location, such as a country ID. |
| `data.locations[].placeType` | Classification of the geographic area, such as Town or Supername. |

### Notes

- Requires an empty JSON object as the request body.
- Global entries such as Worldwide contain null values for country, countryCode, and parentId.
- Returns the entire collection of available locations in a single response without pagination.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0007 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/trend-locations.json`](../../../catalog/models/twitter/trend-locations.json) · Store page: https://www.sandbase.ai/model/twitter/trend-locations
