# Guinness World Records List Categories API: pricing, parameters and code examples

`guinnessworldrecords/list-categories` · data API · Guinness World Records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/guinness-world-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=guinnessworldrecords%2Flist-categories#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering official Guinness World Records categories and how many records exist per category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=guinnessworldrecords%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=guinnessworldrecords%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "guinnessworldrecords/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('guinnessworldrecords/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("guinnessworldrecords/list-categories", {});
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
	result, err := c.Run(ctx, "guinnessworldrecords/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/guinnessworldrecords/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string |  | Optional search term to scope category counts (default 'tallest').  |
| `limit` | number |  | Maximum number of categories to return (default 50, max 200).  |
| `query` | string |  | Optional substring filter over category names.  |

## Details

This API returns Guinness World Records category facets along with the number of matching records in each category. It accepts an optional record search term, an optional substring filter for category names, and an item limit.

### Use cases

- Displaying a faceted category navigation menu for a records search interface.
- Identifying which subject categories contain the highest concentration of records for a given keyword.
- Filtering category listings by name to find specific topics like gaming or sports.
- Estimating dataset distribution across record categories prior to querying detailed record entries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/guinnessworldrecords/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of categories to return (default 50, max 200). |
| `query` | string | No | Optional substring filter over category names. |
| `term` | string | No | Optional search term to scope category counts (default 'tallest'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "name": "Misc",
      "record_count": 618
    }
  ],
  "query": null,
  "source_url": "https://apiv1.guinnessworldrecords.com/search?term=tallest&page=1&type=all&max=5",
  "term": "tallest",
  "total_categories": 471
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories` | List of category objects matching the query and search term. |
| `categories[].name` | The official name of the category. |
| `categories[].record_count` | The total number of records under this category matching the search term. |
| `query` | The substring filter applied to the category names, or null if omitted. |
| `source_url` | The URL endpoint used to generate the category aggregation. |
| `term` | The search term applied to scope the record counts across categories. |
| `total_categories` | The total count of available categories matching the query. |

### Notes

- The 'limit' parameter defaults to 50 and accepts an integer up to 200.
- If omitted, the 'term' parameter defaults to 'tallest'.
- Use [guinnessworldrecords/search-records](search-records.md) to retrieve individual record items within these categories.
- Data comes from Guinness World Records and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/guinnessworldrecords/list-categories.json`](../../../catalog/models/guinnessworldrecords/list-categories.json) · Store page: https://www.sandbase.ai/model/guinnessworldrecords/list-categories
