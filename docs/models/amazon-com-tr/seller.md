# Amazon Turkey Seller API: pricing, parameters and code examples

`amazon-com-tr/seller` · data API · Amazon Turkey · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-turkey.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-tr%2Fseller#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who sells an ASIN: pass product.seller.id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fseller#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fseller#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-tr/seller", "seller_id": "A3OXSOOYKI15IW"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-tr/seller', {'seller_id': 'A3OXSOOYKI15IW'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-tr/seller", {
  "seller_id": "A3OXSOOYKI15IW"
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
	result, err := c.Run(ctx, "amazon-com-tr/seller", sandbase.Params{
		"seller_id": "A3OXSOOYKI15IW",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-tr/seller` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `seller_id` | string | yes | Amazon merchant id, e.g. A3OXSOOYKI15IW (from product.seller.id). Pattern: ^[A-Za-z0-9]{10,21}$.  |

## Details

This API retrieves public merchant profile data from Amazon Turkey (amazon.com.tr) using an Amazon merchant ID. It returns seller information including business display name, tax registration details, storefront links, and historical feedback ratings.

### Use cases

- Verify the legal business name and tax identification number of an Amazon Turkey seller.
- Monitor merchant performance trends across 30-day, 90-day, and 365-day review intervals.
- Inspect seller reputation metrics before ordering inventory or establishing marketplace partnerships.
- Look up seller profile details using merchant IDs found in catalog responses from the amazon-com-tr/product endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-tr/seller" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"seller_id": "A3OXSOOYKI15IW"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `seller_id` | string | Yes | Amazon merchant id, e.g. A3OXSOOYKI15IW (from product.seller.id). Pattern: ^[A-Za-z0-9]{10,21}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "about": "Hesaudio Elektronik, tüm müşterilerine en yüksek standartlarda hizmet sunma konusunda kararlıdır.",
  "country": "TR",
  "details": [
    {
      "name": "Vergi Kimlik Numarası",
      "value": "4620867377"
    }
  ],
  "name": "Hesaudio Elektronik",
  "observed_at_ms": 1798474054682,
  "positive_percent": 72,
  "rating": 4,
  "rating_count": 18,
  "ratings": [
    {
      "period": "30d",
      "rating": 3.7,
      "rating_count": 3
    }
  ],
  "seller_id": "A3OXSOOYKI15IW",
  "storefront_url": "https://www.amazon.com.tr/s?ie=UTF8&marketplaceID=A33AVAJ2PDY3EV&me=A3OXSOOYKI15IW",
  "summary_text": "4/5 yıldız Son 12 ay içinde %72 pozitif (18 derecelendirme)",
  "url": "https://www.amazon.com.tr/sp?seller=A3OXSOOYKI15IW"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Public display name of the seller or merchant. |
| `country` | Two-letter ISO country code associated with the seller's registration. |
| `details[].name` | Label for a business disclosure field, such as tax identification. |
| `details[].value` | Value corresponding to the named business disclosure field. |
| `positive_percent` | Percentage of positive feedback ratings received over the prior 12 months. |
| `rating` | Overall average seller rating on a 5-point scale. |
| `ratings[].period` | Evaluation window for the rating metrics, such as 30d, 90d, or 365d. |
| `ratings[].rating_count` | Total count of ratings received during the specified time period. |
| `storefront_url` | Direct URL to the merchant's catalog storefront on amazon.com.tr. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the seller profile was recorded. |

### Notes

- The seller_id parameter must be an alphanumeric string between 10 and 21 characters matching the pattern ^[A-Za-z0-9]{10,21}$.
- You can extract valid merchant IDs from the seller fields returned by [amazon-com-tr/product](product.md).
- The contents of details[] depend on the legal entity type and the statutory business information filed by the seller.
- Data comes from Amazon Turkey and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-tr/seller.json`](../../../catalog/models/amazon-com-tr/seller.json) · Store page: https://www.sandbase.ai/model/amazon-com-tr/seller
