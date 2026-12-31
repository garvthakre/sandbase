# Seeed Studio IoT & Category Directory API: pricing, parameters and code examples

`seeedstudio/list-categories` · data API · Seeed Studio IoT & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seeed-studio-iot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seeedstudio%2Flist-categories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Discovering Seeed Studio category IDs and product counts for IoT modules, Grove sensors, SBCs, and edge-AI lines.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seeedstudio%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seeedstudio%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seeedstudio/list-categories", "query": "Grove"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seeedstudio/list-categories', {'query': 'Grove'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seeedstudio/list-categories", {
  "query": "Grove"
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
	result, err := c.Run(ctx, "seeedstudio/list-categories", sandbase.Params{
		"query": "Grove",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/seeedstudio/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum number of categories to return (default 20).  |
| `query` | string | yes | Category name keyword (e.g. Grove, XIAO, Sensor, Edge).  |

## Details

This endpoint searches Seeed Studio hardware categories by keyword and returns matching category records including IDs, hierarchy levels, and item counts. It accepts a search query string alongside optional page and limit pagination parameters. The returned category IDs can be used to retrieve items from specific hardware product lines.

### Use cases

- Locating category IDs for specific hardware families like Grove, XIAO, or reComputer to query their products.
- Checking total product counts across different Seeed Studio hardware modules and sensor families.
- Retrieving category page URLs and paths to build navigational directories for electronics components.
- Populating search auto-complete dropdowns for Seeed Studio component categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seeedstudio/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Grove"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of categories to return (default 20). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Category name keyword (e.g. Grove, XIAO, Sensor, Edge). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "items": [
    {
      "id": 2421,
      "level": 2,
      "name": "Grove",
      "product_count": 304,
      "uid": "MjQyMQ==",
      "url": "https://www.seeedstudio.com/Grove-c-2421.html",
      "url_path": "Grove-c-2421"
    }
  ],
  "query": "Grove",
  "source_url": "https://www.seeedstudio.com/graphql",
  "total_count": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of category items returned in the current response page. |
| `total_count` | The total number of categories matching the query across all pages. |
| `items[].id` | The unique numeric identifier for the category. |
| `items[].name` | The display name of the product category. |
| `items[].level` | The hierarchical depth level of the category in the catalog tree. |
| `items[].product_count` | The total number of products currently cataloged under this category. |
| `items[].uid` | The base64-encoded identifier string for the category. |
| `items[].url` | The full web URL to the category page on the Seeed Studio store. |
| `items[].url_path` | The relative URL slug identifying the category page. |

### Notes

- Pagination is configured using `page` (starting at 1) and `limit` (defaulting to 20 results per request).
- If no categories match the search query, the response returns an empty `items` array with `count` and `total_count` set to 0.
- Use the numeric `items[].id` value with [seeedstudio/get-category-products](get-category-products.md) to fetch product listings within that specific category.
- Data comes from Seeed Studio IoT & and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seeedstudio/list-categories.json`](../../../catalog/models/seeedstudio/list-categories.json) · Store page: https://www.sandbase.ai/model/seeedstudio/list-categories
