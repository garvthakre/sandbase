# OfferUp Categories API: pricing, parameters and code examples

`offerup/categories` · data API · OfferUp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/offerup.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=offerup%2Fcategories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull OfferUp category taxonomy nodes with IDs, display labels, and paths. Filter by parent ID, toggle level-3 subcategories, or target by US ZIP code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "offerup/categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('offerup/categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("offerup/categories", {});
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
	result, err := c.Run(ctx, "offerup/categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/offerup/categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zipcode` | string |  | US ZIP code OfferUp's taxonomy request is scoped to (the site sends the visitor's ZIP). Pattern: ^[0-9]{5}$.  |
| `parent_id` | string |  | Return only this category and its descendants. Pattern: ^[0-9]{1,4}(\.[0-9]{1,4}){0,2}$.  |
| `include_l3` | boolean |  | Include level-3 leaf categories.  |

## Details

This API returns OfferUp's category taxonomy as a flat list of hierarchy nodes, including identifiers, display labels, hierarchy levels, and paths. All request parameters are optional, though you can filter by parent category ID, omit level-3 subcategories, or specify a US ZIP code.

### Use cases

- Look up category IDs (`cid`) to pass into category-filtered search queries in [offerup/search-listings](search-listings.md).
- Populate category navigation menus or drill-down filters in custom marketplace interfaces.
- Fetch only immediate subcategories under a specific department by providing a `parent_id`.
- Map internal product catalog classifications to OfferUp taxonomy nodes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/offerup/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_l3` | boolean | No | Include level-3 leaf categories. |
| `parent_id` | string | No | Return only this category and its descendants. Pattern: ^[0-9]{1,4}(\.[0-9]{1,4}){0,2}$. |
| `zipcode` | string | No | US ZIP code OfferUp's taxonomy request is scoped to (the site sends the visitor's ZIP). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "child_count": 12,
      "id": "1",
      "label": "Electronics & Media",
      "level": 1,
      "order": 0,
      "parent_id": null,
      "path": "/1",
      "url": "https://offerup.com/search?cid=1"
    }
  ],
  "count": 1244,
  "include_l3": true,
  "observed_at_ms": 1798474073705,
  "parent_id": null,
  "zipcode": "98101"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].id` | The category identifier, formatted as dot-separated numeric segments matching hierarchy depth (e.g., '1' or '1.1.2'). |
| `categories[].label` | The user-facing display name of the category. |
| `categories[].level` | The depth of the category in the hierarchy, from 1 for top-level departments up to 3 for leaf nodes. |
| `categories[].parent_id` | The category identifier of the direct parent node, or null for root-level categories. |
| `categories[].child_count` | The number of direct child categories nested under this node. |
| `categories[].path` | The URL-style slash-separated path representing the hierarchy descent (e.g., '/1/1/2'). |
| `categories[].url` | The direct OfferUp search URL corresponding to this category's filter. |
| `count` | The total number of category items returned in the categories array. |
| `observed_at_ms` | The Unix timestamp in milliseconds when this taxonomy snapshot was generated. |

### Notes

- Category IDs obtained from `categories[].id` map directly to the `category_id` parameter expected by [offerup/search-listings](search-listings.md).
- The `parent_id` parameter accepts dot-separated numbers up to three levels deep matching the pattern `^[0-9]{1,4}(\.[0-9]{1,4}){0,2}$`.
- Set `include_l3` to `false` to exclude level-3 leaf categories and reduce the response payload size.
- The `zipcode` parameter requires a standard 5-digit US postal code string matching `^[0-9]{5}$`.
- Data comes from OfferUp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/offerup/categories.json`](../../../catalog/models/offerup/categories.json) · Store page: https://www.sandbase.ai/model/offerup/categories
