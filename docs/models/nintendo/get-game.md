# Nintendo Game Details API: pricing, parameters and code examples

`nintendo/get-game` · data API · Nintendo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nintendo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nintendo%2Fget-game#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Looking up a specific Nintendo Switch or Switch 2 title's release date, price, publisher, and store metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nintendo%2Fget-game#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nintendo%2Fget-game#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nintendo/get-game", "game": "the-legend-of-zelda-breath-of-the-wild-switch"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nintendo/get-game', {'game': 'the-legend-of-zelda-breath-of-the-wild-switch'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nintendo/get-game", {
  "game": "the-legend-of-zelda-breath-of-the-wild-switch"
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
	result, err := c.Run(ctx, "nintendo/get-game", sandbase.Params{
		"game": "the-legend-of-zelda-breath-of-the-wild-switch",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nintendo/get-game` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `game` | string | yes | Nintendo Store product URL (https://www.nintendo.com/us/store/products/<slug>/) or url_key slug (e.g. the-legend-of-zelda-breath-of-the-wild-switch).  |

## Details

This API returns detailed catalog metadata for a specific game on the Nintendo US eShop, including pricing, release dates, ESRB ratings, platforms, and availability. It requires a single parameter containing either a full Nintendo Store product URL or a store slug.

### Use cases

- Retrieving current standard and sale prices for specific Nintendo Switch games.
- Displaying ESRB ratings, content warnings, and genre tags on game detail pages.
- Checking whether a game supports Nintendo Switch Online features like cloud saves.
- Pulling official cover images and store links for game catalog databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nintendo/get-game" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"game": "the-legend-of-zelda-breath-of-the-wild-switch"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `game` | string | Yes | Nintendo Store product URL (https://www.nintendo.com/us/store/products/<slug>/) or url_key slug (e.g. the-legend-of-zelda-breath-of-the-wild-switch). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": [
    "Available now"
  ],
  "content_descriptors": [
    "Fantasy Violence"
  ],
  "developer": null,
  "discounted": false,
  "esrb_rating": "E10",
  "final_price": 59.99,
  "genres": [
    "Action"
  ],
  "has_dlc": false,
  "image_url": "https://assets.nintendo.com/image/upload/store/software/switch/70010000000025/7137262b5a64d921e193653f8aa0b722925abc5680380ca0e18a5cfd91697f58",
  "nso_features": [
    "Save Data Cloud"
  ],
  "nsuid": "70010000000025",
  "object_id": "7100000025",
  "percent_off": null,
  "platform": "Nintendo Switch",
  "platforms": [
    "Nintendo Switch"
  ],
  "player_count": "Single player",
  "publisher": "Nintendo",
  "regular_price": 59.99,
  "release_date": "2017-03-03T00:00:00.000Z",
  "release_date_display": null,
  "sale_price": null,
  "source_url": "https://u3b6gr4ua3-dsn.algolia.net/1/indexes/store_game_en_us/query",
  "title": "The Legend of Zelda™: Breath of the Wild",
  "url": "https://www.nintendo.com/us/store/products/the-legend-of-zelda-breath-of-the-wild-switch/",
  "url_key": "the-legend-of-zelda-breath-of-the-wild-switch"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official product name of the game. |
| `regular_price` | The standard retail price in USD. |
| `final_price` | The current purchasing price in USD after applying any active discounts. |
| `discounted` | Boolean indicating whether the game is currently offered at a discounted price. |
| `release_date` | The release date and time formatted as an ISO 8601 UTC string. |
| `esrb_rating` | The ESRB age rating code, such as 'E10' or 'M'. |
| `genres[]` | List of genre classifications assigned to the game. |
| `nsuid` | The unique numeric identifier string used for the title on the Nintendo eShop. |
| `nso_features[]` | List of supported Nintendo Switch Online features, such as 'Save Data Cloud'. |

### Notes

- The `game` input accepts either a full URL (e.g., `https://www.nintendo.com/us/store/products/<slug>/`) or just the `url_key` slug.
- Discount fields like `sale_price` and `percent_off` return `null` when `discounted` is false.
- To find game slugs by title or keyword, query [nintendo/search-games](search-games.md) or browse new titles with [nintendo/list-releases](list-releases.md).
- Data comes from Nintendo and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nintendo/get-game.json`](../../../catalog/models/nintendo/get-game.json) · Store page: https://www.sandbase.ai/model/nintendo/get-game
