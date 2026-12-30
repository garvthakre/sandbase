# Recreation.gov Suggest API: pricing, parameters and code examples

`recreation/suggest` · data API · Recreation.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/recreation-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=recreation%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a partial or ambiguous name to an entity id or to coordinates before `search`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "recreation/suggest", "query": "Yosemite National Park"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('recreation/suggest', {'query': 'Yosemite National Park'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("recreation/suggest", {
  "query": "Yosemite National Park"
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
	result, err := c.Run(ctx, "recreation/suggest", sandbase.Params{
		"query": "Yosemite National Park",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/recreation/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Partial name, 1-100 characters.  |

## Details

This API returns autocomplete suggestions for recreation entities and geocoded places based on partial name queries. Responses include entity identifiers, coordinates, administrative categories, and direct page links. It accepts a single query string of up to 100 characters.

### Use cases

- Powering autocomplete search bars in travel and outdoor trip-planning apps.
- Resolving user-entered park or permit names into specific entity IDs.
- Fetching geographic coordinates for a destination before running location-based searches.
- Linking users directly to official recreation pages using resolved entity source URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/recreation/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Yosemite National Park"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Partial name, 1-100 characters. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "inventory": [
    {
      "city": "Yosemite National Park",
      "country": "United States",
      "entity_type": "recarea",
      "id": "2991",
      "latitude": 37.848833,
      "longitude": -119.557187,
      "name": "Yosemite National Park",
      "org_name": "National Park Service",
      "parent_name": null,
      "preview_image_url": "https://cdn.recreation.gov/public/2026/06/30/19/50/2991_37aeb152-0676-42f0-95e7-af5d552da68b_700.webp",
      "source_url": "https://www.recreation.gov/gateways/2991",
      "state": "California",
      "text": "Yosemite National Park",
      "type_label": "Rec Area"
    }
  ],
  "observed_at_ms": 1798473196245,
  "places": [
    {
      "city": "Yosemite National Park",
      "country": "United States",
      "latitude": 37.749375,
      "longitude": -119.588651,
      "name": "Yosemite National Park",
      "state": "California",
      "text": "Yosemite National Park, California"
    }
  ],
  "query": "Yosemite National Park"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `inventory[]` | List of matching Recreation.gov assets such as recreation areas, permits, and site passes. |
| `inventory[].id` | Unique identifier for the inventory entity. |
| `inventory[].entity_type` | Classification code for the entity, such as 'recarea', 'permit', or 'pass'. |
| `inventory[].latitude` | Latitude coordinate of the entity in decimal degrees. |
| `inventory[].longitude` | Longitude coordinate of the entity in decimal degrees. |
| `inventory[].source_url` | Direct URL to the entity details on Recreation.gov, or null if unavailable. |
| `places[]` | List of broader geographic locations that match the search term. |
| `places[].latitude` | Latitude coordinate of the geocoded place in decimal degrees. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response was retrieved. |

### Notes

- The query string must be between 1 and 100 characters.
- Results are divided into specific Recreation.gov assets in the `inventory` array and general geographic entities in the `places` array.
- Coordinates and entity IDs from this response can be supplied directly to [recreation/search](search.md) or [recreation/permit-availability](permit-availability.md).
- Data comes from Recreation.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/recreation/suggest.json`](../../../catalog/models/recreation/suggest.json) · Store page: https://www.sandbase.ai/model/recreation/suggest
