# Ravenol Shop Suggest Terms API: pricing, parameters and code examples

`ravenol-shop-de/suggest-terms` · data API · Ravenol Shop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ravenol-shop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ravenol-shop-de%2Fsuggest-terms#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a partial or uncertain product name into the terms the shop's own search suggests, then call search_products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Fsuggest-terms#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Fsuggest-terms#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ravenol-shop-de/suggest-terms", "prefix": "turbo"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ravenol-shop-de/suggest-terms', {'prefix': 'turbo'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ravenol-shop-de/suggest-terms", {
  "prefix": "turbo"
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
	result, err := c.Run(ctx, "ravenol-shop-de/suggest-terms", sandbase.Params{
		"prefix": "turbo",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ravenol-shop-de/suggest-terms` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prefix` | string | yes | Search prefix, e.g. `turbo`. Not blank.  |

## Details

The Ravenol Shop Suggest Terms API returns up to 20 autocomplete search suggestions for a specified text prefix. It requires a single non-empty `prefix` string representing a partial product title, keyword, or oil grade. The resulting suggestions can be used to display live search options or prepare inputs for product search endpoints.

### Use cases

- Populate real-time search autocomplete menus in automotive parts storefronts.
- Help users complete partial or mistyped lubricant keywords with valid shop query terms.
- Generate suggested search terms to query the [ravenol-shop-de/search-products](search-products.md) API.
- Identify common search phrases and product groupings matching specific brand prefixes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ravenol-shop-de/suggest-terms" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "turbo"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | Yes | Search prefix, e.g. `turbo`. Not blank. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "observed_at_ms": 1798474275328,
  "prefix": "turbo",
  "terms": [
    "turbo"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggested query strings included in the response. |
| `observed_at_ms` | The Unix timestamp in milliseconds at which the suggestions were recorded. |
| `prefix` | The search prefix string that was provided in the request. |
| `terms` | A list of recommended search query strings matching the provided prefix. |
| `terms[]` | An individual suggested query term string. |

### Notes

- The `prefix` parameter is required and cannot be blank.
- The endpoint returns up to 20 suggested query terms per request.
- You can take any string from `terms[]` and supply it as the query for [ravenol-shop-de/search-products](search-products.md) to fetch matching items.
- Data comes from Ravenol Shop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ravenol-shop-de/suggest-terms.json`](../../../catalog/models/ravenol-shop-de/suggest-terms.json) · Store page: https://www.sandbase.ai/model/ravenol-shop-de/suggest-terms
