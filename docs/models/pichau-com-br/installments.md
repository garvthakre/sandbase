# Pichau Installments API: pricing, parameters and code examples

`pichau-com-br/installments` · data API · Pichau · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pichau.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pichau-com-br%2Finstallments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search/category/product, to show how a product can be paid in installments and the per-plan discounts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Finstallments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Finstallments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pichau-com-br/installments", "price": 6352.93, "product_id": 62393}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pichau-com-br/installments', {'price': 6352.93, 'product_id': 62393})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pichau-com-br/installments", {
  "price": 6352.93,
  "product_id": 62393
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
	result, err := c.Run(ctx, "pichau-com-br/installments", sandbase.Params{
		"price": 6352.93,
		"product_id": 62393,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pichau-com-br/installments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `price` | number | yes | Card price in BRL (price.final of the product), e.g. 6352.93.  |
| `product_id` | number | yes | Magento product id, e.g. 62393.  |

## Details

The Pichau Installments API retrieves credit card installment plans for a specific product on Pichau. It accepts a product ID along with its card price and returns a breakdown of available payment plans, including installment counts, installment values, discounts, and formatted storefront labels.

### Use cases

- Displaying available installment payment options and discounts on an e-commerce product page.
- Comparing interest-free installment thresholds against competitor electronics stores.
- Calculating the total discounted price for upfront or low-installment card payments.
- Tracking promotional changes in discount percentages across different installment tiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pichau-com-br/installments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"price": 6352.93, "product_id": 62393}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `price` | number | Yes | Card price in BRL (price.final of the product), e.g. 6352.93. |
| `product_id` | number | Yes | Magento product id, e.g. 62393. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "BRL",
  "observed_at_ms": 1798477354599,
  "plans": [
    {
      "discount_percent": 10,
      "discount_value": 635.29,
      "installment_value": 5717.64,
      "installments": 1,
      "label": "1x de R$5.717,64 (com 10% de desconto)",
      "subtotal": 5717.64
    }
  ],
  "price": 6352.93,
  "product_id": 62393
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter ISO currency code for all returned price values, such as BRL. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the installment calculation was fetched. |
| `price` | The card price passed into the query used to calculate installment amounts. |
| `product_id` | The numeric Magento product identifier that was queried. |
| `plans[].installments` | Total number of payment installments for the given plan. |
| `plans[].installment_value` | Monetary value to be paid per installment in BRL. |
| `plans[].subtotal` | Total cost of the product when paid using this installment plan in BRL. |
| `plans[].discount_percent` | Percentage discount applied to the product's base price for this installment count. |
| `plans[].discount_value` | Absolute monetary value subtracted as a discount in BRL. |
| `plans[].label` | Preformatted storefront text describing the installment structure and discount. |

### Notes

- The `price` parameter must match the product's card price (`price.final`), obtainable via the [pichau-com-br/product](product.md) API.
- Querying a `product_id` that does not exist or has no installment options returns a not_found error.
- You can retrieve product IDs through catalog endpoints like [pichau-com-br/search](search.md).
- Data comes from Pichau and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pichau-com-br/installments.json`](../../../catalog/models/pichau-com-br/installments.json) · Store page: https://www.sandbase.ai/model/pichau-com-br/installments
