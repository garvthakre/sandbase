# Apple Maps Autocomplete Suggestions API: pricing, parameters and code examples

`apple-maps/search-suggest` · data API · Apple Maps · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-maps.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apple-maps%2Fsearch-suggest#inspect)

**Price:** $0.0015 per run in this example (actual price may vary) · **Modes:** sync

Look up query completions and place recommendations for search terms on Apple Maps.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.0015 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0015)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apple-maps%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apple-maps%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apple-maps/search-suggest", "keyword": "coffee"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apple-maps/search-suggest', {'keyword': 'coffee'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apple-maps/search-suggest", {
  "keyword": "coffee"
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
	result, err := c.Run(ctx, "apple-maps/search-suggest", sandbase.Params{
		"keyword": "coffee",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apple-maps/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `keyword` | string | yes | What a user has typed into the Apple Maps search box for search_suggest; a partial word such as pizz or starbu works.  |
| `latitude` | string |  | Latitude from -90 to 90 for search_suggest. Given together with longitude, suggestions are for places near that point; without both, the platform uses its own default location.  |
| `longitude` | string |  | Longitude from -180 to 180 for search_suggest, given together with latitude. Passing only one of the two is rejected.  |

## Details

This endpoint returns ranked autocomplete suggestions including search keywords and specific venues based on partial text inputs. It requires a search keyword and optionally accepts geographic coordinates to prioritize nearby places. Results return in a single list of up to 15 items without pagination.

### Use cases

- Power autocomplete input boxes in mapping and navigation interfaces.
- Retrieve Apple Maps place IDs and addresses from partial venue names.
- Identify top recommended search terms around a specific geographic coordinate.
- Resolve ambiguous search inputs to exact location coordinates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apple-maps/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "coffee"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | What a user has typed into the Apple Maps search box for search_suggest; a partial word such as pizz or starbu works. |
| `latitude` | string | No | Latitude from -90 to 90 for search_suggest. Given together with longitude, suggestions are for places near that point; without both, the platform uses its own default location. |
| `longitude` | string | No | Longitude from -180 to 180 for search_suggest, given together with latitude. Passing only one of the two is rejected. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 13,
  "platform": "apple_maps",
  "results": [
    {
      "collected_at": "2026-12-27T14:47:28+00:00",
      "keyword": "Coffee",
      "platform": "apple_maps",
      "rank": 1,
      "type": "query"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggestion items returned in the response. |
| `results[].type` | The suggestion category, returned as either query for search terms or place for specific venues. |
| `results[].rank` | The ordered position of the suggestion starting from 1. |
| `results[].keyword` | The suggested search query string or the venue name for place results. |
| `results[].place_id` | The numeric identifier for the place record. |
| `results[].apple_place_id` | The alphanumeric Apple Maps identifier for the venue. |
| `results[].address` | The full street address for place suggestions. |
| `results[].lat` | The geographic latitude coordinate for place suggestions. |
| `results[].lng` | The geographic longitude coordinate for place suggestions. |

### Notes

- Latitude and longitude must be supplied together; providing only one coordinate causes an error.
- The endpoint returns one unpaginated set of results, usually 15 or fewer items.
- Setting the limit parameter trims the returned array to at most that number of items.
- Identical queries return cached results for approximately 10 minutes.

### Pricing

$0.0015 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apple-maps/search-suggest.json`](../../../catalog/models/apple-maps/search-suggest.json) · Store page: https://www.sandbase.ai/model/apple-maps/search-suggest
