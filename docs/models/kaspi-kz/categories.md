# Kaspi.kz marketplace Categories API: pricing, parameters and code examples

`kaspi-kz/categories` · data API · Kaspi.kz marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaspi-kz-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaspi-kz%2Fcategories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse the catalogue structure or find the category code for a product family.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaspi-kz/categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaspi-kz/categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaspi-kz/categories", {});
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
	result, err := c.Run(ctx, "kaspi-kz/categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaspi-kz/categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `depth` | number |  | Menu depth to request; defaults to 1.  |
| `city_id` | string |  | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$.  |

## Details

This API returns the desktop category taxonomy for Kaspi.kz in a flattened list format for a specific city. It accepts an optional city ID and an optional depth parameter that defines how many levels of the category tree to traverse.

### Use cases

- Look up category codes required to filter product searches in specific catalog departments.
- Map Kaspi's product taxonomy and nesting structure against an internal catalog.
- Extract direct web URLs for category landing pages on the Kaspi.kz storefront.
- Track additions or structural changes across top-level and nested store categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaspi-kz/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city_id` | string | No | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$. |
| `depth` | number | No | Menu depth to request; defaults to 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category_codes": [
        "Smartphones and gadgets"
      ],
      "code": "Smartphones and gadgets",
      "level": 1,
      "parent_code": null,
      "title": "Телефоны и гаджеты",
      "url": "https://kaspi.kz/shop/c/smartphones%20and%20gadgets/"
    }
  ],
  "city_id": "750000000",
  "count": 20,
  "country": "KZ",
  "depth": 1,
  "observed_at_ms": 1798473997955
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].code` | Identifier string for the category, used as the category_code filter in search requests. |
| `categories[].category_codes[]` | List of category code strings representing the path down to this category. |
| `categories[].level` | Depth level of the category in the hierarchy, starting at 1 for root categories. |
| `categories[].parent_code` | Category code of the direct parent, or null for top-level categories. |
| `categories[].title` | Display title of the category in Russian. |
| `categories[].url` | Full web URL for the category page on Kaspi.kz. |
| `city_id` | City identifier code applied to the query. |
| `count` | Total number of category items returned in the categories array. |
| `depth` | Depth level of the tree hierarchy that was requested. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the category data was captured. |

### Notes

- Valid city identifiers are 6 to 12 digit numeric strings and can be found using [kaspi-kz/cities](cities.md).
- If not specified, city_id defaults to 750000000 (Almaty) and depth defaults to 1 (returning the 20 top-level categories).
- The values in categories[].code can be passed directly to the category_code parameter in [kaspi-kz/search-products](search-products.md).
- Data comes from Kaspi.kz marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaspi-kz/categories.json`](../../../catalog/models/kaspi-kz/categories.json) · Store page: https://www.sandbase.ai/model/kaspi-kz/categories
