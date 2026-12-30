# Open Food Facts Suggest API: pricing, parameters and code examples

`world-openfoodfacts/suggest` · data API · Open Food Facts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/open-food-facts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=world-openfoodfacts%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a category, brand, label or country name the user typed into the taxonomy id before filtering with `search`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=world-openfoodfacts%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=world-openfoodfacts%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "world-openfoodfacts/suggest", "prefix": "oat"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('world-openfoodfacts/suggest', {'prefix': 'oat'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("world-openfoodfacts/suggest", {
  "prefix": "oat"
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
	result, err := c.Run(ctx, "world-openfoodfacts/suggest", sandbase.Params{
		"prefix": "oat",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/world-openfoodfacts/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Language of the names to match and return; default `en`. Pattern: ^[a-z]{2}$.  |
| `size` | number |  | Maximum number of options; default 10.  |
| `prefix` | string | yes | Typed text to complete, e.g. `oat`.  |
| `taxonomies` | array |  | Taxonomies to complete in; default `category` and `brand`.  |

## Details

This API autocompletes Open Food Facts taxonomy entries—including categories, brands, labels, and countries—based on a typed text prefix. It returns canonical taxonomy identifiers and their localized display names. Requests require a text prefix and support optional parameters for language, result limit, and target taxonomies.

### Use cases

- Populate interactive autocomplete dropdowns for brand and category search inputs.
- Convert user-entered text into canonical taxonomy IDs to pass into product search filters.
- Standardize free-form label and country names against official taxonomy keys.
- Lookup localized display labels for taxonomy items in specific two-letter language codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/world-openfoodfacts/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "oat"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Language of the names to match and return; default `en`. Pattern: ^[a-z]{2}$. |
| `prefix` | string | Yes | Typed text to complete, e.g. `oat`. |
| `size` | number | No | Maximum number of options; default 10. |
| `taxonomies` | array<string> | No | Taxonomies to complete in; default `category` and `brand`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "lang": "en",
  "observed_at_ms": 1798475729543,
  "options": [
    {
      "id": "en:oat",
      "taxonomy": "category",
      "text": "Oat"
    }
  ],
  "prefix": "oat",
  "taxonomies": [
    "category"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggestion options returned in the response. |
| `lang` | Two-letter language code used for matching and rendering the suggestion names. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the response was generated. |
| `options[]` | Array of taxonomy suggestions matching the prefix. |
| `options[].id` | Canonical taxonomy identifier, prefixed by language or scope (for example, `en:oat` or `xx:oatly`). |
| `options[].taxonomy` | The taxonomy category of the match, such as `category` or `brand`. |
| `options[].text` | Display name of the taxonomy entry in the requested language. |
| `prefix` | The search prefix string submitted in the query. |
| `taxonomies[]` | List of taxonomy categories included in the suggestion search. |

### Notes

- The `prefix` parameter is required, while `lang` defaults to `en` and accepts a two-letter lowercase code matching `^[a-z]{2}$`.
- By default, the query searches within the `category` and `brand` taxonomies unless customized via the `taxonomies` array parameter.
- Result counts are bounded by `size`, which defaults to 10 if omitted.
- Canonical IDs returned in `options[].id` can be passed directly as filter parameters to [world-openfoodfacts/search](search.md).
- Data comes from Open Food Facts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/world-openfoodfacts/suggest.json`](../../../catalog/models/world-openfoodfacts/suggest.json) · Store page: https://www.sandbase.ai/model/world-openfoodfacts/suggest
