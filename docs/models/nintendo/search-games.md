# Nintendo eShop Catalog API: pricing, parameters and code examples

`nintendo/search-games` · data API · Nintendo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nintendo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nintendo%2Fsearch-games#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Nintendo console games, checking sale prices, or filtering the eShop catalog by platform or genre.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nintendo%2Fsearch-games#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nintendo%2Fsearch-games#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nintendo/search-games"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nintendo/search-games', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nintendo/search-games", {});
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
	result, err := c.Run(ctx, "nintendo/search-games", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nintendo/search-games` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page index (default 0).  |
| `sort` | string |  | Sort order (default relevance).  |
| `genre` | string |  | Optional genre label filter (e.g. Action, Adventure, Puzzle, Simulation, Shooting).  |
| `limit` | number |  | Number of games per page (default 20, max 50).  |
| `query` | string |  | Optional search keywords (e.g. zelda, mario kart, metroid). Leave omitted or empty to browse with filters.  |
| `on_sale` | boolean |  | When true, restrict results to currently discounted eShop deals.  |
| `platform` | string |  | Optional platform filter (e.g. Nintendo Switch, Nintendo Switch 2).  |
| `availability` | string |  | Optional availability filter (e.g. Available now, New releases, Coming soon, Pre-order).  |

## Details

This API searches the Nintendo US eShop catalog and returns matching games with their pricing, platforms, release dates, and availability statuses. It accepts an optional text search query alongside filters for platform, genre, availability status, discount state, and sorting order.

### Use cases

- Locating games currently discounted on the Nintendo eShop.
- Filtering the catalog for games released or scheduled for Nintendo Switch 2.
- Searching for titles by keyword to retrieve identifiers, cover images, and store URLs.
- Browsing upcoming releases and pre-orders within specific genres.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nintendo/search-games" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `availability` | string | No | Optional availability filter (e.g. Available now, New releases, Coming soon, Pre-order). |
| `genre` | string | No | Optional genre label filter (e.g. Action, Adventure, Puzzle, Simulation, Shooting). |
| `limit` | number | No | Number of games per page (default 20, max 50). |
| `on_sale` | boolean | No | When true, restrict results to currently discounted eShop deals. |
| `page` | number | No | 0-based page index (default 0). |
| `platform` | string | No | Optional platform filter (e.g. Nintendo Switch, Nintendo Switch 2). |
| `query` | string | No | Optional search keywords (e.g. zelda, mario kart, metroid). Leave omitted or empty to browse with filters. |
| `sort` | string | No | Sort order (default relevance). |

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
  "query": "",
  "source_url": "https://u3b6gr4ua3-dsn.algolia.net/1/indexes/store_game_en_us/query",
  "total": 37750,
  "total_pages": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `games[].title` | Full title of the game. |
| `games[].nsuid` | Unique numeric string identifier for the game on the Nintendo eShop. |
| `games[].final_price` | Current purchase price in USD, reflecting discounts if active. |
| `games[].regular_price` | Standard retail price in USD before discounts. |
| `games[].discounted` | Boolean indicating whether the game is currently on sale below its regular price. |
| `games[].platform` | Primary platform designation, such as Nintendo Switch or Nintendo Switch 2. |
| `games[].release_date` | Release date formatted as an ISO 8601 UTC timestamp. |
| `games[].availability` | List of current availability flags, such as Pre-order, Coming soon, or Available now. |
| `total` | Total number of games matching the query and filter parameters. |
| `page` | Current zero-based page number of the results. |

### Notes

- Pagination uses a 0-based index via the `page` parameter, and the maximum allowed `limit` per page is 50.
- The `query` parameter can be omitted or left blank to browse titles using category, availability, or platform filters.
- To view full product details for an individual title, use [nintendo/get-game](get-game.md) with the game's slug or identifier.
- Data comes from Nintendo and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nintendo/search-games.json`](../../../catalog/models/nintendo/search-games.json) · Store page: https://www.sandbase.ai/model/nintendo/search-games
