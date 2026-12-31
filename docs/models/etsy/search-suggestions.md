# Etsy Shopping Query Suggestions API: pricing, parameters and code examples

`etsy/search-suggestions` · data API · Etsy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/etsy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=etsy%2Fsearch-suggestions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand or normalize a shopping query before looking for listings elsewhere.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=etsy%2Fsearch-suggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=etsy%2Fsearch-suggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "etsy/search-suggestions", "query": "ceramic mug"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('etsy/search-suggestions', {'query': 'ceramic mug'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("etsy/search-suggestions", {
  "query": "ceramic mug"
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
	result, err := c.Run(ctx, "etsy/search-suggestions", sandbase.Params{
		"query": "ceramic mug",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/etsy/search-suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Search text; must contain a non-whitespace character.  |

## Details

The Etsy Search Suggestions API returns query completion suggestions and simplified keyword tokens based on an input search phrase. It requires a single `query` parameter containing at least one non-whitespace character. The response includes text recommendations and target search URLs rather than individual product listings.

### Use cases

- Populating real-time autocomplete suggestions in an e-commerce search bar.
- Expanding single-keyword queries into high-intent multi-word search phrases.
- Extracting simplified search tokens to normalize user input across search systems.
- Constructing direct search links to Etsy for suggested product queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/etsy/search-suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ceramic mug"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Search text; must contain a non-whitespace character. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 11,
  "observed_at_ms": 1797150546602,
  "query": "ceramic mug",
  "simplified_queries": [
    "ceramic"
  ],
  "suggestions": [
    {
      "categories": [],
      "query": "ceramic mug",
      "search_url": "https://www.etsy.com/search?q=ceramic+mug"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggestion items returned in the response array. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the suggestion data was captured. |
| `query` | The exact search string submitted in the request. |
| `simplified_queries[]` | An individual normalized token or word derived by Etsy from the submitted query. |
| `suggestions[]` | An entry containing a suggested query string and its corresponding search URL. |
| `suggestions[].query` | The completed query string recommended for search. |
| `suggestions[].search_url` | The full Etsy web URL to execute a search for the suggested query. |

### Notes

- The request must include a `query` parameter with at least one non-whitespace character.
- This endpoint does not provide listing details or catalog search results; use [etsy/listing](listing.md) or [etsy/similar-listings](similar-listings.md) to fetch item data.
- Responses return a fixed list of suggestions without cursor or offset pagination.
- Data comes from Etsy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/etsy/search-suggestions.json`](../../../catalog/models/etsy/search-suggestions.json) · Store page: https://www.sandbase.ai/model/etsy/search-suggestions
