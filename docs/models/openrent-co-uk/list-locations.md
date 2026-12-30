# OpenRent UK Rental Property Listings List Locations API: pricing, parameters and code examples

`openrent-co-uk/list-locations` · data API · OpenRent UK Rental Property Listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openrent-uk-rental-property-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openrent-co-uk%2Flist-locations#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Discovering valid UK city/area slugs and category search URLs covered by OpenRent.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openrent-co-uk%2Flist-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openrent-co-uk%2Flist-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openrent-co-uk/list-locations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openrent-co-uk/list-locations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openrent-co-uk/list-locations", {});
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
	result, err := c.Run(ctx, "openrent-co-uk/list-locations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openrent-co-uk/list-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum location entries to return (default 20, max 100).  |
| `query` | string |  | Optional substring filter on location name or slug (e.g. 'london', 'manchester', 'cambridge').  |
| `category` | string |  | Optional property category filter.  |

## Details

This API returns indexed UK towns, cities, and boroughs covered by OpenRent, along with their location slugs and search URLs. It accepts optional filters for location name or slug substring search, property category, and result count limits.

### Use cases

- Map user-entered UK city or town names to valid OpenRent location slugs.
- Discover direct search URLs for specific property types like flats or houses across UK boroughs.
- Populate location autocomplete fields and dropdown lists in rental search applications.
- Identify location parameters needed to query specific geographic markets in downstream search endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openrent-co-uk/list-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional property category filter. |
| `limit` | number | No | Maximum location entries to return (default 20, max 100). |
| `query` | string | No | Optional substring filter on location name or slug (e.g. 'london', 'manchester', 'cambridge'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "category": "all",
      "location": "London",
      "slug": "london",
      "url": "https://www.openrent.co.uk/properties-to-rent/london"
    }
  ],
  "matched": 12000,
  "returned": 20,
  "total_indexed": 12000,
  "url": "https://www.openrent.co.uk/sitemap-searches.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of location entries matching the filter criteria. |
| `items[].category` | Property category for the search entry, such as all, houses, or flats. |
| `items[].location` | Display name of the UK city, town, or borough. |
| `items[].slug` | URL-safe slug representing the location. |
| `items[].url` | Direct URL to the category search page on OpenRent. |
| `matched` | Total number of indexed entries matching the filter query. |
| `returned` | Number of location records included in this response. |
| `total_indexed` | Total count of indexed location records available in the directory. |
| `url` | Source sitemap URL where the directory index is compiled from. |

### Notes

- The limit parameter defaults to 20 items per request and accepts a maximum value of 100.
- Use query to filter location names and slugs by case-insensitive substrings like 'london' or 'cambridge'.
- Discovered location slugs can be passed into [openrent-co-uk/search-listings](search-listings.md) to search active rental listings for that area.
- Data comes from OpenRent UK Rental Property Listings and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openrent-co-uk/list-locations.json`](../../../catalog/models/openrent-co-uk/list-locations.json) · Store page: https://www.sandbase.ai/model/openrent-co-uk/list-locations
