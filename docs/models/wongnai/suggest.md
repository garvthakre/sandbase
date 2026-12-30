# Wongnai Suggest API: pricing, parameters and code examples

`wongnai/suggest` · data API · Wongnai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wongnai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wongnai%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before search_restaurants when the exact Thai keyword or category is unknown.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wongnai/suggest", "query": "Chiang Mai"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wongnai/suggest', {'query': 'Chiang Mai'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wongnai/suggest", {
  "query": "Chiang Mai"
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
	result, err := c.Run(ctx, "wongnai/suggest", sandbase.Params{
		"query": "Chiang Mai",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wongnai/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Partial keyword.  |

## Details

This API returns search autocomplete suggestions and related category URLs from Wongnai based on a partial search keyword. It accepts Thai or English text queries and returns matched search phrases along with structured category or tag identifiers.

### Use cases

- Map English food or dish names into the corresponding Thai keywords indexed by Wongnai.
- Provide real-time search-as-you-type autocomplete suggestions in food and travel applications.
- Discover Wongnai category IDs and product tag IDs associated with specific search terms.
- Normalize user-entered queries before submitting requests to [wongnai/search-restaurants](search-restaurants.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wongnai/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Chiang Mai"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Partial keyword. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Wongnai (wongnai.com)",
  "count": 10,
  "language": "th",
  "market": "TH",
  "observed_at_ms": 1798475825691,
  "query": "Chiang Mai",
  "source_url": "https://www.wongnai.com/_api/auto-completes.json?query=Chiang+Mai",
  "suggestions": [
    {
      "matched_type": 5,
      "matched_url": "https://www.wongnai.com/restaurants?categories=34",
      "phrase": "ส้มตำ",
      "url": "https://www.wongnai.com/businesses?q=%E0%B8%AA%E0%B9%89%E0%B8%A1%E0%B8%95%E0%B8%B3"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search string submitted in the request. |
| `count` | The total number of suggested phrases returned in the response. |
| `language` | The two-letter ISO language code for the response content, such as 'th'. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |
| `suggestions[]` | List of autocomplete suggestion objects matching the input query. |
| `suggestions[].phrase` | The suggested keyword or phrase text. |
| `suggestions[].matched_type` | Numeric identifier representing the entity type matched by the suggestion, such as a category or product tag. |
| `suggestions[].matched_url` | Wongnai web URL targeting the specific mapped entity, often containing category or product tag query parameters. |
| `suggestions[].url` | Wongnai business search URL prefilled with the suggested phrase. |

### Notes

- Accepts partial keywords in either English or Thai via the `query` string parameter.
- The `matched_url` field provides category IDs that can be referenced against [wongnai/categories](categories.md).
- Use the resolved Thai phrases or extracted category IDs as input filters for [wongnai/search-restaurants](search-restaurants.md).
- Data comes from Wongnai and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wongnai/suggest.json`](../../../catalog/models/wongnai/suggest.json) · Store page: https://www.sandbase.ai/model/wongnai/suggest
