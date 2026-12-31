# Steam Game Deals API: pricing, parameters and code examples

`steam/browse-games` · data API · Steam · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steam.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steam%2Fbrowse-games#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Free games feed (filter free) or a deal feed (filter discounted, optionally min_discount_percent).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steam%2Fbrowse-games#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steam%2Fbrowse-games#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steam/browse-games", "count": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steam/browse-games', {'count': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steam/browse-games", {
  "count": 10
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
	result, err := c.Run(ctx, "steam/browse-games", sandbase.Params{
		"count": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steam/browse-games` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `count` | number |  | Page size, 1 to 50. Default 20.  |
| `start` | number |  | Zero-based offset into the result list; use next_start from the previous page.  |
| `filter` | string |  | free: only free items; discounted: only items with an active discount of at least min_discount_percent.  |
| `country` | string |  | ISO 3166-1 alpha-2 storefront country (cc); prices and currency follow it. Default US. Pattern: ^[A-Za-z]{2}$.  |
| `language` | string |  | Steam language name for localized text, e.g. english, german, french. Default english. Pattern: ^[a-z]{2,20}$.  |
| `min_discount_percent` | number |  | Only with filter discounted: minimum active discount percentage. Default 1.  |

## Details

This API retrieves a paginated list of games from the Steam store catalog filtered by free-to-play titles or active discounts. It accepts parameters such as filter type, pagination offsets, page size, storefront country code, language, and minimum discount percentage.

### Use cases

- Building an automated feed that alerts users to newly discounted Steam games.
- Displaying a catalog of top free-to-play games within a gaming hub.
- Tracking upcoming titles and their release status across different regional storefronts.
- Filtering deals by specific minimum discount thresholds for price-tracking websites.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steam/browse-games" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"count": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | number | No | Page size, 1 to 50. Default 20. |
| `country` | string | No | ISO 3166-1 alpha-2 storefront country (cc); prices and currency follow it. Default US. Pattern: ^[A-Za-z]{2}$. |
| `filter` | string | No | free: only free items; discounted: only items with an active discount of at least min_discount_percent. |
| `language` | string | No | Steam language name for localized text, e.g. english, german, french. Default english. Pattern: ^[a-z]{2,20}$. |
| `min_discount_percent` | number | No | Only with filter discounted: minimum active discount percentage. Default 1. |
| `start` | number | No | Zero-based offset into the result list; use next_start from the previous page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "US",
  "filter": "free",
  "items": [
    {
      "appid": 730,
      "coming_soon": false,
      "developers": [
        "Valve"
      ],
      "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/162664aa5da85f418105350c5d67ca565f6c3713/header.jpg?t=1793054556",
      "is_free": true,
      "name": "Counter-Strike 2",
      "price": null,
      "publishers": [
        "Valve"
      ],
      "release_date": 1345568400,
      "short_description": "For over two decades, Counter-Strike has offered an elite competitive experience, one shaped by millions of players from across the globe. And now the next c...",
      "store_url": "https://store.steampowered.com/app/730/",
      "type": 0
    }
  ],
  "language": "english",
  "next_start": 10,
  "observed_at_ms": 1798333181439,
  "start": 0,
  "total": 79301
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of game items returned in the current response page. |
| `country` | The ISO 3166-1 alpha-2 country code determining the regional store catalog and pricing. |
| `filter` | The active catalog filter applied to the query, such as 'free' or 'discounted'. |
| `next_start` | The zero-based offset value to pass into 'start' to retrieve the subsequent page of results. |
| `total` | The total count of items matching the query criteria across all pages. |
| `items[].appid` | The unique numeric Steam application ID for the game. |
| `items[].name` | The display title of the game in the requested language. |
| `items[].is_free` | A boolean indicating whether the game is free to play. |
| `items[].release_date` | The official game release date represented as a Unix timestamp in seconds. |
| `items[].store_url` | The canonical URL linking to the game's page on the Steam store. |

### Notes

- Pagination uses 'start' for the zero-based offset and 'count' for the page size (up to 50 items per request), with 'next_start' indicating the next offset.
- The 'min_discount_percent' parameter only takes effect when 'filter' is set to 'discounted'.
- To look up detailed regional pricing for specific games discovered here, use [steam/game-prices](game-prices.md).
- Data comes from Steam and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steam/browse-games.json`](../../../catalog/models/steam/browse-games.json) · Store page: https://www.sandbase.ai/model/steam/browse-games
