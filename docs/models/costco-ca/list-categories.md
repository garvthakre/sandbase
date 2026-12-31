# Costco Canada Category Directory API: pricing, parameters and code examples

`costco-ca/list-categories` · data API · Costco Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/costco-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=costco-ca%2Flist-categories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Before a category search when the slug is not known.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "costco-ca/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('costco-ca/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("costco-ca/list-categories", {});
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
	result, err := c.Run(ctx, "costco-ca/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/costco-ca/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `parent` | string |  | Slug; keeps only the categories directly under it, e.g. electronics.  |
| `contains` | string |  | Keeps only names containing this text, ignoring case, e.g. laptop.  |
| `language` | string |  | Language of the names and of contains.  |

## Details

This API returns costco.ca product categories along with their URL slugs, hierarchical paths, parent categories, and total product counts in English or French. All request parameters are optional, allowing you to fetch the full catalog tree, retrieve child categories under a specific parent slug, or filter names by keyword.

### Use cases

- Looking up category slugs to supply as filters to category-based product search queries.
- Navigating the site hierarchy level by level using parent category slugs.
- Finding specific department slugs matching a text substring like 'laptop' or 'appliances'.
- Measuring the catalog depth and active product volume across departments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/costco-ca/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contains` | string | No | Keeps only names containing this text, ignoring case, e.g. laptop. |
| `language` | string | No | Language of the names and of contains. |
| `parent` | string | No | Slug; keeps only the categories directly under it, e.g. electronics. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "name": "Appliances",
      "parent": null,
      "path": "Appliances",
      "product_count": 1734,
      "slug": "appliances"
    }
  ],
  "contains": null,
  "count": 293,
  "language": "en",
  "observed_at_ms": 1798474404290,
  "parent": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of category objects matching the request parameters. |
| `categories[].name` | Display name of the category in the selected language. |
| `categories[].parent` | Slug of the immediate parent category, or null for top-level categories. |
| `categories[].path` | Hierarchical category breadcrumb path joined by ' > '. |
| `categories[].product_count` | Total number of items listed in this category. |
| `categories[].slug` | Machine-readable identifier used for category filtering. |
| `count` | Total number of category entries returned in the response. |
| `language` | Language code applied to the category names and text search, such as 'en'. |
| `observed_at_ms` | Unix timestamp in milliseconds when the category snapshot was taken. |

### Notes

- Category values from `categories[].slug` can be passed directly to [costco-ca/search-products](search-products.md) to scope product listings.
- A site-wide search omitting `parent` leaves out some minor categories; provide a `parent` slug to return all direct child categories under that node.
- The `contains` parameter performs case-insensitive substring matching against category names in the specified `language`.
- Data comes from Costco Canada and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/costco-ca/list-categories.json`](../../../catalog/models/costco-ca/list-categories.json) · Store page: https://www.sandbase.ai/model/costco-ca/list-categories
