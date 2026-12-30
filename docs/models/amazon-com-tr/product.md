# Amazon Turkey Product API: pricing, parameters and code examples

`amazon-com-tr/product` · data API · Amazon Turkey · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-turkey.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-tr%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Exact-ASIN Turkish price, seller and availability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-tr/product", "asin": "B0CS6DXTJ2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-tr/product', {'asin': 'B0CS6DXTJ2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-tr/product", {
  "asin": "B0CS6DXTJ2"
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
	result, err := c.Run(ctx, "amazon-com-tr/product", sandbase.Params{
		"asin": "B0CS6DXTJ2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-tr/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An amazon.com.tr product URL (/dp/{asin}, /gp/product/{asin}, /gp/aw/d/{asin}); alternative to asin.  |
| `asin` | string |  | 10-character ASIN, e.g. B0CS6DXTJ2. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

This API returns product details for a single listing on Amazon Turkey (amazon.com.tr), including Turkish Lira pricing, availability, seller data, customer ratings, image URLs, and category breadcrumbs. Requests require either a 10-character ASIN or a direct Amazon Turkey product URL.

### Use cases

- Track current Turkish Lira prices and stock availability for specific ASINs.
- Identify the active Buy Box seller name and seller ID on amazon.com.tr listings.
- Extract product titles, gallery images, and feature bullet points to populate e-commerce catalogs.
- Monitor customer rating averages and total review counts over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-tr/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B0CS6DXTJ2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | 10-character ASIN, e.g. B0CS6DXTJ2. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | An amazon.com.tr product URL (/dp/{asin}, /gp/product/{asin}, /gp/aw/d/{asin}); alternative to asin. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B0CS6DXTJ2",
  "availability": "Stokta var",
  "brand_line": "Marka: FiiO",
  "brand_url": "https://www.amazon.com.tr/s/ref=bl_dp_s_web_12466496031?ie=UTF8&node=12466496031&field-brandtextbin=FiiO",
  "breadcrumbs": [
    {
      "name": "Elektronik",
      "node": "12466496031",
      "url": "https://www.amazon.com.tr/elektronik/b/ref=dp_bc_1?ie=UTF8&node=12466496031"
    }
  ],
  "country": "TR",
  "delivery_price_text": "ÜCRETSİZ",
  "delivery_text": "30 Aralık Çarşamba",
  "features": [
    "FIIO KA11, akıllı telefonlar, tabletler ve bilgisayarlarla bağlantı kurulabilen özel bir HiFi USB adaptörüdür. İç kısımda daha yüksek kaliteli bir dinleme de..."
  ],
  "images": [
    "https://m.media-amazon.com/images/I/41Z39R9t7-L._AC_SL1000_.jpg"
  ],
  "list_price": null,
  "observed_at_ms": 1798477262624,
  "price": {
    "amount": 3300,
    "currency": "TRY",
    "display": "3.300,00 TL"
  },
  "rating": 4.1,
  "rating_count": 884,
  "rating_count_text": "(884)",
  "rating_text": "5 yıldız üzerinden 4,1",
  "savings_text": null,
  "seller": {
    "id": "A3OXSOOYKI15IW",
    "name": "Hesaudio Elektronik",
    "url": "https://www.amazon.com.tr/sp?seller=A3OXSOOYKI15IW"
  },
  "ships_from": null,
  "sold_by": "Hesaudio Elektronik",
  "title": "FIIO KA11 Ultra Kompakt Kulaklık Amplifikatörlü Taşınabilir DAC/Tip C)",
  "url": "https://www.amazon.com.tr/dp/B0CS6DXTJ2"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price.amount` | Current selling price as a numeric value in Turkish Lira (TRY). |
| `price.display` | Formatted price string as shown on the Turkish storefront, including currency notation. |
| `availability` | Stock status text as displayed on the product page, such as 'Stokta var'. |
| `seller.id` | Alphanumeric identifier for the merchant currently winning the Buy Box. |
| `seller.name` | Display name of the merchant selling the item. |
| `rating` | Average customer rating score expressed out of 5 stars. |
| `rating_count` | Total count of customer ratings submitted for the product. |
| `breadcrumbs[].node` | Browse node category ID associated with each hierarchical category step. |
| `features[]` | List of text bullet points detailing product features and specifications. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the page details were recorded. |

### Notes

- You can query by either a 10-character alphanumeric `asin` or a full amazon.com.tr product `url`.
- Delivery estimation strings reflect standard localized delivery messaging and can vary depending on regional routing.
- To view structured technical tables beyond bullet points, query [amazon-com-tr/specifications](specifications.md).
- To fetch complete seller profiles and ratings using `seller.id`, use [amazon-com-tr/seller](seller.md).
- Data comes from Amazon Turkey and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-tr/product.json`](../../../catalog/models/amazon-com-tr/product.json) · Store page: https://www.sandbase.ai/model/amazon-com-tr/product
