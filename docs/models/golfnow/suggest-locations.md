# GolfNow US Suggest Locations API: pricing, parameters and code examples

`golfnow/suggest-locations` · data API · GolfNow US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/golfnow-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=golfnow%2Fsuggest-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a place name into latitude/longitude for `courses_near`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fsuggest-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fsuggest-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "golfnow/suggest-locations", "query": "Dubsdread"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('golfnow/suggest-locations', {'query': 'Dubsdread'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("golfnow/suggest-locations", {
  "query": "Dubsdread"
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
	result, err := c.Run(ctx, "golfnow/suggest-locations", sandbase.Params{
		"query": "Dubsdread",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/golfnow/suggest-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum suggestions, 1-25 (default 10).  |
| `query` | string | yes | Place name prefix, 1-100 characters.  |

## Details

The GolfNow US Suggest Locations API resolves place names and city prefixes into geographic locations and coordinates. It requires a text query of 1 to 100 characters and accepts an optional limit to cap the number of returned matches.

### Use cases

- Populate an autocomplete search bar for users typing city or place names.
- Resolve user-entered locations to geographic coordinates for querying [golfnow/courses-near](courses-near.md).
- Validate and disambiguate location names before executing golf course searches.
- Provide location-based suggestions within golf booking and travel planning interfaces.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/golfnow/suggest-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Dubsdread"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum suggestions, 1-25 (default 10). |
| `query` | string | Yes | Place name prefix, 1-100 characters. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "country": "US",
  "locations": [],
  "observed_at_ms": 1798475855872,
  "query": "Dubsdread",
  "source": "golfnow.com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggested location records returned in the response array. |
| `country` | The ISO country code scope used for the location lookup, such as US. |
| `locations` | The list of suggested location objects containing matched place details and coordinates. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the query was executed. |
| `query` | The original search string sent in the request. |
| `source` | The identifier of the underlying data source platform. |

### Notes

- The `query` parameter must be between 1 and 100 characters long.
- The `limit` parameter defaults to 10 and accepts integer values ranging from 1 to 25.
- When no locations match the search string, `locations` returns an empty array and `count` is 0.
- Use the coordinates obtained from this endpoint as input coordinates for [golfnow/courses-near](courses-near.md).
- Data comes from GolfNow US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/golfnow/suggest-locations.json`](../../../catalog/models/golfnow/suggest-locations.json) · Store page: https://www.sandbase.ai/model/golfnow/suggest-locations
