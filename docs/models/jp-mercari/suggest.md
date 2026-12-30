# Mercari Japan Suggest API: pricing, parameters and code examples

`jp-mercari/suggest` · data API · Mercari Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercari-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jp-mercari%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a partial or vague product name into the keywords and category ids the site itself proposes, before `search`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jp-mercari/suggest", "prefix": "ロード"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jp-mercari/suggest', {'prefix': 'ロード'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jp-mercari/suggest", {
  "prefix": "ロード"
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
	result, err := c.Run(ctx, "jp-mercari/suggest", sandbase.Params{
		"prefix": "ロード",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jp-mercari/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prefix` | string | yes | Partial keyword as typed into the search box.  |

## Details

This API returns search autocomplete suggestions from Mercari Japan for a given query prefix. It requires a partial keyword string and returns suggested search terms along with associated category IDs and names.

### Use cases

- Build live search-as-you-type autocomplete dropdowns for shopping interfaces.
- Discover popular or standard Mercari product phrasing from an incomplete user query.
- Extract category IDs associated with a keyword to apply pre-filtered search constraints.
- Normalize messy user inputs into official search terms before querying [jp-mercari/search](search.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jp-mercari/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "ロード"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | Yes | Partial keyword as typed into the search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "JP",
  "observed_at_ms": 1798473013164,
  "prefix": "ロード",
  "suggestions": [
    {
      "categories": [
        {
          "id": 900,
          "name": "自転車本体"
        }
      ],
      "keyword": "ロードバイク",
      "score": null,
      "subtitle": "自転車本体",
      "title": "ロードバイク"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of suggestion items returned in the response array. |
| `country` | Two-letter country code for the marketplace locale, such as 'JP'. |
| `observed_at_ms` | Timestamp when the suggestion data was collected, in milliseconds since the Unix epoch. |
| `prefix` | The search prefix string submitted in the request. |
| `suggestions[].keyword` | The suggested search query string to use for search requests. |
| `suggestions[].title` | The primary display text for the autocomplete entry. |
| `suggestions[].subtitle` | Contextual subtitle or category path for the suggestion, or null if unassigned. |
| `suggestions[].categories[].id` | Numeric identifier of the category associated with the suggestion. |
| `suggestions[].categories[].name` | Japanese text label of the suggested category. |

### Notes

- Suggestions can be passed directly to [jp-mercari/search](search.md) along with matching category IDs to retrieve product listings.
- The `categories` list can be empty when a suggested keyword applies broadly across all categories.
- The `prefix` parameter accepts Japanese characters as well as alphanumeric search terms.
- Data comes from Mercari Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jp-mercari/suggest.json`](../../../catalog/models/jp-mercari/suggest.json) · Store page: https://www.sandbase.ai/model/jp-mercari/suggest
