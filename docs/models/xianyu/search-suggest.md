# Xianyu Autocomplete Suggestions API: pricing, parameters and code examples

`xianyu/search-suggest` · data API · Xianyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xianyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=xianyu%2Fsearch-suggest#inspect)

**Price:** $0.0045 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete suggestions displayed in the Xianyu search box for a specified keyword.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.0045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=xianyu%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=xianyu%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "xianyu/search-suggest", "keyword": "iphone"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('xianyu/search-suggest', {'keyword': 'iphone'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("xianyu/search-suggest", {
  "keyword": "iphone"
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
	result, err := c.Run(ctx, "xianyu/search-suggest", sandbase.Params{
		"keyword": "iphone",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/xianyu/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `keyword` | string | yes | What has been typed into the search box, up to 50 characters; the response is the set of suggestions the Xianyu search box shows for it.  |

## Details

This endpoint returns query suggestions displayed by the Xianyu search interface as a user types. It accepts a keyword string up to 50 characters and an optional limit parameter to cap the number of returned items. Each record contains the suggested search phrase along with its platform display rank.

### Use cases

- Powering autocomplete menus in e-commerce search tools.
- Discovering common search phrases and product variations on Xianyu.
- Finding frequent model suffixes and misspellings entered by buyers.
- Tracking changes in suggestion order for competitive keyword research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/xianyu/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "iphone"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | What has been typed into the search box, up to 50 characters; the response is the set of suggestions the Xianyu search box shows for it. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 10,
  "platform": "xianyu",
  "results": [
    {
      "collected_at": "2026-12-27T15:00:37+00:00",
      "keyword": "iphone7puls",
      "platform": "xianyu",
      "rank": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | Identifier for the search suggestion query operation. |
| `count` | Total count of suggestion items returned in the response. |
| `platform` | Target platform identifier for the request. |
| `results[]` | List of search suggestion records returned in rank order. |
| `results[].collected_at` | Timestamp showing when the suggestion was retrieved, in ISO 8601 format. |
| `results[].keyword` | Suggested search term displayed in the search interface. |
| `results[].platform` | Platform code associated with the individual suggestion record. |
| `results[].rank` | Display order position of the suggestion, beginning at 1. |

### Notes

- The keyword parameter accepts up to 50 characters.
- Results do not include search volume metrics, and pagination is not supported.
- The limit parameter trims the output array but does not fetch additional suggestions.
- Returns an empty results array when no matching suggestions exist.

### Pricing

$0.0045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/xianyu/search-suggest.json`](../../../catalog/models/xianyu/search-suggest.json) · Store page: https://www.sandbase.ai/model/xianyu/search-suggest
