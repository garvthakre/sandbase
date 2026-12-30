# PS Auction Suggest API: pricing, parameters and code examples

`psauction-se/suggest` · data API · PS Auction · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ps-auction.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=psauction-se%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turning a vague or misspelled product word into better search_items queries and categories, or a quick 'what is on offer for X' glance.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "psauction-se/suggest", "query": "svetsmaskin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('psauction-se/suggest', {'query': 'svetsmaskin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("psauction-se/suggest", {
  "query": "svetsmaskin"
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
	result, err := c.Run(ctx, "psauction-se/suggest", sandbase.Params{
		"query": "svetsmaskin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/psauction-se/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Query.  |
| `language` | string |  | Language.  |

## Details

The PS Auction Suggest API returns search suggestions, category recommendations, query corrections, and top matches for auction listings. It accepts a search query string and an optional language parameter. Results are returned in a single response without pagination.

### Use cases

- Mapping raw user search terms to valid auction categories before querying items.
- Powering search autocomplete dropdowns with suggested categories and corrected keywords.
- Resolving misspelled search words into standardized terms for product lookups.
- Discovering related auction categories for niche or technical search terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/psauction-se/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "svetsmaskin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "corrected_query": null,
  "count": 0,
  "expanded_terms": [],
  "intent": null,
  "items": [],
  "language": "sv",
  "observed_at_ms": 1798474312492,
  "popular_searches": [],
  "query": "svetsmaskin",
  "related_searches": [],
  "search_type": null,
  "suggested_categories": [
    "Verkstad & Industri"
  ],
  "total": null,
  "trending_searches": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search term string submitted in the request. |
| `language` | The language code used for evaluating the search query. |
| `suggested_categories[]` | Names of auction categories identified as relevant to the input query. |
| `corrected_query` | Spell-corrected version of the input search query, or null if no correction is suggested. |
| `observed_at_ms` | Timestamp of the query lookup measured in Unix milliseconds. |
| `count` | The number of item objects included in the items array. |
| `total` | Total number of estimated matches, or null if item count estimation is omitted. |

### Notes

- This endpoint does not support pagination and returns all suggestion components in a single payload.
- Many queries only return entries in suggested_categories, while items, expanded_terms, and trend arrays remain empty with total set to null.
- Category suggestions and corrected terms can be passed as filters to [psauction-se/search-items](search-items.md).
- Data comes from PS Auction and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/psauction-se/suggest.json`](../../../catalog/models/psauction-se/suggest.json) · Store page: https://www.sandbase.ai/model/psauction-se/suggest
