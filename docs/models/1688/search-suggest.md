# 1688 Autocomplete Suggestions API: pricing, parameters and code examples

`1688/search-suggest` · data API · 1688 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/1688.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=1688%2Fsearch-suggest#inspect)

**Price:** $0.007603 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete suggestions and rankings from the 1688 search bar for a given Chinese search term.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.007603 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.007603)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=1688%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=1688%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "1688/search-suggest", "keyword": "手机壳"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('1688/search-suggest', {'keyword': '手机壳'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("1688/search-suggest", {
  "keyword": "手机壳"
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
	result, err := c.Run(ctx, "1688/search-suggest", sandbase.Params{
		"keyword": "手机壳",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/1688/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (1 or more): the most rows to return. Leave it out to get every row of the list; it only shortens the result and does not change the charge. Used on the category, word and filter lists that come in one…  |
| `keyword` | string | yes | What has been typed so far, in Chinese. Up to 60 characters, without & = < > " or \.  |

## Details

This endpoint returns query recommendations suggested by the 1688 search bar along with their display rankings. It accepts a search term in Chinese and an optional limit to restrict the number of returned suggestions.

### Use cases

- Power autocomplete drop-down menus in e-commerce buyer tools.
- Identify popular Chinese search queries related to specific product categories.
- Discover related keywords and long-tail query variations for catalog tagging.
- Track changes in search term rankings suggested to buyers over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/1688/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "手机壳"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | What has been typed so far, in Chinese. Up to 60 characters, without & = < > " or \. |
| `limit` | integer | No | Positive integer (1 or more): the most rows to return. Leave it out to get every row of the list; it only shortens the result and does not change the charge. Used on the category, word and filter lists that come in one call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 14,
  "platform": "alibaba1688",
  "results": [
    {
      "collected_at": "2026-12-27T14:45:17+00:00",
      "keyword": "手机壳女生高颜值",
      "platform": "1688",
      "rank": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The type of operation performed. |
| `count` | The total number of search suggestions returned in the response. |
| `platform` | The name of the source marketplace platform. |
| `results[]` | The list of suggested search terms and their details. |
| `results[].collected_at` | The ISO 8601 timestamp indicating when the suggestion data was captured. |
| `results[].keyword` | The suggested search query string. |
| `results[].platform` | The platform identifier for the individual suggestion result. |
| `results[].rank` | The position of the suggestion in the search bar drop-down list. |

### Notes

- The keyword parameter accepts up to 60 characters in Chinese and must not contain the characters &, =, <, >, ", or \.
- The limit parameter must be a positive integer and only shortens the returned list.
- An empty results array indicates that no search suggestions matched the provided input term.

### Pricing

$0.007603 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/1688/search-suggest.json`](../../../catalog/models/1688/search-suggest.json) · Store page: https://www.sandbase.ai/model/1688/search-suggest
