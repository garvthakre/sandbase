# Bilibili Autocomplete Search Suggestions API: pricing, parameters and code examples

`bilibili/search-suggest` · data API · Bilibili · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bilibili.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bilibili%2Fsearch-suggest#inspect)

**Price:** $0.001 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete search suggestions from Bilibili based on a partial or full search keyword.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bilibili%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bilibili%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bilibili/search-suggest", "keyword": "原神"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bilibili/search-suggest', {'keyword': '原神'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bilibili/search-suggest", {
  "keyword": "原神"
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
	result, err := c.Run(ctx, "bilibili/search-suggest", sandbase.Params{
		"keyword": "原神",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bilibili/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | The text typed into Bilibili's search box, usually in Chinese.  |

## Details

This endpoint returns real-time search query suggestions and related keywords directly from Bilibili. It requires a text query string as input. Each entry includes the suggested phrase, its ranking position, and the direct URL to the full search results page.

### Use cases

- Power search autocomplete dropdowns in custom interfaces exploring Bilibili content.
- Discover trending search phrases and query variations for specific topics or games.
- Analyze related search terms to support keyword discovery on Chinese video platforms.
- Generate direct links to Bilibili search result pages for suggested topics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bilibili/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "原神"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | The text typed into Bilibili's search box, usually in Chinese. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 10,
  "platform": "bilibili",
  "results": [
    {
      "keyword": "原神",
      "platform": "bilibili",
      "rank": 1,
      "url": "https://search.bilibili.com/all?keyword=%E5%8E%9F%E7%A5%9E"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The search action identifier returned by the service. |
| `count` | The total number of search suggestion items returned. |
| `platform` | The platform identifier for the response. |
| `results[]` | The list of suggested search terms and related metadata. |
| `results[].keyword` | The suggested search query text. |
| `results[].platform` | The platform name associated with the individual suggestion. |
| `results[].rank` | The display order or priority rank of the suggested term. |
| `results[].url` | The direct Bilibili search URL corresponding to the suggested query. |

### Notes

- Keywords are commonly entered in simplified Chinese.
- Results are ordered sequentially based on the rank value.
- The endpoint returns up to 10 suggestions per request.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bilibili/search-suggest.json`](../../../catalog/models/bilibili/search-suggest.json) · Store page: https://www.sandbase.ai/model/bilibili/search-suggest
