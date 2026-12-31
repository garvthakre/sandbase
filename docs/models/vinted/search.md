# Vinted listings Marketplace Search API: pricing, parameters and code examples

`vinted/search` · data API · Vinted listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vinted-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vinted%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find Vinted listings or compare asking prices on one country site.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vinted%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vinted%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vinted/search", "domain": "vinted.at", "query": "nintendo switch"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vinted/search', {'domain': 'vinted.at', 'query': 'nintendo switch'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vinted/search", {
  "domain": "vinted.at",
  "query": "nintendo switch"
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
	result, err := c.Run(ctx, "vinted/search", sandbase.Params{
		"domain": "vinted.at",
		"query": "nintendo switch",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vinted/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page; pass next_page from the previous call.  |
| `order` | string |  | Result order. Default relevance.  |
| `query` | string | yes | Search words, e.g. "nintendo switch".  |
| `domain` | string | yes | The Vinted country site, without www, e.g. "vinted.fr" or "vinted.co.uk". Results, prices and currency are that site's.  |
| `price_to` | number |  | Maximum asking price in the site's currency.  |
| `price_from` | number |  | Minimum asking price in the site's currency.  |

## Details

This API searches a specific Vinted country site's public catalog using keywords and optional price constraints. It returns matching listings with asking prices, buyer protection fee totals, favorite counts, thumbnail images, and item IDs. Calls require a target Vinted domain and a search query.

### Use cases

- Monitoring asking prices for specific consumer items across regional Vinted sites.
- Finding new listings for specific brands, models, or keywords.
- Measuring item popularity by tracking visible favorite counts.
- Gathering item IDs to fetch detailed attributes and photo galleries from the item endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vinted/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain": "vinted.at", "query": "nintendo switch"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `domain` | string | Yes | The Vinted country site, without www, e.g. "vinted.fr" or "vinted.co.uk". Results, prices and currency are that site's. |
| `order` | string | No | Result order. Default relevance. |
| `page` | number | No | 1-based results page; pass next_page from the previous call. |
| `price_from` | number | No | Minimum asking price in the site's currency. |
| `price_to` | number | No | Maximum asking price in the site's currency. |
| `query` | string | Yes | Search words, e.g. "nintendo switch". |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 96,
  "domain": "vinted.at",
  "items": [
    {
      "brand": null,
      "condition": null,
      "favourite_count": 7,
      "id": "11340260091",
      "image_url": "https://images1.vinted.net/t/05_00d6d_9i6oEzanT6VxVnvvqcB5QTt3/310x430/bc5b2f1d.webp?s=2ff56fa843dbfd34aa2b8a0fe6988d9308930da0",
      "is_promoted": false,
      "price": {
        "amount": 75.88,
        "currency": "EUR"
      },
      "price_with_fees": {
        "amount": 80.37,
        "currency": "EUR"
      },
      "size": null,
      "title": "Nintendo switch",
      "url": "https://www.vinted.at/items/11340260091-nintendo-switch"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798436643474,
  "order": "relevance",
  "page": 1,
  "per_page": 96,
  "price_from": null,
  "price_to": null,
  "query": "nintendo switch",
  "total_entries": 960,
  "total_pages": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique string identifier for the listing. |
| `items[].title` | Title of the listing provided by the seller. |
| `items[].price.amount` | Seller's asking price as a float, excluding buyer protection fees. |
| `items[].price.currency` | ISO currency code for the listing's asking price. |
| `items[].price_with_fees.amount` | Total price including Vinted's buyer protection service fee. |
| `items[].favourite_count` | Total number of users who have favorited the listing. |
| `items[].is_promoted` | Boolean indicating whether the listing is paid advertising or featured placement. |
| `items[].url` | Direct URL to the listing page on the specified country domain. |
| `next_page` | Integer page number to pass in the next request, or null if on the final page. |
| `total_entries` | Total number of listings matching the search criteria. |

### Notes

- The domain parameter must be specified without a www prefix (e.g., vinted.at or vinted.co.uk); currencies and result sets reflect the selected localized domain.
- Results paginate at up to 96 items per request; supply the returned next_page value to the page parameter to fetch subsequent results.
- Search results display listing asking prices only; pass items[].id to [vinted/item](item.md) using the same domain to retrieve full descriptions, dimensions, and image galleries.
- Data comes from Vinted listings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vinted/search.json`](../../../catalog/models/vinted/search.json) · Store page: https://www.sandbase.ai/model/vinted/search
