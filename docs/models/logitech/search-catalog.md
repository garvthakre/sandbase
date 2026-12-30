# Logitech Hardware Catalog Search Catalog API: pricing, parameters and code examples

`logitech/search-catalog` · data API · Logitech Hardware Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/logitech-hardware-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=logitech%2Fsearch-catalog#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Logitech product slugs and canonical URLs across the full hardware catalog.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=logitech%2Fsearch-catalog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=logitech%2Fsearch-catalog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "logitech/search-catalog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('logitech/search-catalog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("logitech/search-catalog", {});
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
	result, err := c.Run(ctx, "logitech/search-catalog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/logitech/search-catalog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum products to return (default 25).  |
| `query` | string |  | Optional keyword filter on product slug/URL (e.g. mx-master, brio, mechanical).  |

## Details

This API searches Logitech's catalog for product pages matching an optional search term. It returns product slugs, canonical store URLs, and sitemap modification dates. You can optionally filter results using a keyword string and constrain result counts with a limit parameter.

### Use cases

- Discovering product slugs to use with specific hardware lookup endpoints.
- Finding canonical store URLs for specific models such as MX Master or Brio.
- Auditing newly updated or published hardware items using sitemap modification dates.
- Building an index of available Logitech hardware for internal product databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/logitech/search-catalog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum products to return (default 25). |
| `query` | string | No | Optional keyword filter on product slug/URL (e.g. mx-master, brio, mechanical). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "matched": 502,
  "products": [
    {
      "lastmod": "2026-12-28",
      "slug": "alto-keys-k98m",
      "url": "https://www.logitech.com/en-us/shop/p/alto-keys-k98m"
    }
  ],
  "returned": 25,
  "total": 502,
  "url": "https://www.logitech.com/en-us/sitemap.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matched` | Total count of product records that matched the filter criteria. |
| `returned` | Number of product items returned in the current response array. |
| `total` | Total count of indexed products across the entire catalog. |
| `url` | The sitemap URL parsed to retrieve product listings. |
| `products[]` | Array of product objects matching the query. |
| `products[].lastmod` | Date the product page entry was last updated, in YYYY-MM-DD format. |
| `products[].slug` | URL slug identifying the product. |
| `products[].url` | Full canonical URL to the product shop page. |

### Notes

- If no `limit` is provided, the API defaults to returning 25 products.
- The `query` parameter performs a substring match against product slugs and URLs.
- Pass values from `products[].slug` into [logitech/get-product](get-product.md) to retrieve full product details.
- Data comes from Logitech Hardware Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/logitech/search-catalog.json`](../../../catalog/models/logitech/search-catalog.json) · Store page: https://www.sandbase.ai/model/logitech/search-catalog
