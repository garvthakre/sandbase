# Supermicro eStore Product API: pricing, parameters and code examples

`store-supermicro/product` · data API · Supermicro eStore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supermicro-estore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=store-supermicro%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details and base price for a known SKU or store.supermicro.com/us_en/<product>.html URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=store-supermicro%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=store-supermicro%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "store-supermicro/product", "sku": "SYS-112H-TN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('store-supermicro/product', {'sku': 'SYS-112H-TN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("store-supermicro/product", {
  "sku": "SYS-112H-TN"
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
	result, err := c.Run(ctx, "store-supermicro/product", sandbase.Params{
		"sku": "SYS-112H-TN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/store-supermicro/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string |  | Supermicro part or system SKU, as the store shows it (e.g. SYS-112H-TN, AS -1115CS-TNR; AS- is read as AS -).  |
| `url` | string |  | A store.supermicro.com/us_en/<product>.html URL.  |

## Details

Returns product details, pricing, hardware specifications, and system configurations for a single Supermicro eStore item. It requires either a product SKU or a full store.supermicro.com product URL. For configurable systems, it provides base and maximum build prices alongside available configuration baselines.

### Use cases

- Look up base hardware specifications and motherboard models for a specific Supermicro system SKU.
- Monitor starting and maximum build prices for configurable server bundles.
- Retrieve product image URLs and summary descriptions for e-commerce catalog integration.
- Determine whether a system or replacement part is currently orderable on the eStore.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/store-supermicro/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "SYS-112H-TN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `sku` | string | No | Supermicro part or system SKU, as the store shows it (e.g. SYS-112H-TN, AS -1115CS-TNR; AS- is read as AS -). |
| `url` | string | No | A store.supermicro.com/us_en/<product>.html URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability_notice": null,
  "categories": [
    "Systems"
  ],
  "configurable": true,
  "configurations": [
    {
      "components": [],
      "config_num": 1,
      "description": [
        "8x 2.5\" NVMe/SATA/SAS (SAS controller require for SATA/SAS option)"
      ],
      "fixed": false,
      "name": null,
      "ship_description": null
    }
  ],
  "currency": "USD",
  "generation": "X14",
  "images": [
    "https://store.supermicro.com/us_en/pub/media/catalog/product/cache/74c1057f7991b4edb2bc7bdaa94de933/s/y/sys-112h-tnmainview.jpg"
  ],
  "key_features": [
    {
      "label": "Key Features/Applications",
      "value": "Virtualization, Financial, Scale Out All-Flash NVMe Storage, Cloud Computing, Data Center Enterprise Applications, AI Inference, CDN/vCDN/Cloud CDN"
    }
  ],
  "maximum_price": 505784.11,
  "motherboard": "X14SBH",
  "name": "Supermicro 1U Hyper SuperServer (SYS-112H-TN)",
  "node_count": 1,
  "observed_at_ms": 1798477581453,
  "orderable": true,
  "price": 9368.98,
  "price_is_starting_at": true,
  "product_type": "bundle",
  "region": "US",
  "regular_price": 9368.98,
  "sku": "SYS-112H-TN",
  "stock_status": null,
  "summary": "Configure Supermicro Hyper SYS-112H-TN, a 1U / 1 node rackmount server powered by Intel® Xeon® for virtualization, scale out all-flash NVMe storage, and AI i...",
  "url": "https://store.supermicro.com/us_en/x14-1u-hyper-sys-112h-tn.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sku` | The Supermicro product SKU as formatted on the store. |
| `price` | The standard or starting price of the item as a float in the indicated currency. |
| `maximum_price` | The highest possible price for a fully configured system build as a float in the indicated currency. |
| `price_is_starting_at` | Boolean flag indicating whether the price field represents a base configuration starting price. |
| `orderable` | Boolean flag indicating whether the item can currently be ordered. |
| `motherboard` | The specific motherboard model used in the server system, or null for non-system parts. |
| `generation` | The Supermicro server generation identifier, such as X14. |
| `key_features[].label` | The specification category name, such as CPU, Chassis, or Key Features/Applications. |
| `key_features[].value` | The specification details associated with the category label. |
| `configurations[].config_num` | An integer identifier for an available hardware layout configuration. |

### Notes

- Requests accept either sku or url; provide exact store SKUs (for example, 'SYS-112H-TN' or 'AS -1115CS-TNR' where 'AS-' contains a space).
- To retrieve component-level options for configurable systems, pass the SKU to [store-supermicro/configurator-options](configurator-options.md).
- To calculate exact pricing for a customized build with specific components, use [store-supermicro/price-configuration](price-configuration.md).
- Data comes from Supermicro eStore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/store-supermicro/product.json`](../../../catalog/models/store-supermicro/product.json) · Store page: https://www.sandbase.ai/model/store-supermicro/product
