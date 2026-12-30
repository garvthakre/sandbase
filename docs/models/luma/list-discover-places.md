# Luma List Discover Places API: pricing, parameters and code examples

`luma/list-discover-places` · data API · Luma · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/luma.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=luma%2Flist-discover-places#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Look up valid place_api_id or category_slug values before calling discover_events.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=luma%2Flist-discover-places#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=luma%2Flist-discover-places#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "luma/list-discover-places"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('luma/list-discover-places', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("luma/list-discover-places", {});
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
	result, err := c.Run(ctx, "luma/list-discover-places", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/luma/list-discover-places` with the body above minus `model`.

## Details

This API returns all discoverable Luma locations and event categories along with their IDs, slugs, and active event counts. It requires an empty request body with no query parameters. Use this endpoint to look up valid identifier values before querying event listings.

### Use cases

- Retrieve valid place API IDs to filter event searches by city.
- Fetch available event category slugs to populate discovery menus or category filters.
- Monitor active event counts across different cities to identify high-activity locations.
- Map city names to their corresponding IANA timezones and continents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/luma/list-discover-places" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "api_id": "cat-family",
      "event_count": 278,
      "name": "Family",
      "slug": "family",
      "url": "https://luma.com/family"
    }
  ],
  "categories_count": 12,
  "places": [
    {
      "api_id": "discplace-QCcNk3HXowOR97j",
      "continent": "Europe",
      "event_count": 57,
      "name": "London",
      "slug": "london",
      "timezone": "Europe/London",
      "url": "https://luma.com/london"
    }
  ],
  "places_count": 87,
  "source_url": "https://luma.com/discover"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of available event categories on Luma. |
| `categories[].api_id` | Unique identifier string for the category (e.g., cat-family). |
| `categories[].event_count` | Total number of active events currently associated with the category. |
| `categories[].slug` | URL-friendly string identifier for the category. |
| `categories_count` | Total number of categories returned in the response. |
| `places[]` | List of discoverable cities and locations. |
| `places[].api_id` | Unique identifier string for the place (e.g., discplace-QCcNk3HXowOR97j). |
| `places[].event_count` | Total number of active events currently hosted in this location. |
| `places[].timezone` | IANA timezone identifier for the location (e.g., Europe/London). |
| `places_count` | Total number of discoverable places returned in the response. |

### Notes

- The request body accepts an empty JSON object `{}` with no required or optional parameters.
- The response returns the complete list of discoverable places and categories in a single payload without pagination.
- Pass values from `places[].api_id` or `categories[].slug` into [luma/discover-events](discover-events.md) to filter event search results.
- Data comes from Luma and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/luma/list-discover-places.json`](../../../catalog/models/luma/list-discover-places.json) · Store page: https://www.sandbase.ai/model/luma/list-discover-places
