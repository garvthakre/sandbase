# Action Weekly Deals API: pricing, parameters and code examples

`action/weekly-deals` · data API · Action · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/action.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=action%2Fweekly-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Listing what is on offer at Action this week in a country.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=action%2Fweekly-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=action%2Fweekly-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "action/weekly-deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('action/weekly-deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("action/weekly-deals", {});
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
	result, err := c.Run(ctx, "action/weekly-deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/action/weekly-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass the previous `next_page`.  |
| `country` | string |  | Action market as the storefront's locale path prefix (language-country): nl-nl, nl-be, fr-be, de-de, de-at, de-ch, fr-ch, it-ch, fr-fr, fr-lu, it-it, es-es, pt-pt, pl-pl, cs-cz, sk-sk, sl-si, hr-hr, ro-ro. Defaults to…  |

## Details

Returns active weekly deals and promotional products from a specified regional Action storefront. The endpoint accepts a storefront locale code and a page number. It outputs a paginated list of discounted products with current and original prices, promotion validity dates, and item metadata.

### Use cases

- Tracking weekly retail promotions and discounts across European Action markets.
- Aggregating weekly promotional flyers and catalog offers into price comparison tools.
- Monitoring the start and end dates of weekly retail campaigns by country.
- Collecting discounted product IDs to fetch detailed item specifications using action/product.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/action/weekly-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Action market as the storefront's locale path prefix (language-country): nl-nl, nl-be, fr-be, de-de, de-at, de-ch, fr-ch, it-ch, fr-fr, fr-lu, it-it, es-es, pt-pt, pl-pl, cs-cz, sk-sk, sl-si, hr-hr, ro-ro. Defaults to nl-nl (Netherlands). |
| `page` | number | No | 1-based page; pass the previous `next_page`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 23,
  "country": "NL",
  "currency": "EUR",
  "items": [
    {
      "available_in_stores": true,
      "brand": "LSC Smart Connect",
      "discount": null,
      "image": "https://asset.action.com/image/upload/3225776_8712879170242-111_01_tslizd",
      "images": [
        "https://asset.action.com/image/upload/3225776_8712879170242-111_01_tslizd"
      ],
      "is_deal": true,
      "is_new": false,
      "labels": [
        {
          "code": "IS_DEAL",
          "text": "Weekactie"
        }
      ],
      "name": "LSC Smart Connect lichtslinger voor buiten",
      "original_price": 19.95,
      "price": 14.95,
      "product_id": "3225776",
      "promotion": {
        "label": "Weekactie",
        "validity": "23-12 t/m 29-12"
      },
      "rating": {
        "average": 1,
        "count": 1
      },
      "stock_level": null,
      "subtitle": "13 meter",
      "unit_price": "€ 14,95/st",
      "url": "https://www.action.com/nl-nl/p/3225776/lsc-smart-connect-lichtslinger-voor-buiten/"
    }
  ],
  "language": "nl",
  "market": "nl-nl",
  "next_page": 2,
  "observed_at_ms": 1798474258240,
  "page": 1,
  "page_size": 23,
  "pages": 7,
  "total": 152
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].product_id` | Unique product identifier string assigned by Action. |
| `items[].name` | Display title of the promotional product. |
| `items[].price` | Current promotional sale price in the local currency. |
| `items[].original_price` | Standard selling price prior to the applied promotional discount. |
| `items[].promotion.validity` | Local text representation of the active date range for the promotion. |
| `items[].promotion.label` | Name of the promotional campaign category, such as Weekactie. |
| `items[].available_in_stores` | Boolean flag indicating if the product is in stock at physical storefronts. |
| `currency` | Three-letter ISO currency code used for all pricing fields in the response. |
| `page` | Current 1-based pagination page number. |
| `next_page` | Next 1-based page number to request, or null when on the final page. |

### Notes

- The `country` parameter requires a hyphenated language-and-country locale code (such as `nl-nl`, `de-de`, or `fr-fr`) and defaults to `nl-nl` if omitted.
- Pagination is handled via 1-based numbering; pass the value from `next_page` into the `page` parameter to fetch the next set of products.
- Detailed product information and full specifications can be retrieved by passing `items[].product_id` to [action/product](product.md).
- Data comes from Action and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/action/weekly-deals.json`](../../../catalog/models/action/weekly-deals.json) · Store page: https://www.sandbase.ai/model/action/weekly-deals
