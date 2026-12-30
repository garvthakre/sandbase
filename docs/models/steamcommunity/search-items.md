# Steam Community Workshop and discussions Search Items API: pricing, parameters and code examples

`steamcommunity/search-items` · data API · Steam Community Workshop and discussions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steam-community-workshop-and-discussions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steamcommunity%2Fsearch-items#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search public Steam Workshop items by game app ID and text query. Retrieve file metadata, user engagement counts, star ratings, and direct URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steamcommunity%2Fsearch-items#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steamcommunity%2Fsearch-items#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steamcommunity/search-items", "app_id": 294100, "query": "harmony"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steamcommunity/search-items', {'app_id': 294100, 'query': 'harmony'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steamcommunity/search-items", {
  "app_id": 294100,
  "query": "harmony"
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
	result, err := c.Run(ctx, "steamcommunity/search-items", sandbase.Params{
		"app_id": 294100,
		"query": "harmony",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steamcommunity/search-items` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 30 results. Default 1.  |
| `sort` | string |  | Result order. relevance (default), most_recent (newest first), last_updated, top_rated, trending (last 7 days).  |
| `query` | string | yes | Search text, e.g. harmony.  |
| `app_id` | number | yes | Steam app id of the game whose Workshop to search, e.g. 294100 for RimWorld, 4000 for Garry's Mod.  |

## Details

Searches public Steam Workshop items for a specified game using keyword text matched against item titles and descriptions. Requires a Steam app ID and returns a paginated list of up to 30 Workshop items along with summary statistics and total match counts. Results include file metadata, user engagement counts, star ratings, and direct URLs.

### Use cases

- Find and display popular or trending mods for a specific game within a community tool.
- Track subscription, favorite, and view counts for mods matching specific keyword queries.
- Filter Workshop items by compatibility tags, star ratings, or file sizes.
- Obtain published file IDs to fetch full item details and required dependencies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steamcommunity/search-items" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"app_id": 294100, "query": "harmony"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `app_id` | number | Yes | Steam app id of the game whose Workshop to search, e.g. 294100 for RimWorld, 4000 for Garry's Mod. |
| `page` | number | No | 1-based page of 30 results. Default 1. |
| `query` | string | Yes | Search text, e.g. harmony. |
| `sort` | string | No | Result order. relevance (default), most_recent (newest first), last_updated, top_rated, trending (last 7 days). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "app_id": 294100,
  "app_name": "RimWorld",
  "items": [
    {
      "app_id": 294100,
      "created_at": "2020-02-28T18:13:27Z",
      "favorited": 145852,
      "file_size_bytes": 7854143,
      "preview_image_url": "https://images.steamusercontent.com/ugc/779624067826598337/7EED02FFB4AE4DA8D029623C2C82F5D8F0FD77FF/",
      "published_file_id": "2009463077",
      "required_items_count": 0,
      "short_description": "Harmony is the shared patch library used by many RimWorld mods. This mod provides Harmony to the game so other mods can depend on one common version instead ...",
      "star_rating": 5,
      "subscriptions": 3409793,
      "tags": [
        "Mod"
      ],
      "time_created": 1582913607,
      "time_updated": 1797094663,
      "title": "Harmony",
      "total_votes": 28974,
      "updated_at": "2026-12-12T16:57:43Z",
      "url": "https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077",
      "views": 3012786
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798478111570,
  "page": 1,
  "query": "harmony",
  "sort": "relevance",
  "total_count": 7912,
  "total_pages": 264
}
```

### Response fields

| Field | Meaning |
|---|---|
| `app_id` | Steam application ID of the game whose Workshop was searched. |
| `items[].published_file_id` | Unique numeric string identifier for the Steam Workshop item. |
| `items[].title` | Display title of the Workshop item. |
| `items[].short_description` | Truncated plain text description of the Workshop item. |
| `items[].file_size_bytes` | Size of the Workshop file in bytes. |
| `items[].subscriptions` | Total number of Steam users subscribed to the item. |
| `items[].star_rating` | Community rating score on a scale from 1 to 5. |
| `items[].required_items_count` | Number of prerequisite items or dependency mods required for this item to function. |
| `items[].tags[]` | Category and version labels assigned to the Workshop item. |
| `total_count` | Total number of Workshop items matching the search query across all pages. |

### Notes

- Results are paginated in sets of up to 30 items; use the integer from `next_page` in the `page` parameter to retrieve the next set.
- Supported sort values are `relevance` (default), `most_recent`, `last_updated`, `top_rated`, and `trending`.
- Pass an item's `published_file_id` to [steamcommunity/get-item](get-item.md) to retrieve its full description, author details, and required dependencies.
- Data comes from Steam Community Workshop and discussions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steamcommunity/search-items.json`](../../../catalog/models/steamcommunity/search-items.json) · Store page: https://www.sandbase.ai/model/steamcommunity/search-items
