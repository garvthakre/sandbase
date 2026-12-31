# eBay France listings Keyword Search API: pricing, parameters and code examples

`ebay-fr/search` · data API · eBay France listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-france-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-fr%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You want listings on eBay.fr matching keywords, optionally new or used, Buy It Now or auction, sorted by price or recency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-fr%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-fr%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-fr/search", "query": "lego 75375"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-fr/search', {'query': 'lego 75375'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-fr/search", {
  "query": "lego 75375"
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
	result, err := c.Run(ctx, "ebay-fr/search", sandbase.Params{
		"query": "lego 75375",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay-fr/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Results page, 1-based  |
| `sort` | string |  | Sort order  |
| `query` | string | yes | Search keywords  |
| `condition` | string |  | Condition.  |
| `buying_format` | string |  | Buying format.  |

## Details

Keyword search on eBay.fr: one results page of listing cards with title, condition, private or business seller type, price, bids and time left for auctions, shipping text and badges, plus the result count and whether a next page exists. Search cards do not name the seller; call listing for that. Results are pinned to delivery in France, but when eBay blocks French exits a page can be answered from a non-French exit such as AU, JP or US, where prices of some cross-border listings can differ by about 1 percent.

### When to use

You want listings on eBay.fr matching keywords, optionally new or used, Buy It Now or auction, sorted by price or recency.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-fr/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "lego 75375"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buying_format` | string | No | Buying format. |
| `condition` | string | No | Condition. |
| `page` | number | No | Results page, 1-based |
| `query` | string | Yes | Search keywords |
| `sort` | string | No | Sort order |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "has_next_page": true,
  "observed_at_ms": 1795619959734,
  "page": 1,
  "query": "lego 75375",
  "results": [
    {
      "attributes": [
        "79,85 EUR avec bon de réduction"
      ],
      "bids": null,
      "condition": "Neuf",
      "image_url": "https://i.ebayimg.com/images/g/fSEAAOSwIStnmnTM/s-l300.webp",
      "item_id": "117501562735",
      "price": {
        "currency": "EUR",
        "text": "84,85 EUR",
        "value": 84.85
      },
      "seller_type": "Pro",
      "shipping": "Livraison gratuite",
      "time_left": null,
      "title": "LEGO 75375 Star Wars-Millennium Falcon™Scellé neuf",
      "top_rated_seller": false,
      "url": "https://www.ebay.fr/itm/117501562735"
    }
  ],
  "total": 95,
  "total_text": "95 résultats"
}
```

### Notes

- Data comes from eBay France listings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-fr/search.json`](../../../catalog/models/ebay-fr/search.json) · Store page: https://www.sandbase.ai/model/ebay-fr/search
