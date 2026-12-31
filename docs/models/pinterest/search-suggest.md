# Pinterest Autocomplete Suggestions API: pricing, parameters and code examples

`pinterest/search-suggest` · data API · Pinterest · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pinterest.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pinterest%2Fsearch-suggest#inspect)

**Price:** $0.003583 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete search queries and account suggestions for a specified keyword on Pinterest.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.003583 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.003583)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pinterest%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pinterest%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pinterest/search-suggest", "keyword": "christmas"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pinterest/search-suggest', {'keyword': 'christmas'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pinterest/search-suggest", {
  "keyword": "christmas"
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
	result, err := c.Run(ctx, "pinterest/search-suggest", sandbase.Params{
		"keyword": "christmas",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pinterest/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | What you type into the search box, up to 100 characters. Returns about 12 suggested searches and accounts, as the search box shows them.  |

## Details

Retrieve autocomplete suggestions directly from the Pinterest search interface for any text input. The endpoint returns roughly 12 suggested search phrases and accounts along with their display rankings. It requires a single keyword string of up to 100 characters.

### Use cases

- Populate autocomplete dropdowns in social media management and discovery tools.
- Identify trending related search terms to optimize pin titles and descriptions.
- Discover popular seasonal search phrases for campaign planning.
- Track search suggestion rankings for specific brand or product terms over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pinterest/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "christmas"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | What you type into the search box, up to 100 characters. Returns about 12 suggested searches and accounts, as the search box shows them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 12,
  "platform": "pinterest",
  "results": [
    {
      "collected_at": "2026-12-27T18:14:52+00:00",
      "keyword": "christmas wallpaper",
      "platform": "pinterest",
      "rank": 1,
      "row_type": "query"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The type of search operation executed. |
| `count` | The total number of suggestion items returned. |
| `platform` | The social network source of the data. |
| `results[]` | The list of suggested search terms and accounts. |
| `results[].collected_at` | The ISO 8601 timestamp recording when the suggestion was retrieved. |
| `results[].keyword` | The suggested search query text. |
| `results[].platform` | The source platform for the individual result. |
| `results[].rank` | The positional rank of the suggestion in the search dropdown list. |
| `results[].row_type` | The classification of the suggestion result, such as query. |

### Notes

- The keyword input must not exceed 100 characters.
- The endpoint returns approximately 12 suggested searches per query.
- Suggestions are ordered sequentially by the rank field starting at 1.

### Pricing

$0.003583 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pinterest/search-suggest.json`](../../../catalog/models/pinterest/search-suggest.json) · Store page: https://www.sandbase.ai/model/pinterest/search-suggest
