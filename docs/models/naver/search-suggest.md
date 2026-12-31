# Naver Autocomplete Suggestions API: pricing, parameters and code examples

`naver/search-suggest` · data API · Naver · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/naver.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=naver%2Fsearch-suggest#inspect)

**Price:** $0.002396 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete query suggestions from Naver's search box for a specified keyword.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.002396 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.002396)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=naver%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=naver%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "naver/search-suggest", "keyword": "캠핑"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('naver/search-suggest', {'keyword': '캠핑'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("naver/search-suggest", {
  "keyword": "캠핑"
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
	result, err := c.Run(ctx, "naver/search-suggest", sandbase.Params{
		"keyword": "캠핑",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/naver/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `keyword` | string | yes | Text typed into Naver's search box, up to 100 characters.  |

## Details

This endpoint retrieves query autocompletions from Naver based on text entered into the search bar. It requires a keyword string and accepts an optional limit to cap the number of returned items. Each result contains the suggested query text along with its dropdown rank.

### Use cases

- Power autocomplete search dropdowns in applications targeting Korean users.
- Discover related search queries for keyword research and content planning.
- Track query variations and search phrasing trends on Naver.
- Expand seed keywords for search engine optimization analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/naver/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "캠핑"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Text typed into Naver's search box, up to 100 characters. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 10,
  "platform": "naver",
  "results": [
    {
      "keyword": "캠핑장",
      "platform": "naver",
      "rank": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The executed search suggestion operation. |
| `count` | The number of suggestion items returned in the response. |
| `platform` | The target platform name. |
| `results[]` | The list of query suggestions. |
| `results[].keyword` | The suggested search query text. |
| `results[].platform` | The platform source for the individual suggestion. |
| `results[].rank` | The position of the suggestion in the autocomplete list. |

### Notes

- The keyword parameter accepts text strings up to 100 characters.
- The limit parameter must be an integer of 1 or greater and only caps the maximum number of returned items.
- The endpoint returns up to approximately 10 suggestions per call.

### Pricing

$0.002396 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/naver/search-suggest.json`](../../../catalog/models/naver/search-suggest.json) · Store page: https://www.sandbase.ai/model/naver/search-suggest
