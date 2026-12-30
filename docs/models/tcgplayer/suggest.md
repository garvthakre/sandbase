# TCGplayer US Suggest API: pricing, parameters and code examples

`tcgplayer/suggest` · data API · TCGplayer US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tcgplayer-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tcgplayer%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Quick name-to-productId resolution or typeahead.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tcgplayer/suggest", "query": "charizard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tcgplayer/suggest', {'query': 'charizard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tcgplayer/suggest", {
  "query": "charizard"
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
	result, err := c.Run(ctx, "tcgplayer/suggest", sandbase.Params{
		"query": "charizard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tcgplayer/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Partial or full name, 1-120 characters.  |
| `product_line` | string |  | Product line url name to bias results toward (e.g. pokemon); default All. Pattern: ^[A-Za-z0-9-]+$.  |

## Details

This API returns search autocomplete suggestions for partial or full text queries, categorized into products, sets, and product lines. It requires a search string and accepts an optional product line name to filter the scope of suggestions.

### Use cases

- Populating live typeahead dropdowns in marketplace search bars.
- Resolving card or sealed product names to product IDs for downstream queries.
- Suggesting matching trading card sets as a user types.
- Directing users to relevant product line categories based on partial keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tcgplayer/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "charizard"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_line` | string | No | Product line url name to bias results toward (e.g. pokemon); default All. Pattern: ^[A-Za-z0-9-]+$. |
| `query` | string | Yes | Partial or full name, 1-120 characters. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798474043522,
  "product_line": "All",
  "product_lines": [
    {
      "count": 10,
      "name": "Pokemon Japan",
      "url_name": "Pokemon Japan"
    }
  ],
  "products": [
    {
      "duplicate": true,
      "highlight": "Mega <em>Charizard</em> X ex - 013/094",
      "name": "Mega Charizard X ex - 013/094",
      "product_id": null,
      "product_line_name": "Pokemon",
      "product_line_url_name": "Pokemon",
      "score": 5.0878525,
      "set_name": "",
      "set_url_name": "",
      "url": null
    }
  ],
  "query": "charizard",
  "sets": [
    {
      "highlight": "s0: <em>Charizard</em> VSTAR vs Rayquaza VMAX Special Deck Set",
      "name": "s0: Charizard VSTAR vs Rayquaza VMAX Special Deck Set",
      "product_line_name": "Pokemon Japan",
      "product_line_url_name": "Pokemon Japan",
      "score": 3.0863597,
      "url_name": "s0 Charizard VSTAR vs Rayquaza VMAX Special Deck Set"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds representing when the suggestion data was generated. |
| `product_lines[].count` | Total number of matching entries found within this specific product line. |
| `product_lines[].url_name` | Identifier slug for the product line, usable in query parameters. |
| `products[].name` | Full display name of the suggested product. |
| `products[].highlight` | Product title with matching query characters wrapped in HTML em tags. |
| `products[].product_id` | Internal numeric identifier for the product, or null if unresolved. |
| `products[].score` | Floating-point search relevance score for the product suggestion. |
| `sets[].name` | Display name of the matching card expansion or product set. |
| `sets[].url_name` | URL-friendly slug identifying the matching set. |

### Notes

- The query parameter accepts between 1 and 120 characters.
- The product_line parameter restricts results to specific franchises using alphanumeric and hyphen characters.
- This endpoint does not support pagination or return market pricing; use [tcgplayer/search-products](search-products.md) to browse paged listings with prices.
- Data comes from TCGplayer US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tcgplayer/suggest.json`](../../../catalog/models/tcgplayer/suggest.json) · Store page: https://www.sandbase.ai/model/tcgplayer/suggest
