# endoflife.date Products API: pricing, parameters and code examples

`endoflife-date/products` · data API · endoflife.date · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/endoflife-date.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=endoflife-date%2Fproducts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the endoflife.date product name for a technology (`postgres` → `postgresql`), or list every tracked product in a category such as `lang` or `database`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=endoflife-date%2Fproducts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=endoflife-date%2Fproducts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "endoflife-date/products", "query": "python"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('endoflife-date/products', {'query': 'python'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("endoflife-date/products", {
  "query": "python"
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
	result, err := c.Run(ctx, "endoflife-date/products", sandbase.Params{
		"query": "python",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/endoflife-date/products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Exact tag, e.g. `linux-distribution`, `javascript-runtime`, `google`.  |
| `query` | string |  | Substring matched against name, label and aliases, case-insensitive.  |
| `category` | string |  | Exact category: `app`, `database`, `device`, `framework`, `lang`, `os`, `server-app`, `service` or `standard`.  |

## Details

This API lists software and hardware products tracked by endoflife.date, along with their categories, tags, and canonical identifiers. It accepts optional filter parameters including a text search query, an exact category name, and an exact tag. The returned product names can be used to query detailed lifecycle and release endpoints.

### Use cases

- Resolve common technology aliases or search terms to exact canonical product identifiers.
- List all tracked technologies within a specific category such as 'database' or 'lang'.
- Find products associated with a specific ecosystem tag like 'linux-distribution'.
- Audit an organization's software dependencies against supported endoflife.date product names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/endoflife-date/products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "python"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Exact category: `app`, `database`, `device`, `framework`, `lang`, `os`, `server-app`, `service` or `standard`. |
| `query` | string | No | Substring matched against name, label and aliases, case-insensitive. |
| `tag` | string | No | Exact tag, e.g. `linux-distribution`, `javascript-runtime`, `google`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_size": 490,
  "products": [
    {
      "aliases": [],
      "category": "lang",
      "label": "Python",
      "name": "python",
      "tags": [
        "lang"
      ],
      "url": "https://endoflife.date/python"
    }
  ],
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catalog_size` | The total number of products tracked across the entire endoflife.date catalog. |
| `total` | The count of products matching the provided filter criteria in the current response. |
| `products` | An array containing the product entries that match the query parameters. |
| `products[].name` | The unique, slugified product identifier used in subsequent API requests. |
| `products[].label` | The human-readable display name of the product. |
| `products[].category` | The primary category classification for the product, such as 'lang' or 'database'. |
| `products[].aliases` | An array of alternative names or common abbreviations mapped to this product. |
| `products[].tags` | An array of keyword tags classifying the product into specific sub-ecosystems or groups. |
| `products[].url` | The full HTTPS URL pointing to the product page on endoflife.date. |

### Notes

- The 'query' parameter performs a case-insensitive substring match across each product's name, label, and aliases.
- The 'category' parameter requires an exact string matching one of the predefined options: 'app', 'database', 'device', 'framework', 'lang', 'os', 'server-app', 'service', or 'standard'.
- Product identifiers returned in 'products[].name' can be passed directly to [endoflife-date/product](product.md) or [endoflife-date/release](release.md) to retrieve cycle details and end-of-life dates.
- Data comes from endoflife.date and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/endoflife-date/products.json`](../../../catalog/models/endoflife-date/products.json) · Store page: https://www.sandbase.ai/model/endoflife-date/products
