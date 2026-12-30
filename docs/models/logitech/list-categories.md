# Logitech Hardware Catalog List Categories API: pricing, parameters and code examples

`logitech/list-categories` · data API · Logitech Hardware Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/logitech-hardware-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=logitech%2Flist-categories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

List Logitech hardware categories with slugs, names, descriptions, and store URLs. Filter segments using a search query and restrict counts with a limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=logitech%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=logitech%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "logitech/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('logitech/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("logitech/list-categories", {});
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
	result, err := c.Run(ctx, "logitech/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/logitech/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum categories to return (default 50).  |
| `query` | string |  | Optional substring filter on category name, group, or description.  |

## Details

This endpoint returns Logitech hardware categories, including category slugs, names, descriptions, and storefront URLs. It accepts an optional search query to filter categories and an optional limit to restrict the number of returned entries.

### Use cases

- Discover valid category slugs to query hardware models using the logitech/list-category-products API.
- Build navigation trees or faceted search menus for Logitech peripherals.
- Search for specific hardware segments like gaming mice or mechanical keyboards using keyword filters.
- Map internal product taxonomies to standard Logitech store categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/logitech/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum categories to return (default 50). |
| `query` | string | No | Optional substring filter on category name, group, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "description": "Explore a variety of wireless and wired mice designed for different uses, including professional work and gaming.",
      "group": "Mice",
      "name": "Mice",
      "slug": "mice",
      "url": "https://logitech.com/en-us/shop/c/mice"
    }
  ],
  "matched": 12,
  "returned": 12,
  "total": 12,
  "url": "https://www.logitech.com/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of category records matching the request parameters. |
| `categories[].name` | Display name of the category. |
| `categories[].slug` | Identifier used to reference the category in related endpoints. |
| `categories[].group` | Broader classification grouping multiple related categories together. |
| `categories[].description` | Text summary detailing the hardware included in the category. |
| `categories[].url` | Full web address to the category landing page on the Logitech storefront. |
| `matched` | Count of categories matching the filter before applying the limit. |
| `returned` | Count of category records present in the current response. |
| `total` | Total count of available categories across the entire catalog. |
| `url` | Web address of the directory source containing the category definitions. |

### Notes

- The `limit` parameter defaults to 50 if not specified in the request.
- The `query` parameter performs a substring search across category names, group classifications, and descriptions.
- Use category slugs from `categories[].slug` with [logitech/list-category-products](list-category-products.md) to list products within a category.
- Data comes from Logitech Hardware Catalog and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/logitech/list-categories.json`](../../../catalog/models/logitech/list-categories.json) · Store page: https://www.sandbase.ai/model/logitech/list-categories
