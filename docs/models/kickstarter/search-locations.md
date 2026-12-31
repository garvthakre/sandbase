# Kickstarter Location Search API: pricing, parameters and code examples

`kickstarter/search-locations` · data API · Kickstarter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kickstarter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kickstarter%2Fsearch-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a city or region name into a `woe_id` before filtering search_projects by location.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kickstarter%2Fsearch-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kickstarter%2Fsearch-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kickstarter/search-locations", "term": "austin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kickstarter/search-locations', {'term': 'austin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kickstarter/search-locations", {
  "term": "austin"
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
	result, err := c.Run(ctx, "kickstarter/search-locations", sandbase.Params{
		"term": "austin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kickstarter/search-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Place name prefix, e.g. `austin`, `berlin`.  |

## Details

This API searches Kickstarter's geographic database to return matching places with their unique identifiers, display names, and regional classifications. It requires a single string input parameter named term representing a place name prefix. The resulting IDs can be used to filter location-based project queries.

### Use cases

- Look up a town or city's numeric location ID to filter campaigns in search queries.
- Power location autocomplete input fields in project discovery interfaces.
- Map user-entered place strings to standardized Kickstarter discovery URLs and slugs.
- Determine the geographic classification of a location, such as Town or Suburb.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kickstarter/search-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "austin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `term` | string | Yes | Place name prefix, e.g. `austin`, `berlin`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "locations": [
    {
      "country": "US",
      "discover_url": "https://www.kickstarter.com/discover/places/austin-tx",
      "displayable_name": "Austin, TX",
      "expanded_country": "United States",
      "id": 2357536,
      "is_root": false,
      "localized_name": "Austin",
      "name": "Austin",
      "short_name": "Austin, TX",
      "slug": "austin-tx",
      "state": "TX",
      "type": "Town"
    }
  ],
  "observed_at_ms": 1797196958631,
  "term": "austin",
  "total_hits": 106082
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of location records returned in the current response, up to a maximum of 20. |
| `locations[].id` | The unique numerical identifier (WOE ID) for the place, used for filtering project searches. |
| `locations[].name` | The primary name of the place without state or country qualifications. |
| `locations[].displayable_name` | The formatted full display name including town and state or country qualifiers. |
| `locations[].country` | The two-letter ISO country code where the location resides. |
| `locations[].state` | The state or regional administrative code where the place is located. |
| `locations[].slug` | The URL slug used by Kickstarter for regional discovery pages. |
| `locations[].type` | The geographic entity type, such as Town or Suburb. |
| `total_hits` | The total number of matching locations found across the database for the given search term. |

### Notes

- The API accepts a prefix string in the term parameter and caps results to 20 items per request.
- Use the returned locations[].id value as the location filter in [kickstarter/search-projects](search-projects.md).
- When no places match the queried term, locations returns an empty array and total_hits is 0.
- Data comes from Kickstarter and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kickstarter/search-locations.json`](../../../catalog/models/kickstarter/search-locations.json) · Store page: https://www.sandbase.ai/model/kickstarter/search-locations
