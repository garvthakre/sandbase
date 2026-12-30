# idealo Germany Suggest API: pricing, parameters and code examples

`idealo-de/suggest` · data API · idealo Germany · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/idealo-germany.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=idealo-de%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a vague term to a category_id or a product before search_products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "idealo-de/suggest", "query": "dior sauvage"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('idealo-de/suggest', {'query': 'dior sauvage'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("idealo-de/suggest", {
  "query": "dior sauvage"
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
	result, err := c.Run(ctx, "idealo-de/suggest", sandbase.Params{
		"query": "dior sauvage",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/idealo-de/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `max` | number |  | Max.  |
| `query` | string | yes | Query.  |

## Details

This API returns search-box suggestions from idealo.de for a given text string. It provides matches for categories, specific products, and trending terms along with their internal IDs and direct URLs. A text query is required, and an optional parameter allows you to cap the maximum number of suggestions returned.

### Use cases

- Resolve ambiguous search terms to a specific category ID before querying product listings.
- Power autocomplete and search-as-you-type dropdowns for German e-commerce applications.
- Route user searches directly to a product page using the extracted product ID.
- Identify whether a search phrase or product is currently trending on idealo.de.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/idealo-de/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "dior sauvage"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max` | number | No | Max. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "DE",
  "observed_at_ms": 1798473887793,
  "query": "dior sauvage",
  "suggestions": [
    {
      "category_id": "27375",
      "kind": "category",
      "location": "in Rasur- & Bartpflege",
      "product_id": null,
      "title": "Dior Eau Sauvage",
      "title_full": "Dior Eau Sauvage - in Rasur- & Bartpflege",
      "trending": false,
      "url": "https://www.idealo.de/preisvergleich/ProductCategory/27375F5335801.html"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code for the marketplace, such as "DE". |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the response was generated. |
| `query` | The input search string that produced the suggestions. |
| `suggestions[].kind` | Type of suggestion returned, such as "category" or "product". |
| `suggestions[].category_id` | Numeric ID of the suggested category as a string, or null if the suggestion is a product. |
| `suggestions[].product_id` | Numeric ID of the suggested product as a string, or null if the suggestion is a category. |
| `suggestions[].title` | Display title of the suggested product or category name. |
| `suggestions[].title_full` | Full title string including contextual hierarchy, such as department or parent category. |
| `suggestions[].trending` | Boolean flag indicating if the suggestion is currently marked as trending. |
| `suggestions[].url` | Complete idealo.de URL leading to the product offers or category comparison page. |

### Notes

- Use the `max` numeric parameter in the request body to limit the count of items returned in `suggestions`.
- Categories return a non-null `category_id`, which can be passed to [idealo-de/search-products](search-products.md) to filter product searches.
- Products return a non-null `product_id`, which can be used to query pricing directly via [idealo-de/product-offers](product-offers.md).
- Data comes from idealo Germany and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/idealo-de/suggest.json`](../../../catalog/models/idealo-de/suggest.json) · Store page: https://www.sandbase.ai/model/idealo-de/suggest
