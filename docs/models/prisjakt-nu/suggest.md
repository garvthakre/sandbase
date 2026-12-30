# Prisjakt Sweden Suggest API: pricing, parameters and code examples

`prisjakt-nu/suggest` · data API · Prisjakt Sweden · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjakt-sweden.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjakt-nu%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolving a vague or partial product name to concrete product ids or a better search phrase before searching.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjakt-nu/suggest", "query": "iphone 15"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjakt-nu/suggest', {'query': 'iphone 15'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjakt-nu/suggest", {
  "query": "iphone 15"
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
	result, err := c.Run(ctx, "prisjakt-nu/suggest", sandbase.Params{
		"query": "iphone 15",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjakt-nu/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Partial search text.  |

## Details

The Prisjakt Sweden Suggest API returns autocomplete search suggestions based on a partial text input. It outputs matching search phrases, products, category filters, and store entities corresponding to the Swedish market. The request requires a single JSON object containing the `query` string.

### Use cases

- Building an interactive autocomplete dropdown for Swedish consumer product search inputs.
- Resolving partial or mistyped product names to standardized search phrases.
- Extracting exact Prisjakt product IDs from partial text before calling detailed lookup endpoints.
- Discovering common model variants and query expansions for consumer electronics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjakt-nu/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "iphone 15"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Partial search text. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "SE",
  "currency": "SEK",
  "observed_at_ms": 1798474101327,
  "query": "iphone 15",
  "suggestions": [
    {
      "category": null,
      "category_filter_id": null,
      "kind": "phrase",
      "price": null,
      "product_id": null,
      "store_id": null,
      "text": "iphone 15",
      "url": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggestions returned in the response array. |
| `country` | Two-letter ISO country code for the targeted catalog market (e.g., 'SE'). |
| `currency` | Three-letter ISO currency code for associated prices (e.g., 'SEK'). |
| `observed_at_ms` | Unix timestamp in milliseconds recorded when the suggestion results were generated. |
| `query` | The original partial search string submitted in the request. |
| `suggestions[].kind` | Classification of the suggestion item, such as 'phrase' or product. |
| `suggestions[].text` | Display text for the suggested search phrase or product title. |
| `suggestions[].product_id` | Unique product identifier when the suggestion points to a specific item, otherwise null. |
| `suggestions[].price` | Lowest available price for the product in the local currency, or null for phrases. |

### Notes

- Entity-specific fields like `product_id`, `price`, `category_filter_id`, and `store_id` remain null when `kind` is 'phrase'.
- The endpoint requires a non-empty `query` string and does not accept pagination parameters.
- Returned product IDs can be looked up directly using [prisjakt-nu/get-product](get-product.md), or refined phrases can be passed to [prisjakt-nu/search-products](search-products.md).
- Data comes from Prisjakt Sweden and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjakt-nu/suggest.json`](../../../catalog/models/prisjakt-nu/suggest.json) · Store page: https://www.sandbase.ai/model/prisjakt-nu/suggest
