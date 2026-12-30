# Cardmarket Trading Card Prices Search Products API: pricing, parameters and code examples

`cardmarket/search-products` · data API · Cardmarket Trading Card Prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cardmarket-trading-card-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cardmarket%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find the Cardmarket idProduct and EU market price of a card or sealed product (Magic, Pokémon, Yu-Gi-Oh!, One Piece, Lorcana and other games).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cardmarket%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cardmarket%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cardmarket/search-products", "game": "magic", "query": "Roronoa Zoro OP01-001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cardmarket/search-products', {'game': 'magic', 'query': 'Roronoa Zoro OP01-001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cardmarket/search-products", {
  "game": "magic",
  "query": "Roronoa Zoro OP01-001"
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
	result, err := c.Run(ctx, "cardmarket/search-products", sandbase.Params{
		"game": "magic",
		"query": "Roronoa Zoro OP01-001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cardmarket/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `game` | string | yes | Trading card game: magic, pokemon, yugioh, one-piece, lorcana, flesh-and-blood, digimon, dragon-ball-super, star-wars-unlimited, force-of-will, riftbound, weiss-schwarz, vanguard, final-fantasy, gundam.  |
| `limit` | number |  | Products per page.  |
| `query` | string | yes | Card or product name words; every word must start a word of the name, case and accents ignored. Card numbers work for games that put them in the name, e.g. 'Roronoa Zoro OP01-001'.  |
| `offset` | number |  | Matches to skip; pass the previous next_offset.  |
| `expansion_id` | number |  | Only products of this Cardmarket idExpansion.  |
| `product_type` | string |  | singles (cards), sealed (boosters, displays, decks, sets) or all.  |
| `include_prices` | boolean |  | Attach the price guide row to each returned product (default true).  |

## Details

This API searches Cardmarket's catalog across supported trading card games and returns matching printings alongside aggregated EUR price guide statistics. It accepts a required game identifier alongside optional filters such as name queries, expansion IDs, and product types. It returns overall market price benchmarks rather than individual seller listings, card conditions, or language availability.

### Use cases

- Look up Cardmarket product IDs and set details for specific trading card printings.
- Retrieve current market price trends and 1-day, 7-day, and 30-day sales averages in EUR.
- Search for sealed booster boxes, decks, or singles within a specific expansion ID.
- Identify foil and non-foil market pricing benchmarks across multiple card variants.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cardmarket/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"game": "magic", "query": "Roronoa Zoro OP01-001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `expansion_id` | number | No | Only products of this Cardmarket idExpansion. |
| `game` | string | Yes | Trading card game: magic, pokemon, yugioh, one-piece, lorcana, flesh-and-blood, digimon, dragon-ball-super, star-wars-unlimited, force-of-will, riftbound, weiss-schwarz, vanguard, final-fantasy, gundam. |
| `include_prices` | boolean | No | Attach the price guide row to each returned product (default true). |
| `limit` | number | No | Products per page. |
| `offset` | number | No | Matches to skip; pass the previous next_offset. |
| `product_type` | string | No | singles (cards), sealed (boosters, displays, decks, sets) or all. |
| `query` | string | Yes | Card or product name words; every word must start a word of the name, case and accents ignored. Card numbers work for games that put them in the name, e.g. 'Roronoa Zoro OP01-001'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_created_at": "2026-12-28T10:34:40+0100",
  "game": "magic",
  "next_offset": null,
  "offset": 0,
  "price_guide_created_at": null,
  "products": [],
  "query": "Roronoa Zoro OP01-001",
  "total_matches": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catalog_created_at` | The ISO 8601 timestamp indicating when the Cardmarket catalog export was generated. |
| `game` | The identifier of the trading card game searched. |
| `next_offset` | The integer offset to supply in the next request to fetch the next page of results, or null if there are no more results. |
| `offset` | The zero-based index of the first result returned in the current page. |
| `price_guide_created_at` | The ISO 8601 timestamp indicating when the price guide data was compiled, or null if pricing is omitted or unavailable. |
| `products` | An array containing the product objects and their associated price metrics that match the search criteria. |
| `query` | The text search string applied to the product name query. |
| `total_matches` | The total count of products matching the query and filter parameters across all pages. |

### Notes

- Text search in `query` matches word prefixes case-insensitively while ignoring accents, and can match card collector numbers if they appear in the catalog name.
- Pagination is handled via `limit` and `offset`; pass the returned `next_offset` value into subsequent requests to retrieve the next page.
- If you already have a specific product ID, retrieve its details directly using [cardmarket/get-product](get-product.md).
- Data comes from Cardmarket Trading Card Prices and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cardmarket/search-products.json`](../../../catalog/models/cardmarket/search-products.json) · Store page: https://www.sandbase.ai/model/cardmarket/search-products
