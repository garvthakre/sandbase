# eBay Germany listings Item Search API: pricing, parameters and code examples

`ebay-de/search` · data API · eBay Germany listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-germany-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-de%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You want listings on eBay.de matching keywords, optionally new or used, Buy It Now or auction, sorted by price or recency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-de%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-de%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-de/search", "query": "lego 75375"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-de/search', {'query': 'lego 75375'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-de/search", {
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
	result, err := c.Run(ctx, "ebay-de/search", sandbase.Params{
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

Same call via the path form: `POST /v1/api/ebay-de/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Results page, 1-based  |
| `sort` | string |  | Sort order  |
| `query` | string | yes | Search keywords  |
| `condition` | string |  | Condition.  |
| `buying_format` | string |  | Buying format.  |

## Details

Keyword search on eBay.de: one results page of listing cards with title, condition, private or business seller type, price, bids and time left for auctions, shipping text and badges, plus the result count and whether a next page exists. Search cards do not name the seller; call listing for that.

### When to use

You want listings on eBay.de matching keywords, optionally new or used, Buy It Now or auction, sorted by price or recency.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-de/search" \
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
  "count": 5,
  "has_next_page": true,
  "observed_at_ms": 1795618566652,
  "page": 1,
  "query": "lego 75375",
  "results": [
    {
      "attributes": [
        "Sofort-Kaufen"
      ],
      "bids": null,
      "condition": "Neu",
      "image_url": "https://i.ebayimg.com/images/g/kRcAAeSwGExq~bQw/s-l50.webp",
      "item_id": "298387314591",
      "price": {
        "currency": "EUR",
        "text": "EUR 70,94",
        "value": 70.94
      },
      "seller_type": "Gewerblich",
      "shipping": "Gratis 1-2 Tage Lieferung",
      "time_left": null,
      "title": "75375 LEGO® STAR WARS™ Millennium Falcon™",
      "top_rated_seller": true,
      "url": "https://www.ebay.de/itm/298387314591"
    }
  ],
  "total": 236,
  "total_text": "236 Ergebnisse"
}
```

### Notes

- Data comes from eBay Germany listings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-de/search.json`](../../../catalog/models/ebay-de/search.json) · Store page: https://www.sandbase.ai/model/ebay-de/search
