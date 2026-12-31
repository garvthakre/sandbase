# Printify POD Product & Blank Brands API: pricing, parameters and code examples

`printify/list-brands` · data API · Printify POD Product & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printify-pod-product.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printify%2Flist-brands#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

List Printify blank product brands with names, IDs, slugs, and catalog URLs. Filter results by brand name substring and set record limits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printify%2Flist-brands#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printify%2Flist-brands#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printify/list-brands"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printify/list-brands', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printify/list-brands", {});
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
	result, err := c.Run(ctx, "printify/list-brands", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printify/list-brands` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum brands to return (default 50).  |
| `query` | string |  | Optional brand name or slug substring filter.  |

## Details

This API returns a list of apparel and merchandise blank product brands available on Printify, along with their IDs, names, slugs, and catalog URLs. Requests accept an optional substring filter to search by brand name or slug, as well as an optional limit parameter to cap the number of results.

### Use cases

- Look up Printify brand IDs and slugs to use when filtering product blueprints.
- Populate brand filter dropdowns in custom print-on-demand storefronts.
- Search for specific apparel manufacturers by name substring to verify availability.
- Generate direct links to brand-specific catalog pages on Printify.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printify/list-brands" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum brands to return (default 50). |
| `query` | string | No | Optional brand name or slug substring filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brands": [
    {
      "id": 203,
      "name": "47 Brand",
      "slug": "47-brand",
      "url": "https://printify.com/app/brand/203/47-brand"
    }
  ],
  "matched": 116,
  "returned": 50,
  "total": 116,
  "url": "https://printify.com/sitemaps/sitemap/sitemap-brands.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `brands[]` | List of brand records returned for the request. |
| `brands[].id` | Unique integer identifier for the brand. |
| `brands[].name` | Display name of the apparel or merchandise brand. |
| `brands[].slug` | URL-safe text slug for the brand. |
| `brands[].url` | Full web URL to the brand catalog page on Printify. |
| `matched` | Total number of brands matching the query filter. |
| `returned` | Count of brand objects included in the current response. |
| `total` | Total number of brands available across the entire catalog. |
| `url` | Source URL representing the brand index location. |

### Notes

- The default limit is 50 brands if the limit parameter is omitted.
- The query parameter accepts a substring that matches against both the brand name and slug.
- To find blank products associated with these brands, use [printify/search-blueprints](search-blueprints.md).
- Data comes from Printify POD Product & and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printify/list-brands.json`](../../../catalog/models/printify/list-brands.json) · Store page: https://www.sandbase.ai/model/printify/list-brands
