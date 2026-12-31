# Campspot Park Directory API: pricing, parameters and code examples

`campspot/list-parks` · data API · Campspot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/campspot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=campspot%2Flist-parks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate every park on the marketplace or find a park by a word in its slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Flist-parks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=campspot%2Flist-parks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "campspot/list-parks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('campspot/list-parks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("campspot/list-parks", {});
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
	result, err := c.Run(ctx, "campspot/list-parks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/campspot/list-parks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Case-insensitive substring of the aggregator slug (e.g. "yellowstone", "-tx").  |
| `offset` | number |  | Offset.  |

## Details

This API returns the full catalog of park pages listed on Campspot's marketplace, including aggregator slugs, URLs, and sitemap last-modified dates. Requests accept optional pagination parameters and an optional slug substring filter. It operates without requiring any mandatory inputs.

### Use cases

- Build a complete index of all campground listings available on Campspot.
- Filter parks by state abbreviation or name fragment matching against the slug.
- Detect recently updated park listings using sitemap last-modified dates.
- Gather public Campspot marketplace URLs for directory cross-referencing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/campspot/list-parks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `query` | string | No | Case-insensitive substring of the aggregator slug (e.g. "yellowstone", "-tx"). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "limit": 100,
  "next_offset": 100,
  "observed_at_ms": 1798473192363,
  "offset": 0,
  "parks": [
    {
      "aggregator_slug": "10-acres-campground-rv-park",
      "last_modified": "2023-07-31",
      "park_url": "https://www.campspot.com/park/10-acres-campground-rv-park"
    }
  ],
  "query": null,
  "total": 3212
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of park records returned in the current response page. |
| `limit` | The maximum number of records requested per page. |
| `next_offset` | The offset value to pass in subsequent requests to fetch the next page of records. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the catalog data was captured. |
| `offset` | The starting index offset applied to the current response page. |
| `parks[].aggregator_slug` | The URL slug identifier assigned to the park listing. |
| `parks[].last_modified` | The date the park entry was last updated in the sitemap, in YYYY-MM-DD format. |
| `parks[].park_url` | The canonical marketplace URL for the park listing. |
| `total` | The total number of parks matching the query in the catalog. |

### Notes

- Pagination is controlled using `limit` and `offset`, with `next_offset` indicating the next page position.
- The `query` parameter performs a case-insensitive substring search strictly against `aggregator_slug`.
- Marketplace slugs cannot be used directly for booking queries; use [campspot/search-parks](search-parks.md) or [campspot/suggest-locations](suggest-locations.md) to resolve listings to a numeric `park_id`.
- Data comes from Campspot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/campspot/list-parks.json`](../../../catalog/models/campspot/list-parks.json) · Store page: https://www.sandbase.ai/model/campspot/list-parks
