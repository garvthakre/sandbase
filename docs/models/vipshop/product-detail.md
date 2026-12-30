# Vipshop Product Details API: pricing, parameters and code examples

`vipshop/product-detail` · data API · Vipshop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vipshop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vipshop%2Fproduct-detail#inspect)

**Price:** $0.042857 per call · **Modes:** sync

Retrieve detailed product specifications, catalog attributes, and listing metadata from Vipshop using a unique product ID.

## Pricing

- **$0.042857 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vipshop%2Fproduct-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vipshop%2Fproduct-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vipshop/product-detail", "productId": "6919806548436862541"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vipshop/product-detail', {'productId': '6919806548436862541'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vipshop/product-detail", {
  "productId": "6919806548436862541"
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
	result, err := c.Run(ctx, "vipshop/product-detail", sandbase.Params{
		"productId": "6919806548436862541",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vipshop/product-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `productId` | string | yes | Product ID.  |

## Details

This endpoint returns comprehensive product details for an individual item listed on Vipshop. Requests require a valid product ID provided as a string in the request body. The response contains item descriptions, attributes, and catalog data.

### Use cases

- Monitor catalog and attribute changes for specific Vipshop items over time.
- Extract item specifications for competitive retail benchmarking and product research.
- Verify item listing status and metadata within internal inventory systems.
- Sync external product catalogs with Vipshop product descriptions and details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vipshop/product-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"productId": "6919806548436862541"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `productId` | string | Yes | Product ID. |

### Notes

- Each request accepts exactly one product ID.
- The productId field must be formatted as a string.
- Requests for inactive or nonexistent product IDs return an empty result or error.

### Pricing

$0.042857 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vipshop/product-detail.json`](../../../catalog/models/vipshop/product-detail.json) · Store page: https://www.sandbase.ai/model/vipshop/product-detail
