# TCGplayer US Sets API: pricing, parameters and code examples

`tcgplayer/sets` · data API · TCGplayer US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tcgplayer-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tcgplayer%2Fsets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a set_id for set_price_guide or a set url name for search_products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fsets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fsets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tcgplayer/sets", "product_line_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tcgplayer/sets', {'product_line_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tcgplayer/sets", {
  "product_line_id": 10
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
	result, err := c.Run(ctx, "tcgplayer/sets", sandbase.Params{
		"product_line_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tcgplayer/sets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring applied to set name, clean name, url name and abbreviation after the fetch.  |
| `active_only` | boolean |  | Keep only sets the source marks active; default false.  |
| `product_line_id` | number | yes | productLineId / categoryId from product_lines.  |

## Details

This API returns the list of expansions and card sets associated with a specific TCGplayer product line. It requires a numeric product_line_id and accepts optional filters for active status and name search. Each record includes unique set IDs, URL slugs, abbreviations, and release dates.

### Use cases

- Retrieve a set_id to fetch expansion market data via tcgplayer/set-price-guide.
- Find a set's url_name to filter card inventory queries in tcgplayer/search-products.
- Filter an entire product line to list only currently active card sets.
- Locate specific expansions within a trading card game using a case-insensitive name query.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tcgplayer/sets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_line_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_only` | boolean | No | Keep only sets the source marks active; default false. |
| `product_line_id` | number | Yes | productLineId / categoryId from product_lines. |
| `query` | string | No | Case-insensitive substring applied to set name, clean name, url name and abbreviation after the fetch. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_only": false,
  "count": 7,
  "observed_at_ms": 1798474042439,
  "product_line_id": 10,
  "query": null,
  "sets": [
    {
      "abbreviation": null,
      "active": true,
      "clean_name": "Redakai Base Set",
      "is_supplemental": false,
      "name": "Redakai Base Set",
      "product_line_id": 10,
      "release_date": null,
      "set_id": 1031,
      "url_name": "redakai-base-set"
    }
  ],
  "total": 7
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sets[].set_id` | Unique numeric identifier for the expansion set. |
| `sets[].name` | Full display name of the set. |
| `sets[].clean_name` | Standardized set name stripped of special formatting or characters. |
| `sets[].url_name` | URL-friendly slug representing the set in product and search queries. |
| `sets[].abbreviation` | Short code or set abbreviation, or null if none is assigned. |
| `sets[].release_date` | Set release date in ISO-8601 format (YYYY-MM-DDTHH:MM:SS), or null if not available. |
| `sets[].active` | Boolean flag indicating whether the set is currently active. |
| `sets[].is_supplemental` | Boolean flag showing whether the release is classified as a supplemental set. |
| `total` | Total count of sets returned matching the filter criteria. |

### Notes

- The required product_line_id corresponds to the category ID retrieved from [tcgplayer/product-lines](product-lines.md) (e.g., 1 for Magic, 2 for YuGiOh, 3 for Pokemon).
- The query parameter evaluates a case-insensitive substring against name, clean_name, url_name, and abbreviation fields.
- Set active_only to true to filter out inactive and legacy sets.
- The returned set_id can be directly passed into [tcgplayer/set-price-guide](set-price-guide.md) to look up category pricing.
- Data comes from TCGplayer US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tcgplayer/sets.json`](../../../catalog/models/tcgplayer/sets.json) · Store page: https://www.sandbase.ai/model/tcgplayer/sets
