# Sam's Club Suggest API: pricing, parameters and code examples

`samsclub/suggest` · data API · Sam's Club · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sam-s-club.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=samsclub%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand a short term into the site's own search phrases, or jump straight to a product URL for `product`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "samsclub/suggest", "term": "versace"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('samsclub/suggest', {'term': 'versace'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("samsclub/suggest", {
  "term": "versace"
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
	result, err := c.Run(ctx, "samsclub/suggest", sandbase.Params{
		"term": "versace",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/samsclub/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `num` | number |  | Maximum number of query suggestions.  |
| `term` | string | yes | Partial search term, e.g. `versace`.  |

## Details

This API returns search autocomplete suggestions and direct product matches for a partial query on Sam's Club. It requires a text string via the `term` parameter, with an optional `num` parameter to limit the number of returned suggestions. The response provides suggested search phrases, destination URLs, and matching products when available.

### Use cases

- Building an interactive autocomplete dropdown for retail search interfaces.
- Expanding partial brand or product keywords into canonical Sam's Club search phrases.
- Discovering high-frequency search query variations for keyword and catalog research.
- Obtaining direct search result URLs for pre-computed user queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/samsclub/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "versace"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `num` | number | No | Maximum number of query suggestions. |
| `term` | string | Yes | Partial search term, e.g. `versace`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798474313955,
  "products": [],
  "source_url": "https://www.samsclub.com/typeahead/v3/complete?term=versace&cat=0&num=8&src=search",
  "suggestions": [
    {
      "query": "versace",
      "search_url": "https://www.samsclub.com/search?q=versace",
      "type": "QUERY"
    }
  ],
  "term": "versace"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the suggestion data was captured. |
| `products` | List of immediate product matches returned for the term, which may be empty if no specific items match. |
| `source_url` | The raw upstream URL invoked to retrieve the typeahead results. |
| `suggestions` | Array of query completion items matching the input term. |
| `suggestions[].query` | The suggested search phrase text. |
| `suggestions[].search_url` | The web URL to view full search results for this suggested query on Sam's Club. |
| `suggestions[].type` | The type of suggestion, such as QUERY. |
| `term` | The search term submitted in the request. |

### Notes

- Set the `num` parameter to adjust the maximum number of query suggestions returned.
- When typeahead does not surface direct item shortcuts, the `products` array remains empty.
- Pass any selected `suggestions[].query` string into [samsclub/search](search.md) to retrieve full product catalog listings.
- Data comes from Sam's Club and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/samsclub/suggest.json`](../../../catalog/models/samsclub/suggest.json) · Store page: https://www.sandbase.ai/model/samsclub/suggest
