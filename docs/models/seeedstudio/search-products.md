# Seeed Studio IoT & Search Products API: pricing, parameters and code examples

`seeedstudio/search-products` · data API · Seeed Studio IoT & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/seeed-studio-iot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=seeedstudio%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding XIAO boards, Grove sensors, reComputer Jetson edge-AI devices, LoRaWAN gateways, or IoT modules on seeedstudio.com.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=seeedstudio%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=seeedstudio%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "seeedstudio/search-products", "query": "Grove"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('seeedstudio/search-products', {'query': 'Grove'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("seeedstudio/search-products", {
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
	result, err := c.Run(ctx, "seeedstudio/search-products", sandbase.Params{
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

Same call via the path form: `POST /v1/api/seeedstudio/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Number of products per page (default 10).  |
| `query` | string | yes | Search keyword (e.g. xiao, grove, recomputer, lorawan).  |

## Details

Search the Seeed Studio hardware catalog by keyword with pagination.

### When to use

Finding XIAO boards, Grove sensors, reComputer Jetson edge-AI devices, LoRaWAN gateways, or IoT modules on seeedstudio.com.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/seeedstudio/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Grove"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Number of products per page (default 10). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Search keyword (e.g. xiao, grove, recomputer, lorawan). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "items": [
    {
      "currency": "USD",
      "discount_percent": 0,
      "id": 5201,
      "image_url": "https://media-cdn.seeedstudio.com/media/catalog/product/cache/3c8dc04adc013727df754ae35f0aa343/2/-/2-102010448-seeed-studio-xiao-nrf52840-45font-logo.jpg",
      "in_stock": true,
      "name": "Seeed Studio XIAO nRF52840 (XIAO BLE)",
      "price": 9.9,
      "regular_price": 9.9,
      "sku": "102010448",
      "stock_status": "IN_STOCK",
      "url": "https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html",
      "url_key": "Seeed-XIAO-BLE-nRF52840-p-5201"
    }
  ],
  "page": 1,
  "query": "xiao",
  "source_url": "https://www.seeedstudio.com/graphql",
  "total_count": 210,
  "total_pages": 42
}
```

### Notes

- Data comes from Seeed Studio IoT & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/seeedstudio/search-products.json`](../../../catalog/models/seeedstudio/search-products.json) · Store page: https://www.sandbase.ai/model/seeedstudio/search-products
