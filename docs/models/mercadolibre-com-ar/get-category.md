# Mercado Libre Argentina Category Details API: pricing, parameters and code examples

`mercadolibre-com-ar/get-category` · data API · Mercado Libre Argentina · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercado-libre-argentina.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mercadolibre-com-ar%2Fget-category#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting a Mercado Libre Argentina category's active item volume, subcategory tree, or required product specification attributes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mercadolibre-com-ar%2Fget-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mercadolibre-com-ar%2Fget-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mercadolibre-com-ar/get-category", "category_id": "MLA1055"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mercadolibre-com-ar/get-category', {'category_id': 'MLA1055'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mercadolibre-com-ar/get-category", {
  "category_id": "MLA1055"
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
	result, err := c.Run(ctx, "mercadolibre-com-ar/get-category", sandbase.Params{
		"category_id": "MLA1055",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mercadolibre-com-ar/get-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category_id` | string | yes | Mercado Libre Argentina category ID (e.g. 'MLA1055'). Pattern: ^MLA[0-9]+$.  |
| `max_attributes` | number |  | Maximum number of attributes to include when include_attributes is true (default 25).  |
| `include_attributes` | boolean |  | Whether to fetch category product attributes (default true).  |

## Details

This API retrieves taxonomy details for a specific Mercado Libre Argentina category, including live listing counts, breadcrumb paths from the root, and child subcategories. It requires an Argentina category ID and accepts optional parameters to toggle and limit the retrieval of product specification attributes.

### Use cases

- Identifying required and optional product specification attributes prior to publishing inventory in a category.
- Rendering hierarchical category breadcrumbs on an e-commerce catalog page.
- Measuring the volume of active listings across different market segments in Argentina.
- Traversing category trees to determine if a node has subcategories or is a leaf category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mercadolibre-com-ar/get-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_id": "MLA1055"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | Yes | Mercado Libre Argentina category ID (e.g. 'MLA1055'). Pattern: ^MLA[0-9]+$. |
| `include_attributes` | boolean | No | Whether to fetch category product attributes (default true). |
| `max_attributes` | number | No | Maximum number of attributes to include when include_attributes is true (default 25). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": [
    {
      "attribute_group_name": "Otros",
      "catalog_required": true,
      "id": "BRAND",
      "name": "Marca",
      "required": true,
      "value_type": "string",
      "values_sample": []
    }
  ],
  "attributes_total": 198,
  "children_categories": [],
  "id": "MLA1055",
  "name": "Celulares y Smartphones",
  "path_from_root": [
    {
      "id": "MLA1051",
      "name": "Celulares y Teléfonos"
    }
  ],
  "permalink": null,
  "picture": "https://http2.mlstatic.com/storage/categories-api/images/fdca1620-3b63-4af2-bc0b-aeed17048d5d.png",
  "total_items_in_this_category": 91856,
  "url": "https://api.mercadolibre.com/categories/MLA1055"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique category identifier starting with the MLA prefix. |
| `name` | Display name of the category in Spanish. |
| `total_items_in_this_category` | Total count of live product listings active in this category. |
| `path_from_root[].id` | Category identifier for each ancestor in the breadcrumb path, ordered from the root category down to the current category. |
| `path_from_root[].name` | Display name of each ancestor category in the breadcrumb path. |
| `children_categories` | List of direct child subcategories under this category, returning an empty array if the category is a leaf node. |
| `attributes_total` | Total number of specification attributes configured for this category. |
| `attributes[].id` | Unique machine identifier for the attribute, such as BRAND or MODEL. |
| `attributes[].required` | Boolean indicating whether this attribute is mandatory when listing a product. |
| `attributes[].value_type` | Data type expected for the attribute value, such as string. |

### Notes

- The category_id parameter requires a string matching the pattern ^MLA[0-9]+$.
- Attribute retrieval defaults to true with a default limit of 25 items; adjust include_attributes or max_attributes to modify this behavior.
- For high-level category discovery, you can query [mercadolibre-com-ar/search-domains](search-domains.md) or [mercadolibre-com-ar/get-site-overview](get-site-overview.md).
- Data comes from Mercado Libre Argentina and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mercadolibre-com-ar/get-category.json`](../../../catalog/models/mercadolibre-com-ar/get-category.json) · Store page: https://www.sandbase.ai/model/mercadolibre-com-ar/get-category
