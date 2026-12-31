# JD.com Autocomplete Suggestions API: pricing, parameters and code examples

`jd/search-suggest` · data API · JD.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jd-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jd%2Fsearch-suggest#inspect)

**Price:** $0.0045 per run in this example (actual price may vary) · **Modes:** sync

Get keyword autocomplete suggestions from the JD.com search box based on a text prompt. Returns recommended search phrases ordered by platform rank.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.0045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jd%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jd%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jd/search-suggest", "keyword": "牙膏"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jd/search-suggest', {'keyword': '牙膏'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jd/search-suggest", {
  "keyword": "牙膏"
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
	result, err := c.Run(ctx, "jd/search-suggest", sandbase.Params{
		"keyword": "牙膏",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jd/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `keyword` | string | yes | What has been typed into the search box, 1 to 80 characters; the response is the set of suggestions the JD.com search box shows for it.  |

## Details

This API retrieves search dropdown suggestions from JD.com for an input query. It requires a keyword string between 1 and 80 characters and outputs recommended phrases with their relative positions. An optional limit parameter allows restricting the number of returned entries.

### Use cases

- Discover related query phrases for e-commerce keyword research.
- Power autocomplete inputs in consumer shopping applications.
- Monitor top query recommendations associated with specific product brands.
- Track changes in search prompt rankings on the platform.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jd/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "牙膏"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | What has been typed into the search box, 1 to 80 characters; the response is the set of suggestions the JD.com search box shows for it. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 13,
  "platform": "jd",
  "results": [
    {
      "collected_at": "2026-12-27T14:53:21+00:00",
      "keyword": "牙膏京东自营正品",
      "platform": "jd",
      "rank": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | Identifier for the executed API action. |
| `count` | Total number of search suggestions returned in the response. |
| `platform` | Platform identifier for the query. |
| `results[]` | Array of search suggestion items. |
| `results[].collected_at` | ISO timestamp indicating when the suggestion was retrieved. |
| `results[].keyword` | Suggested search query text. |
| `results[].platform` | Platform identifier for the specific suggestion item. |
| `results[].rank` | Position of the suggestion in the dropdown list, starting from 1. |

### Notes

- The keyword parameter accepts between 1 and 80 characters.
- This endpoint does not support pagination and generally returns around 13 suggestions.
- The optional limit parameter restricts the total count of returned items but cannot increase it beyond what the platform provides.

### Pricing

$0.0045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jd/search-suggest.json`](../../../catalog/models/jd/search-suggest.json) · Store page: https://www.sandbase.ai/model/jd/search-suggest
