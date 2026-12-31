# LEGO.com Store Availability API: pricing, parameters and code examples

`lego/find-stores` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Ffind-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check in-store availability of a product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Ffind-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Ffind-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/find-stores", "location": "10001", "sku": "6588716"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/find-stores', {'location': '10001', 'sku': '6588716'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/find-stores", {
  "location": "10001",
  "sku": "6588716"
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
	result, err := c.Run(ctx, "lego/find-stores", sandbase.Params{
		"location": "10001",
		"sku": "6588716",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/find-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string | yes | Variant SKU for the locale, e.g. 6175771 (en-US Millennium Falcon). Pattern: ^[0-9]{4,12}$.  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `location` | string | yes | Postal code or free-text place, e.g. 10001 or Chicago, IL.  |

## Details

The LEGO.com Find Stores API returns nearby physical LEGO stores and their stock levels for a specific product variant based on a location query. It requires a postal code or place name, a variant SKU, and an optional storefront locale.

### Use cases

- Checking real-time local store stock before visiting a physical retail location.
- Displaying nearby stores with in-stock status on a product page.
- Finding store contact details, addresses, and operating hours for a specific postal code.
- Filtering regional stores that have inventory for high-demand product sets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/find-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location": "10001", "sku": "6588716"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `location` | string | Yes | Postal code or free-text place, e.g. 10001 or Chicago, IL. |
| `sku` | string | Yes | Variant SKU for the locale, e.g. 6175771 (en-US Millennium Falcon). Pattern: ^[0-9]{4,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "in_stock_count": 0,
  "locale": "en-US",
  "location": "10001",
  "observed_at_ms": 1798474332316,
  "sku": "6588716",
  "stores": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of physical store locations returned for the query. |
| `in_stock_count` | Number of returned stores that currently have the requested SKU in stock. |
| `locale` | Storefront locale used to evaluate inventory and regional SKUs, formatted as language-REGION (e.g., en-US). |
| `location` | The searched postal code or city and state string. |
| `observed_at_ms` | Timestamp of when the availability check was performed, in milliseconds since the Unix epoch. |
| `sku` | The variant SKU identifier checked for availability. |
| `stores` | List of nearby store objects containing address, distance, operating hours, and stock availability. |

### Notes

- The sku parameter expects a variant SKU (variants[].sku) obtained from [lego/product](product.md) or [lego/search](search.md), not the general LEGO set number.
- The location field accepts standard postal codes (e.g., 10001) or free-text city and region descriptions (e.g., Chicago, IL).
- When no physical locations carry the item or exist near the query location, stores returns an empty array with count and in_stock_count set to 0.
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/find-stores.json`](../../../catalog/models/lego/find-stores.json) · Store page: https://www.sandbase.ai/model/lego/find-stores
