# LEGO.com Deals API: pricing, parameters and code examples

`lego/deals` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Fdeals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find discounted LEGO sets (Black Friday, holiday or everyday sales) and gift-with-buy offers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fdeals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fdeals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/deals", {});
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
	result, err := c.Run(ctx, "lego/deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A lego.com theme or category URL; the locale segment sets locale unless locale is given.  |
| `page` | number |  | Page.  |
| `slug` | string |  | Listing path without locale; default /categories/sales-and-deals (the site's sale category). Pattern: ^/[a-z0-9][a-z0-9/_-]*$.  |
| `sort` | string |  | Sort id as the site lists it in sort_options (KEY_DIRECTION).  |
| `query` | string |  | Keyword search; keeps the reduced items among the results. Omit to read a listing.  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `per_page` | number |  | Search page size; listings use the site's fixed size.  |
| `discounted_only` | boolean |  | Keep only rows whose price is below the list price.  |

## Details

Returns current discounted products and gift-with-purchase offers from LEGO.com sale listings, category pages, or keyword searches. Requests accept an optional storefront locale, category slug, direct page URL, or search query alongside pagination controls. By default, it queries the main sales and deals category.

### Use cases

- Monitor active sales and clearance discounts across LEGO product lines.
- Track gift-with-purchase promotions running alongside store listings.
- Filter discounted sets within a specific theme or category path.
- Search for discounted products matching specific keywords or franchise names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `discounted_only` | boolean | No | Keep only rows whose price is below the list price. |
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `page` | number | No | Page. |
| `per_page` | number | No | Search page size; listings use the site's fixed size. |
| `query` | string | No | Keyword search; keeps the reduced items among the results. Omit to read a listing. |
| `slug` | string | No | Listing path without locale; default /categories/sales-and-deals (the site's sale category). Pattern: ^/[a-z0-9][a-z0-9/_-]*$. |
| `sort` | string | No | Sort id as the site lists it in sort_options (KEY_DIRECTION). |
| `url` | string | No | A lego.com theme or category URL; the locale segment sets locale unless locale is given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 22,
  "deals": [
    {
      "availability": "E_AVAILABLE",
      "availability_text": "Available now",
      "badges": [
        "Exclusives"
      ],
      "brand": "LEGO",
      "deal_end": null,
      "deal_start": null,
      "discounted": true,
      "image": "https://www.lego.com/cdn/cs/set/assets/blt6cc18cd0dcc98749/40743_Prod.png",
      "in_stock": true,
      "list_price": {
        "amount": 39.99,
        "currency": "USD",
        "display": "$39.99"
      },
      "on_sale": true,
      "price": {
        "amount": 19.99,
        "currency": "USD",
        "display": "$19.99"
      },
      "rating": 4.3,
      "savings_amount": {
        "amount": 20,
        "currency": "USD",
        "display": null
      },
      "savings_percent": 50,
      "sku": "6473958",
      "source_id": "40743",
      "theme": "Other",
      "title": "Christmas Table Decoration",
      "url": "https://www.lego.com/en-us/product/christmas-table-decoration-40743"
    }
  ],
  "discounted_only": true,
  "locale": "en-US",
  "next_page": 2,
  "observed_at_ms": 1798474332730,
  "offers": [],
  "page": 1,
  "query": null,
  "redirect_url": null,
  "scanned": 22,
  "slug": "/categories/sales-and-deals",
  "source": "listing",
  "title": "LEGO® Sale",
  "total_pages": 6,
  "total_products": 121,
  "url": "https://www.lego.com/en-us/categories/sales-and-deals"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deals[].source_id` | The LEGO set or item number. |
| `deals[].title` | The display name of the product. |
| `deals[].price.amount` | The current selling price as a numeric value. |
| `deals[].list_price.amount` | The regular, non-discounted catalog price as a numeric value. |
| `deals[].savings_percent` | The discount percentage relative to the list price. |
| `deals[].availability` | The inventory status code, such as 'E_AVAILABLE'. |
| `deals[].badges[]` | Marketing and promotional tags applied to the item, such as 'Exclusives' or 'Retiring soon'. |
| `total_pages` | The total number of available pagination pages for the query or category. |
| `total_products` | The total number of matching items found across all pages. |

### Notes

- The `locale` parameter must match the `^[a-zA-Z]{2}-[a-zA-Z]{2}$` format (e.g., `en-US` or `en-GB`) to set the storefront regional pricing and currency.
- Pagination is handled via the `page` parameter; when the `deals` array is empty, no discounted items were found on that page.
- For details on promotion windows and promotional bundles for a single specific set, see [lego/product-offers](product-offers.md).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/deals.json`](../../../catalog/models/lego/deals.json) · Store page: https://www.sandbase.ai/model/lego/deals
