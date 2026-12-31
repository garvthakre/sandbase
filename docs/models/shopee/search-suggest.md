# Shopee Autocomplete Suggestions API: pricing, parameters and code examples

`shopee/search-suggest` · data API · Shopee · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shopee.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=shopee%2Fsearch-suggest#inspect)

**Price:** $0.001 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete search query recommendations and their platform rankings for a keyword on Shopee regional marketplaces.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=shopee%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=shopee%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "shopee/search-suggest", "keyword": "phone case"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('shopee/search-suggest', {'keyword': 'phone case'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("shopee/search-suggest", {
  "keyword": "phone case"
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
	result, err := c.Run(ctx, "shopee/search-suggest", sandbase.Params{
		"keyword": "phone case",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/shopee/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `country` | string |  | Sets the region code and takes precedence over region and URL inference. For search, profile, shop and shop_info, defaults to id (Indonesia) when unspecified; shop_info reads it from the domain when you pass a shop…  |
| `keyword` | string | yes | The search term. For search, it is the product keyword, and country selects the marketplace. For search_suggest, it is the term to get suggestions for, up to 120 characters, written in the language of the store set by…  |

## Details

This endpoint returns ranked search query suggestions based on a seed keyword across nine regional Shopee storefronts. It requires a search phrase up to 120 characters and accepts an optional country code. Results reflect current platform search recommendations ordered by rank without search volumes.

### Use cases

- Identify high-ranking autocomplete phrases to optimize product title keywords for local storefronts.
- Power autocomplete input dropdowns within external e-commerce research tools.
- Track variations in recommended queries across distinct regional Shopee markets.
- Discover related buyer search terms to expand product catalog coverage.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/shopee/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "phone case"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | The search term. For search, it is the product keyword, and country selects the marketplace. For search_suggest, it is the term to get suggestions for, up to 120 characters, written in the language of the store set by country. |
| `country` | string | No | Sets the region code and takes precedence over region and URL inference. For search, profile, shop and shop_info, defaults to id (Indonesia) when unspecified; shop_info reads it from the domain when you pass a shop link. Configured domain detection includes sg, my, th, ph, vn, br, tw, mx, co, and cl, though a recognized domain does not guarantee data for every region. shop_info, product_specs and reviews accept only tw, vn, sg, my, ph, th, id, br and mx, and shop_info and reviews reject any other value. product_detail, product_specs and reviews usually read the region from the product URL, and a product is only found in its own market. categories, search_suggest and home_feed accept tw, vn, sg, my, ph, th, id, br and mx and default to sg; trending_searches accepts the same except br, where Shopee shows no trending searches. For these four, uppercase codes are accepted and other values are rejected. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 12,
  "platform": "shopee",
  "results": [
    {
      "collected_at": "2026-12-27T14:55:04+00:00",
      "keyword": "phone case",
      "platform": "shopee",
      "rank": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The operation type executed by the endpoint. |
| `count` | The total number of suggestions returned in the response. |
| `platform` | The marketplace platform identifier. |
| `results[]` | List of recommended search terms and their rank details. |
| `results[].collected_at` | The timestamp in ISO 8601 format recording when the data was retrieved. |
| `results[].keyword` | The suggested search phrase. |
| `results[].platform` | The marketplace platform associated with the individual suggestion record. |
| `results[].rank` | The display priority order of the suggestion starting from 1. |

### Notes

- Accepted country codes are tw, vn, sg, my, ph, th, id, br, and mx, defaulting to sg when omitted.
- Keywords support up to 120 characters and must match the primary language of the chosen country storefront.
- Pagination is not supported; responses typically contain about 10 suggestions.
- Setting limit truncates the number of returned results and does not fetch more data.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/shopee/search-suggest.json`](../../../catalog/models/shopee/search-suggest.json) · Store page: https://www.sandbase.ai/model/shopee/search-suggest
