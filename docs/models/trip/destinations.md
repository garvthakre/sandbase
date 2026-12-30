# Trip.com Destinations API: pricing, parameters and code examples

`trip/destinations` · data API · Trip.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trip-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trip%2Fdestinations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List linked hotel city directories from the public hotels landing page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trip%2Fdestinations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trip%2Fdestinations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trip/destinations", "url": "https://www.trip.com/hotels/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trip/destinations', {'url': 'https://www.trip.com/hotels/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trip/destinations", {
  "url": "https://www.trip.com/hotels/"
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
	result, err := c.Run(ctx, "trip/destinations", sandbase.Params{
		"url": "https://www.trip.com/hotels/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trip/destinations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Pattern: ^https://www\.trip\.com/hotels/?$.  |

## Details

The Trip.com Destinations API returns links to featured hotel city directories found on the public Trip.com hotels landing page. It accepts a single `url` parameter pointing to the Trip.com hotels base URL. The response includes destination directory names, their corresponding listing URLs, and retrieval timestamps.

### Use cases

- Discovering city-level directory URLs to seed targeted hotel data collection.
- Mapping featured destination names to Trip.com internal listing IDs and path formats.
- Monitoring which city hotel hubs are highlighted on the main landing page over time.
- Extracting directory URLs to feed into [trip/hotels](hotels.md) for city-specific lodging searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trip/destinations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.trip.com/hotels/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Pattern: ^https://www\.trip\.com/hotels/?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": false,
  "observed_at_ms": 1798476601582,
  "records": [
    {
      "name": "Tokyo Hotels",
      "url": "https://www.trip.com/hotels/tokyo-hotels-list-228/"
    }
  ],
  "source_url": "https://www.trip.com/hotels/",
  "warnings": [
    "Published directory/profile content only. No date-specific availability, offers, tax-inclusive totals or booking. Room types do not establish vacancy. Source..."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `complete` | Boolean indicator showing whether the catalog represents an exhaustive directory list. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the landing page data was captured. |
| `records` | List of destination directory entries extracted from the landing page. |
| `records[].name` | Display title of the destination directory, such as the city name followed by 'Hotels'. |
| `records[].url` | Full web URL for the specific city hotel directory on Trip.com. |
| `source_url` | The exact target URL that was queried. |
| `warnings` | List of strings detailing scope constraints and data coverage boundaries. |

### Notes

- The `url` parameter must match the regular expression pattern `^https://www\.trip\.com/hotels/?$`.
- This endpoint does not return an exhaustive destination catalog; `complete` is returned as `false`.
- URLs from `records[].url` can be used to query individual city listings via [trip/hotels](hotels.md).
- Data comes from Trip.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trip/destinations.json`](../../../catalog/models/trip/destinations.json) · Store page: https://www.sandbase.ai/model/trip/destinations
