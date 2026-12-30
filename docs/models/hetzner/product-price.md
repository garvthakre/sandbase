# Hetzner pricing Product Price API: pricing, parameters and code examples

`hetzner/product-price` · data API · Hetzner pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hetzner-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hetzner%2Fproduct-price#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price a product key returned by dedicated_servers, or any ROBOT_/CLOUD_ id seen on hetzner.com.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Fproduct-price#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hetzner%2Fproduct-price#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hetzner/product-price", "product_id": "ROBOT_1719+ROBOT_1266"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hetzner/product-price', {'product_id': 'ROBOT_1719+ROBOT_1266'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hetzner/product-price", {
  "product_id": "ROBOT_1719+ROBOT_1266"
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
	result, err := c.Run(ctx, "hetzner/product-price", sandbase.Params{
		"product_id": "ROBOT_1719+ROBOT_1266",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hetzner/product-price` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `product_id` | string | yes | One id or several joined with `+`, e.g. CLOUD_132 or ROBOT_1719+ROBOT_1266. Pattern: ^[A-Za-z]+_[0-9]+(\+[A-Za-z]+_[0-9]+)*$.  |

## Details

This API returns location-specific pricing for Hetzner infrastructure products, broken down by hourly, monthly, and setup costs in EUR and USD. It requires a product identifier such as a dedicated server (`ROBOT_`), cloud resource (`CLOUD_`), or hosting package (`KONSOLEH_`), with support for joining multiple IDs with `+` to calculate bundle totals. All returned rates are net amounts that exclude VAT.

### Use cases

- Look up the monthly or hourly cost for dedicated server IDs returned by the [hetzner/dedicated-servers](dedicated-servers.md) API.
- Calculate the combined setup and recurring cost of a server bundled with specific add-ons like extra IPv4 addresses.
- Compare hosting prices across different Hetzner datacenters such as Helsinki, Nuremberg, and Falkenstein.
- Retrieve raw net rates to calculate consumer pricing by pairing with [hetzner/tax-rates](tax-rates.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hetzner/product-price" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "ROBOT_1719+ROBOT_1266"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | Yes | One id or several joined with `+`, e.g. CLOUD_132 or ROBOT_1719+ROBOT_1266. Pattern: ^[A-Za-z]+_[0-9]+(\+[A-Za-z]+_[0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "components": [
    "ROBOT_1719"
  ],
  "count": 3,
  "locations": [
    {
      "active": true,
      "country_code": "fi",
      "datacenter": "HEL1",
      "hourly": {
        "EUR": 0.1586,
        "USD": 0.1907
      },
      "monthly": {
        "EUR": 99,
        "USD": 119
      },
      "setup": {
        "EUR": 49,
        "USD": 59
      }
    }
  ],
  "observed_at_ms": 1798477283925,
  "product_id": "ROBOT_1719+ROBOT_1266",
  "source_url": "https://website-price-api.hetzner.com/api/v1/products/ROBOT_1719%2BROBOT_1266",
  "vat_included": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The requested product identifier string, including any combined IDs joined by `+`. |
| `components[]` | List of individual product identifiers parsed from the request and included in the pricing calculation. |
| `count` | Total number of datacenter locations returned in the response. |
| `locations[].datacenter` | Identifier code for the datacenter facility, such as `HEL1`, `NBG1`, or `FSN1`. |
| `locations[].country_code` | Two-letter ISO country code where the datacenter is located. |
| `locations[].active` | Boolean flag indicating whether the product is currently available for purchase at this location. |
| `locations[].hourly` | Object containing the hourly cost net of VAT, broken down by currency (`EUR` and `USD`). |
| `locations[].monthly` | Object containing the recurring monthly cost net of VAT, broken down by currency (`EUR` and `USD`). |
| `locations[].setup` | Object containing the one-time setup fee net of VAT, broken down by currency (`EUR` and `USD`). |
| `vat_included` | Boolean flag indicating whether the returned price values include value-added tax. |

### Notes

- The `product_id` parameter accepts a single product key or multiple keys concatenated with a `+` symbol (for example, `ROBOT_1719+ROBOT_1266`).
- Product IDs must conform to the format `^[A-Za-z]+_[0-9]+(\+[A-Za-z]+_[0-9]+)*$`, covering prefixes like `ROBOT_`, `CLOUD_`, and `KONSOLEH_`.
- Prices exclude VAT (`vat_included` is false); you can apply local tax percentages using [hetzner/tax-rates](tax-rates.md).
- Data comes from Hetzner pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hetzner/product-price.json`](../../../catalog/models/hetzner/product-price.json) · Store page: https://www.sandbase.ai/model/hetzner/product-price
