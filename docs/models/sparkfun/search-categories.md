# SparkFun Electronics Catalog & Search Categories API: pricing, parameters and code examples

`sparkfun/search-categories` · data API · SparkFun Electronics Catalog & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sparkfun-electronics-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sparkfun%2Fsearch-categories#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Search SparkFun product categories by keyword query and pagination controls to retrieve category names, URLs, breadcrumb paths, and product counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sparkfun%2Fsearch-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sparkfun%2Fsearch-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sparkfun/search-categories", "query": "Arduino"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sparkfun/search-categories', {'query': 'Arduino'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sparkfun/search-categories", {
  "query": "Arduino"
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
	result, err := c.Run(ctx, "sparkfun/search-categories", sandbase.Params{
		"query": "Arduino",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sparkfun/search-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum categories per page (default 20, max 50).  |
| `query` | string | yes | Category name search term (e.g. Arduino, Sensors, Robotics).  |
| `continuation` | string |  | Opaque continuation token from a prior page.  |

## Details

The SparkFun Electronics Catalog & Search Categories API returns matching product taxonomy categories along with their URLs, breadcrumb paths, and product counts. It accepts an optional search query string to filter category names, along with pagination controls.

### Use cases

- Locate specific SparkFun product categories by name to map category identifiers.
- Display category-level product counts to see catalog distribution across hardware types.
- Extract canonical category paths and URLs for site navigation menus.
- Discover valid category filters before querying product-specific endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sparkfun/search-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Arduino"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque continuation token from a prior page. |
| `limit` | number | No | Maximum categories per page (default 20, max 50). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Category name search term (e.g. Arduino, Sensors, Robotics). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "items": [
    {
      "id": 1027,
      "name": "Arduino",
      "product_count": 126,
      "url": "https://www.sparkfun.com/development-boards/microcontrollers/arduino.html",
      "url_key": "arduino",
      "url_path": "development-boards/microcontrollers/arduino"
    }
  ],
  "page": 1,
  "query": "Arduino",
  "source_url": "https://www.sparkfun.com/graphql",
  "total_count": 5,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of category items returned in the current response page. |
| `items[].id` | The unique integer identifier for the SparkFun category. |
| `items[].name` | The display name of the product category. |
| `items[].product_count` | The total number of products assigned to this category. |
| `items[].url` | The absolute URL to the category page on SparkFun's website. |
| `items[].url_path` | The hierarchical URL slug showing the category breadcrumb path without the domain or file extension. |
| `page` | The current 1-based page number of the results. |
| `total_count` | The total number of categories matching the search query across all pages. |
| `total_pages` | The total number of pages available for the given query and page size limit. |

### Notes

- Pagination is controlled using the `page` (default 1) and `limit` (default 20, max 50) parameters, or via an opaque `continuation` token.
- If no `query` parameter is provided, the API returns top-level or default catalog categories.
- You can use category identifiers and names found here to refine product queries using [sparkfun/search-products](search-products.md).
- Data comes from SparkFun Electronics Catalog & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sparkfun/search-categories.json`](../../../catalog/models/sparkfun/search-categories.json) · Store page: https://www.sandbase.ai/model/sparkfun/search-categories
