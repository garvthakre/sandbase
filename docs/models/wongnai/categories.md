# Wongnai Categories API: pricing, parameters and code examples

`wongnai/categories` · data API · Wongnai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wongnai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wongnai%2Fcategories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Wongnai restaurant categories, hierarchy groups, localized Thai and English names, and active business counts by optional query string.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wongnai/categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wongnai/categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wongnai/categories", {});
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
	result, err := c.Run(ctx, "wongnai/categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wongnai/categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Name filter (Thai or English substring).  |

## Details

Returns Wongnai's restaurant category hierarchy grouped by types such as cuisine nationality, dish type, and venue classification. Each category entry includes its identifier, Thai name, English international name, and active business count. Requests accept an optional substring filter to search category names in Thai or English.

### Use cases

- Look up category IDs like Japanese (2) or Isan Food (34) to pass as filters in restaurant searches.
- Build category navigation menus and dropdown filters with localized Thai and English labels.
- Audit business coverage across various cuisine types and venue styles in the Wongnai database.
- Auto-complete category selections when users type partial English or Thai food keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wongnai/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Name filter (Thai or English substring). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Wongnai (wongnai.com)",
  "count": 112,
  "groups": [
    {
      "categories": [
        {
          "business_count": 21558,
          "id": 33,
          "international_name": "International Food",
          "name": "อาหารนานาชาติ",
          "subcategories": []
        }
      ],
      "id": 1,
      "name": "สัญชาติอาหาร"
    }
  ],
  "language": "th",
  "market": "TH",
  "observed_at_ms": 1798475809410,
  "query": null,
  "source_url": "https://www.wongnai.com/_api/categories/groups.json?domain=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of categories returned across all groups. |
| `groups[].id` | Unique integer identifier for the category group. |
| `groups[].name` | Title of the category group in Thai (e.g., cuisine nationality, dish type). |
| `groups[].categories[].id` | Unique integer identifier for the category, used as a filter in restaurant queries. |
| `groups[].categories[].name` | Display name of the category in Thai. |
| `groups[].categories[].international_name` | Standard English name of the category. |
| `groups[].categories[].business_count` | Number of listed businesses associated with this category. |
| `groups[].categories[].subcategories` | Array of child categories nested under this category. |
| `observed_at_ms` | Timestamp when the category data was retrieved, expressed in epoch milliseconds. |

### Notes

- Passing a string to `query` performs a case-insensitive substring match against both `name` and `international_name` fields.
- Send an empty JSON object `{}` to fetch the complete category tree without filtering.
- Use the returned `groups[].categories[].id` values to populate the `category_ids` parameter in [wongnai/search-restaurants](search-restaurants.md).
- Data comes from Wongnai and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wongnai/categories.json`](../../../catalog/models/wongnai/categories.json) · Store page: https://www.sandbase.ai/model/wongnai/categories
