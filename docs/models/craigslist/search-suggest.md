# Craigslist Autocomplete Suggestions API: pricing, parameters and code examples

`craigslist/search-suggest` · data API · Craigslist · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/craigslist.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=craigslist%2Fsearch-suggest#inspect)

**Price:** $0.001 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete query suggestions for partial terms entered into the Craigslist search box. Accepts a search prefix string and an optional result count limit.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=craigslist%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=craigslist%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "craigslist/search-suggest", "keyword": "bik"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('craigslist/search-suggest', {'keyword': 'bik'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("craigslist/search-suggest", {
  "keyword": "bik"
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
	result, err := c.Run(ctx, "craigslist/search-suggest", sandbase.Params{
		"keyword": "bik",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/craigslist/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `keyword` | string | yes | For search, the search term for Craigslist classifieds, such as bicycle; the resulting listings depend on the selected category, so the same term can query sales, housing, or jobs. For search_suggest, what someone has…  |

## Details

This endpoint returns autocomplete suggestions that Craigslist provides as a user types into the search box. It takes a partial query string of up to 200 characters and returns ranked keyword matches. Queries with no matching suggestions return an empty list.

### Use cases

- Power autocomplete drop-down menus in classifieds search interfaces.
- Discover popular search terms and common product variants searched on Craigslist.
- Expand keyword lists for classified ad market research.
- Identify related buyer queries based on partial brand or category names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/craigslist/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "bik"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | For search, the search term for Craigslist classifieds, such as bicycle; the resulting listings depend on the selected category, so the same term can query sales, housing, or jobs. For search_suggest, what someone has typed into the search box so far, such as bik, up to 200 characters. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 12,
  "platform": "craigslist",
  "results": [
    {
      "collected_at": "2026-12-27T08:38:16+00:00",
      "keyword": "bike",
      "platform": "craigslist",
      "rank": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The executed API action type. |
| `count` | Total number of suggestion records returned in this response. |
| `platform` | The platform name for the query response. |
| `results[]` | List of autocomplete search suggestions ordered by relevance rank. |
| `results[].collected_at` | Timestamp indicating when the suggestion data was captured. |
| `results[].keyword` | The suggested search term. |
| `results[].platform` | The platform identifier for the suggested item. |
| `results[].rank` | The position of the suggestion in the search dropdown list, starting from 1. |

### Notes

- The keyword parameter accepts up to 200 characters representing partial query text.
- Results contain up to 12 suggestions in Craigslist's default display order without pagination.
- Entering a term with no matches returns an empty results array.
- The limit parameter caps the maximum number of items returned without fetching additional records.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/craigslist/search-suggest.json`](../../../catalog/models/craigslist/search-suggest.json) · Store page: https://www.sandbase.ai/model/craigslist/search-suggest
