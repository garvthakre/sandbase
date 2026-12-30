# Goldin Suggest API: pricing, parameters and code examples

`goldin/suggest` · data API · Goldin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/goldin.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=goldin%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To expand or correct a keyword before search_lots.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "goldin/suggest", "keyword": "Michael Jordan"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('goldin/suggest', {'keyword': 'Michael Jordan'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("goldin/suggest", {
  "keyword": "Michael Jordan"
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
	result, err := c.Run(ctx, "goldin/suggest", sandbase.Params{
		"keyword": "Michael Jordan",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/goldin/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `size` | number |  | Default 8.  |
| `keyword` | string | yes | Keyword.  |

## Details

The Goldin Suggest API returns search phrase suggestions and completions based on a given query prefix or phrase. It requires a search keyword and optionally accepts a size parameter to control the maximum number of returned terms.

### Use cases

- Powering typeahead and autocomplete dropdowns in custom search boxes.
- Normalizing or expanding search terms before submitting them to lot queries.
- Discovering common search qualifiers such as 'auto' or 'signed' for a given player or category.
- Presenting related search term recommendations on empty or low-yield search result pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/goldin/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "Michael Jordan"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Keyword. |
| `size` | number | No | Default 8. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "keyword": "Michael Jordan",
  "observed_at_ms": 1798474394573,
  "suggestions": [
    "michael jordan"
  ],
  "total": 255
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of suggestion strings returned in the current response. |
| `keyword` | The input search query or prefix submitted in the request. |
| `observed_at_ms` | The Unix timestamp in milliseconds representing when the response was retrieved. |
| `suggestions` | A list of recommended search phrases matching or extending the input keyword. |
| `suggestions[]` | An individual suggested search string. |
| `total` | The total number of available query suggestions matching the keyword in the index. |

### Notes

- The `size` parameter sets the maximum number of suggestions returned and defaults to 8.
- If no matching suggestions are found for the keyword, `suggestions` returns an empty list and `count` will be 0.
- You can pass any item from `suggestions` directly into [goldin/search-lots](search-lots.md) to find matching items.
- Data comes from Goldin and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/goldin/suggest.json`](../../../catalog/models/goldin/suggest.json) · Store page: https://www.sandbase.ai/model/goldin/suggest
