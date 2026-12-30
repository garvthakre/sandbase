# LEGO.com Product Offers API: pricing, parameters and code examples

`lego/product-offers` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Fproduct-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check whether a specific set is on sale, until when, and which gifts come with it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fproduct-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fproduct-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/product-offers", "slug": "millennium-falcon-75375"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/product-offers', {'slug': 'millennium-falcon-75375'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/product-offers", {
  "slug": "millennium-falcon-75375"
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
	result, err := c.Run(ctx, "lego/product-offers", sandbase.Params{
		"slug": "millennium-falcon-75375",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/product-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A lego.com product URL (/<locale>/product/<slug>); its locale segment sets locale unless locale is given.  |
| `slug` | string |  | Product slug, e.g. millennium-falcon-75192. Pattern: ^[a-z0-9][a-z0-9-]*$.  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `product_code` | string |  | LEGO set number, e.g. 75192; resolved to a slug through search (one extra request). Pattern: ^[0-9]{3,10}$.  |

## Details

This API retrieves pricing, promotional offers, campaign discounts, and gift-with-purchase qualifications for a single LEGO set. It accepts a product slug, a set number, or a full LEGO.com product URL, along with an optional regional storefront locale.

### Use cases

- Monitor whether a specific LEGO set is discounted or on sale in a chosen region.
- Check the active promotional end dates for time-limited set discounts.
- Verify real-time stock status and inventory availability for a particular set.
- Track gift-with-purchase promotions and qualifying offers tied to a specific product.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/product-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "millennium-falcon-75375"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `product_code` | string | No | LEGO set number, e.g. 75192; resolved to a slug through search (one extra request). Pattern: ^[0-9]{3,10}$. |
| `slug` | string | No | Product slug, e.g. millennium-falcon-75192. Pattern: ^[a-z0-9][a-z0-9-]*$. |
| `url` | string | No | A lego.com product URL (/<locale>/product/<slug>); its locale segment sets locale unless locale is given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "LEGO",
  "campaigns": [],
  "deals": [
    {
      "availability": "E_AVAILABLE",
      "availability_text": "Available now",
      "badges": [],
      "brand": "LEGO",
      "deal_end": null,
      "deal_start": null,
      "discounted": false,
      "image": "https://www.lego.com/cdn/cs/set/assets/bltea91c53f2609bfa5/75375.png",
      "in_stock": true,
      "list_price": {
        "amount": 84.99,
        "currency": "USD",
        "display": "$84.99"
      },
      "on_sale": false,
      "price": {
        "amount": 84.99,
        "currency": "USD",
        "display": "$84.99"
      },
      "rating": 4.6,
      "savings_amount": null,
      "savings_percent": null,
      "sku": "6470424",
      "source_id": "75375",
      "theme": "Star Wars™",
      "title": "Millennium Falcon™",
      "url": "https://www.lego.com/en-us/product/millennium-falcon-75375"
    }
  ],
  "discounted": false,
  "image": "https://www.lego.com/cdn/cs/set/assets/bltea91c53f2609bfa5/75375.png",
  "locale": "en-US",
  "observed_at_ms": 1798477371459,
  "offers": [],
  "slug": "millennium-falcon-75375",
  "source_id": "75375",
  "theme": "Star Wars™",
  "title": "Millennium Falcon™",
  "url": "https://www.lego.com/en-us/product/millennium-falcon-75375"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deals[].availability` | Internal availability code representing product purchase status, such as 'E_AVAILABLE'. |
| `deals[].in_stock` | Boolean indicating whether the product variant is currently in stock. |
| `deals[].list_price.amount` | Original list price numeric amount before any discounts. |
| `deals[].price.amount` | Current selling price numeric amount for the variant. |
| `deals[].price.currency` | Three-letter ISO currency code for the listed prices, such as 'USD'. |
| `deals[].deal_end` | Timestamp or date marking the end of an active deal, or null if no discount applies. |
| `deals[].savings_percent` | Percentage discount applied to the list price, or null if full price. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the offer data was observed. |

### Notes

- You can identify the set by providing a `slug`, numeric `product_code` (e.g., 75192), or a full product `url`.
- The `locale` parameter must match the `language-REGION` pattern (such as `en-US` or `en-GB`) to control currency, price, and inventory regions.
- For general catalog details beyond offers and promotions, use [lego/product](product.md), or discover site-wide discounts using [lego/deals](deals.md).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/product-offers.json`](../../../catalog/models/lego/product-offers.json) · Store page: https://www.sandbase.ai/model/lego/product-offers
