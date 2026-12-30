# Seeed Studio IoT & Get Category Products API: pricing, parameters and code examples

`seeedstudio/get-category-products` · data API · Seeed Studio IoT & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seeed-studio-iot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seeedstudio%2Fget-category-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing all Grove sensors (2421), XIAO boards (2428), or other products in a known Seeed Studio category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seeedstudio%2Fget-category-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seeedstudio%2Fget-category-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seeedstudio/get-category-products", "category_id": "2421"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seeedstudio/get-category-products', {'category_id': '2421'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seeedstudio/get-category-products", {
  "category_id": "2421"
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
	result, err := c.Run(ctx, "seeedstudio/get-category-products", sandbase.Params{
		"category_id": "2421",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/seeedstudio/get-category-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Number of products per page (default 10).  |
| `category_id` | string | yes | Numeric Seeed Studio category ID (e.g. 2421 for Grove, 2428 for Seeed Studio XIAO).  |

## Details

Browse products in a Seeed Studio hardware category by category_id with pagination.

### When to use

Listing all Grove sensors (2421), XIAO boards (2428), or other products in a known Seeed Studio category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seeedstudio/get-category-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_id": "2421"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | Yes | Numeric Seeed Studio category ID (e.g. 2421 for Grove, 2428 for Seeed Studio XIAO). |
| `limit` | number | No | Number of products per page (default 10). |
| `page` | number | No | 1-based page number (default 1). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_id": "2421",
  "count": 5,
  "items": [
    {
      "currency": "USD",
      "discount_percent": 0,
      "id": 4769,
      "image_url": "https://media-cdn.seeedstudio.com/media/catalog/product/example.jpg",
      "in_stock": true,
      "name": "Grove - Vision AI Module",
      "price": 25.99,
      "regular_price": 25.99,
      "sku": "101020932",
      "stock_status": "IN_STOCK",
      "url": "https://www.seeedstudio.com/Grove-Vision-AI-Module-p-5457.html",
      "url_key": "Grove-Vision-AI-Module-p-5457"
    }
  ],
  "page": 1,
  "source_url": "https://www.seeedstudio.com/graphql",
  "total_count": 305,
  "total_pages": 61
}
```

### Notes

- Data comes from Seeed Studio IoT & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seeedstudio/get-category-products.json`](../../../catalog/models/seeedstudio/get-category-products.json) · Store page: https://www.sandbase.ai/model/seeedstudio/get-category-products
