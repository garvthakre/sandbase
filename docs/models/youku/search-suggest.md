# Youku Autocomplete Suggestions API: pricing, parameters and code examples

`youku/search-suggest` · data API · Youku · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/youku.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=youku%2Fsearch-suggest#inspect)

**Price:** $0.0045 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete search queries suggested by Youku for a specific keyword.

## Pricing

- Depends on parameters (`params.limit`).

| parameters | USD |
|---|---|
| limit=1 | 0.0045 |
| limit=20 | 0.0045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0045 * Math.ceil(Math.min(20.0, Math.max(1.0, (params.limit ?? 20) * 1.0)) / 20.0))`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=youku%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=youku%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "youku/search-suggest", "keyword": "甄嬛传"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('youku/search-suggest', {'keyword': '甄嬛传'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("youku/search-suggest", {
  "keyword": "甄嬛传"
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
	result, err := c.Run(ctx, "youku/search-suggest", sandbase.Params{
		"keyword": "甄嬛传",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/youku/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Rows to return, 1 to 20 (default 20). Billed per block of 20 rows. default `20`; range 1–20 |
| `keyword` | string | yes | What you would type in Youku's search box, up to 100 characters.  |

## Details

This API returns the search box suggestions that Youku displays as a user types. It accepts a search keyword and an optional limit on the number of returned suggestions.

### Use cases

- Power autocomplete dropdowns in third-party video search applications.
- Discover popular search terms and phrases related to Chinese television shows.
- Track query recommendations associated with specific actor or drama names.
- Analyze related search queries to understand viewer interest patterns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/youku/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "甄嬛传"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | What you would type in Youku's search box, up to 100 characters. |
| `limit` | integer | No | Rows to return, 1 to 20 (default 20). Billed per block of 20 rows. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 6,
  "platform": "youku",
  "results": [
    {
      "platform": "youku",
      "query": "甄嬛传",
      "rank": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | Identifier of the API action performed. |
| `count` | Total number of suggestion items returned in the response. |
| `platform` | Name of the source video platform. |
| `results[]` | List of search suggestion records. |
| `results[].platform` | Platform identifier for the specific suggestion. |
| `results[].query` | Suggested search query string. |
| `results[].rank` | Display order rank of the suggestion in the search interface. |

### Notes

- The keyword parameter accepts query strings up to 100 characters in length.
- The limit parameter controls the number of results, accepting values from 1 to 20 with a default of 20.
- Suggestions are returned in descending order of relevance according to the rank field.

### Pricing

$0.0045 per block of 20 rows: the default 20 rows cost $0.0045, up to 20 rows per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/youku/search-suggest.json`](../../../catalog/models/youku/search-suggest.json) · Store page: https://www.sandbase.ai/model/youku/search-suggest
