# Mercado Libre Argentina Get Site Overview API: pricing, parameters and code examples

`mercadolibre-com-ar/get-site-overview` · data API · Mercado Libre Argentina · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercado-libre-argentina.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mercadolibre-com-ar%2Fget-site-overview#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Discovering Mercado Libre Argentina root category IDs, currencies, and accepted payment methods.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mercadolibre-com-ar%2Fget-site-overview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mercadolibre-com-ar%2Fget-site-overview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mercadolibre-com-ar/get-site-overview"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mercadolibre-com-ar/get-site-overview', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mercadolibre-com-ar/get-site-overview", {});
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
	result, err := c.Run(ctx, "mercadolibre-com-ar/get-site-overview", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mercadolibre-com-ar/get-site-overview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `include_payment_methods` | boolean |  | Whether to fetch payment methods alongside site metadata (default true).  |

## Details

The Mercado Libre Argentina Get Site Overview endpoint returns high-level site metadata including root category lists, supported currencies, channels, and accepted payment methods for the Argentina marketplace (MLA). It requires no path or query parameters, but accepts an optional boolean to include or exclude payment method details.

### Use cases

- Discovering top-level category IDs to initiate category-tree traversal or product cataloging.
- Checking supported currency codes and symbols for currency conversion or display formatting in Argentina.
- Listing active payment methods and debit/credit card types accepted on the platform.
- Verifying available site channels such as marketplace and Mercado Shops.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mercadolibre-com-ar/get-site-overview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_payment_methods` | boolean | No | Whether to fetch payment methods alongside site metadata (default true). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "id": "MLA5725",
      "name": "Accesorios para Vehículos"
    }
  ],
  "categories_count": 32,
  "channels": [
    "marketplace"
  ],
  "country_id": "AR",
  "currencies": [
    {
      "id": "ARS",
      "symbol": "$"
    }
  ],
  "default_currency_id": "ARS",
  "name": "Argentina",
  "payment_methods": [
    {
      "id": "consumer_credits",
      "name": "Mercado Crédito",
      "payment_type_id": "digital_currency"
    }
  ],
  "payment_methods_count": 20,
  "site_id": "MLA",
  "url": "https://api.mercadolibre.com/sites/MLA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `site_id` | The unique site identifier for the marketplace instance, such as 'MLA' for Argentina. |
| `categories[].id` | The unique identifier for a root category, used to query subcategories. |
| `categories[].name` | The display name of the root product category. |
| `categories_count` | The total integer count of root product categories available on the site. |
| `channels[]` | Sales channel identifiers supported by the site, such as 'marketplace' or 'mshops'. |
| `currencies[].id` | The standard ISO-style currency code, such as 'ARS' or 'USD'. |
| `default_currency_id` | The primary currency code used for listings and transactions on the site. |
| `payment_methods[].id` | The unique identifier for an accepted payment method, such as 'consumer_credits' or 'maestro'. |
| `payment_methods[].payment_type_id` | The classification of the payment method, such as 'debit_card' or 'digital_currency'. |
| `payment_methods_count` | The total integer count of available payment methods returned. |

### Notes

- Set 'include_payment_methods' to false in the request body to omit payment method listings and reduce payload size.
- Use category IDs retrieved from 'categories[].id' with the [mercadolibre-com-ar/get-category](get-category.md) endpoint to inspect specific category trees and subcategories.
- The endpoint returns fixed site-level configuration data and does not use pagination.
- Data comes from Mercado Libre Argentina and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mercadolibre-com-ar/get-site-overview.json`](../../../catalog/models/mercadolibre-com-ar/get-site-overview.json) · Store page: https://www.sandbase.ai/model/mercadolibre-com-ar/get-site-overview
