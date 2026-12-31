# Nintendo Release Schedule API: pricing, parameters and code examples

`nintendo/list-releases` · data API · Nintendo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nintendo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nintendo%2Flist-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking upcoming Nintendo release schedules, pre-orders, or newly launched Switch / Switch 2 games.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nintendo%2Flist-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nintendo%2Flist-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nintendo/list-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nintendo/list-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nintendo/list-releases", {});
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
	result, err := c.Run(ctx, "nintendo/list-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nintendo/list-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page index (default 0).  |
| `limit` | number |  | Number of games per page (default 20, max 50).  |
| `platform` | string |  | Optional platform filter (e.g. Nintendo Switch, Nintendo Switch 2).  |
| `availability` | string |  | Optional availability filter (e.g. Coming soon, Pre-order, New releases).  |

## Details

This API retrieves a paginated list of the newest and upcoming Nintendo game releases ordered by release date descending. It accepts optional filters for platform, release availability status, page index, and page limit. Results include release dates, pricing, publisher details, and Nintendo Store URLs.

### Use cases

- Track upcoming Nintendo Switch and Switch 2 game release dates.
- Monitor titles currently available for pre-order in the Nintendo Store.
- Display newly launched Nintendo console games in a gaming database or storefront.
- Identify announced games from specific publishers like Nintendo that lack confirmed final pricing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nintendo/list-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `availability` | string | No | Optional availability filter (e.g. Coming soon, Pre-order, New releases). |
| `limit` | number | No | Number of games per page (default 20, max 50). |
| `page` | number | No | 0-based page index (default 0). |
| `platform` | string | No | Optional platform filter (e.g. Nintendo Switch, Nintendo Switch 2). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "games": [
    {
      "availability": [
        "Pre-order"
      ],
      "developer": null,
      "discounted": false,
      "esrb_rating": "E10",
      "final_price": 69.99,
      "genres": [],
      "has_dlc": false,
      "image_url": "https://assets.nintendo.com/image/upload/store/software/switch2/70010000135065/eb70e658b976eace2e7028f4c2fe1dd8a431919403bb3ed03c1c2fb4f69d8dd6",
      "nsuid": "70010000135065",
      "object_id": "7100135065",
      "percent_off": null,
      "platform": "Nintendo Switch 2",
      "platforms": [
        "Nintendo Switch 2"
      ],
      "player_count": "2+",
      "publisher": "Nintendo",
      "regular_price": 69.99,
      "release_date": "2027-03-04T00:00:00.000Z",
      "release_date_display": "03/04/2027",
      "sale_price": null,
      "title": "Kirby™ and the World Beyond",
      "url": "https://www.nintendo.com/us/store/products/kirby-and-the-world-beyond-switch-2/",
      "url_key": "kirby-and-the-world-beyond-switch-2"
    }
  ],
  "page": 0,
  "source_url": "https://u3b6gr4ua3-dsn.algolia.net/1/indexes/store_game_en_us_release_des/query",
  "total": 35642,
  "total_pages": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `games[].title` | The official display title of the game. |
| `games[].nsuid` | Unique 14-digit Nintendo software identifier. |
| `games[].availability[]` | Release or purchasing status tags, such as 'Pre-order' or 'Coming soon'. |
| `games[].final_price` | The current purchase price in USD, or null if unannounced. |
| `games[].release_date` | The release date formatted as an ISO 8601 UTC timestamp. |
| `games[].release_date_display` | Human-readable release date or launch year string. |
| `games[].platform` | The primary hardware platform for the title, such as 'Nintendo Switch 2'. |
| `page` | The 0-based index of the current results page. |
| `total` | Total count of game titles matching the query across all pages. |
| `total_pages` | The total number of available pages for the query. |

### Notes

- Pagination uses a 0-based `page` index with a default `limit` of 20 and a maximum of 50 items per request.
- Unreleased games without finalized sales details return null for pricing fields and empty arrays for genres.
- To look up detailed information on a specific title using its identifier, use [nintendo/get-game](get-game.md), or use [nintendo/search-games](search-games.md) to query games by keyword.
- Data comes from Nintendo and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nintendo/list-releases.json`](../../../catalog/models/nintendo/list-releases.json) · Store page: https://www.sandbase.ai/model/nintendo/list-releases
