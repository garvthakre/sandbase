# Prisjakt Sweden Store Details API: pricing, parameters and code examples

`prisjakt-nu/get-store` · data API · Prisjakt Sweden · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/prisjakt-sweden.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prisjakt-nu%2Fget-store#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Checking a retailer seen in get_product offers before buying.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fget-store#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prisjakt-nu%2Fget-store#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prisjakt-nu/get-store", "store_id": 113}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prisjakt-nu/get-store', {'store_id': 113})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prisjakt-nu/get-store", {
  "store_id": 113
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
	result, err := c.Run(ctx, "prisjakt-nu/get-store", sandbase.Params{
		"store_id": 113,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prisjakt-nu/get-store` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A prisjakt.nu store URL such as https://www.prisjakt.nu/butiksinfo.php?f=113  |
| `store_id` | number |  | Prisjakt store id (the `f` parameter of butiksinfo.php, `store.id` on offers).  |
| `reviews_page` | number |  | 1-based page of 10 store reviews.  |

## Details

The Prisjakt Sweden Get Store API retrieves detailed profile information, ratings, and customer reviews for retailers listed on Prisjakt Sweden. It requires either a numeric Prisjakt store ID or a full store profile URL, along with an optional page number for paginated reviews. The response includes company metadata, supported payment methods, aggregate rating breakdowns, and the latest customer feedback.

### Use cases

- Verify retailer legitimacy and company registration details before purchasing from offers found via [prisjakt-nu/get-product](get-product.md).
- Monitor customer sentiment and recent feedback trends for competitor retailers operating in Sweden.
- Evaluate available payment options, payment providers, and customer support channels for specific merchants.
- Track historical store awards and overall star ratings across Swedish e-commerce stores.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prisjakt-nu/get-store" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"store_id": 113}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `reviews_page` | number | No | 1-based page of 10 store reviews. |
| `store_id` | number | No | Prisjakt store id (the `f` parameter of butiksinfo.php, `store.id` on offers). |
| `url` | string | No | A prisjakt.nu store URL such as https://www.prisjakt.nu/butiksinfo.php?f=113 |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "awards": [
    {
      "id": "24-2017",
      "main_award": false,
      "name": "Årets onlinevaruhus",
      "year": 2017
    }
  ],
  "company_info_url": null,
  "company_name": "Webhallen Sverige AB",
  "company_number": "5565588224",
  "country": "SE",
  "country_code": "se",
  "country_name": "Sverige",
  "currency": "SEK",
  "featured": true,
  "has_more_reviews": true,
  "homepage_clickout_url": "https://www.prisjakt.nu/go-to-shop/113/home?client_id=1331",
  "logo": "https://pricespy-75b8.kxcdn.com/g/ftg_logos/sizes/176/3/113.png",
  "marketplace": false,
  "name": "Webhallen",
  "next_reviews_page": 2,
  "observed_at_ms": 1798477231963,
  "payment_options": [
    "CARD"
  ],
  "payment_providers": [
    "KLARNA"
  ],
  "rating": {
    "count": 32699,
    "count_total": 104477,
    "distribution": [
      {
        "count": 60,
        "percentage": 23.44,
        "score": 1
      }
    ],
    "score": 4.55
  },
  "reviews": [
    {
      "author_name": "max_melander",
      "author_review_count": 1,
      "created_at": "2026-12-28",
      "id": "i2755584",
      "like_score": 0,
      "purchase_date": null,
      "rating": 10,
      "rating_out_of_5": 5,
      "reply": null,
      "reply_date": null,
      "text": "Legendarisk härlig personal//Big up",
      "updated_at": null,
      "verified_purchase": false
    }
  ],
  "reviews_count": 10,
  "reviews_page": 1,
  "reviews_page_size": 10,
  "store_currency": "SEK",
  "store_id": 113,
  "support_onsite": false,
  "support_telephone": true,
  "unique_selling_points": [
    "Fri frakt över 500 kr"
  ],
  "url": "https://www.prisjakt.nu/butiksinfo.php?f=113"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company_name` | The legal registered business name of the retailer. |
| `company_number` | The Swedish corporate organization number (organisationsnummer) for the merchant. |
| `payment_providers[]` | Payment processing services accepted by the retailer, such as KLARNA or SWISH. |
| `rating.score` | The aggregate user rating score for the store on a scale from 1 to 5. |
| `rating.distribution[].percentage` | The percentage share of total reviews that correspond to a specific rating score. |
| `reviews[].rating_out_of_5` | The individual reviewer's store rating normalized to a scale of 1 to 5. |
| `reviews[].verified_purchase` | Boolean flag indicating whether Prisjakt confirmed the reviewer purchased from the store. |
| `next_reviews_page` | The 1-based index for the next page of reviews, or null if no further reviews exist. |
| `unique_selling_points[]` | Promotional highlights advertised by the store, such as return window length or free shipping thresholds. |

### Notes

- Stores can be queried either by passing the numeric `store_id` (matching `store.id` in [prisjakt-nu/get-product](get-product.md)) or the full `url` parameter.
- Reviews are returned in pages of 10 items sorted newest first; advance through pages using the `reviews_page` parameter when `has_more_reviews` is true.
- Optional attributes like `company_info_url`, `purchase_date`, or `reply` will return as null when not reported by the store or reviewer.
- Data comes from Prisjakt Sweden and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prisjakt-nu/get-store.json`](../../../catalog/models/prisjakt-nu/get-store.json) · Store page: https://www.sandbase.ai/model/prisjakt-nu/get-store
