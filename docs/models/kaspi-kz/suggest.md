# Kaspi.kz marketplace Suggest API: pricing, parameters and code examples

`kaspi-kz/suggest` · data API · Kaspi.kz marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaspi-kz-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaspi-kz%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand a brand or model fragment into the search phrases Kaspi itself proposes before calling `search_products`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaspi-kz/suggest", "term": "grundfos"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaspi-kz/suggest', {'term': 'grundfos'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaspi-kz/suggest", {
  "term": "grundfos"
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
	result, err := c.Run(ctx, "kaspi-kz/suggest", sandbase.Params{
		"term": "grundfos",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaspi-kz/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string | yes | Term.  |
| `city_id` | string |  | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$.  |

## Details

This API returns search autocomplete suggestions, next-word completions, and related marketplace categories for a partial query on Kaspi.kz. It takes a search string and an optional city identifier to return localized suggestions.

### Use cases

- Populate real-time search autocomplete dropdowns in e-commerce interfaces.
- Expand brand or model fragments into complete query phrases before querying product search.
- Identify which product categories Kaspi associates with specific keywords or brand names.
- Collect search phrase variations and suffix completions for catalog keyword research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaspi-kz/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"term": "grundfos"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city_id` | string | No | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$. |
| `term` | string | Yes | Term. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "completions": [
    "upa"
  ],
  "count": 5,
  "country": "KZ",
  "observed_at_ms": 1798474001272,
  "suggestions": [
    {
      "categories": [
        {
          "code": "Water pumps",
          "title": "Водяные насосы",
          "url": "https://kaspi.kz/shop/search/?text=grundfos upa&q=:category:Water pumps&qs=suggestion"
        }
      ],
      "text": "grundfos upa",
      "url": "https://kaspi.kz/shop/search/?text=grundfos upa&qs=suggestion"
    }
  ],
  "term": "grundfos"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `term` | The search string submitted in the request. |
| `count` | Total count of suggestion items returned. |
| `country` | Two-letter ISO country code for the marketplace locale. |
| `observed_at_ms` | Epoch timestamp in milliseconds when the query was executed. |
| `completions[]` | Individual words or short phrases suggested to complete the current term. |
| `suggestions[].text` | Full suggested search query phrase. |
| `suggestions[].url` | Full URL on Kaspi.kz for the general search results of the suggested phrase. |
| `suggestions[].categories[].code` | Identifier or code for the category matching the suggested query. |
| `suggestions[].categories[].title` | Localized display title of the category matching the suggested query. |
| `suggestions[].categories[].url` | Full URL on Kaspi.kz for search results pre-filtered to the specified category. |

### Notes

- The `city_id` parameter accepts a numeric string of 6 to 12 digits, defaulting to Almaty (750000000); valid IDs can be obtained from [kaspi-kz/cities](cities.md).
- Suggested phrases from `suggestions[].text` can be passed as the search query to [kaspi-kz/search-products](search-products.md) to retrieve specific items.
- If Kaspi has no matching autocomplete entries for a rare or invalid term, `suggestions` and `completions` return as empty arrays.
- Data comes from Kaspi.kz marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaspi-kz/suggest.json`](../../../catalog/models/kaspi-kz/suggest.json) · Store page: https://www.sandbase.ai/model/kaspi-kz/suggest
