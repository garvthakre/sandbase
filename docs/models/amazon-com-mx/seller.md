# Amazon México Seller API: pricing, parameters and code examples

`amazon-com-mx/seller` · data API · Amazon México · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-m-xico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-mx%2Fseller#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up a seller_id returned by offers or product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fseller#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fseller#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-mx/seller", "seller_id": "AVDBXBAVVSXLQ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-mx/seller', {'seller_id': 'AVDBXBAVVSXLQ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-mx/seller", {
  "seller_id": "AVDBXBAVVSXLQ"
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
	result, err := c.Run(ctx, "amazon-com-mx/seller", sandbase.Params{
		"seller_id": "AVDBXBAVVSXLQ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-mx/seller` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `seller_id` | string | yes | Amazon merchant id, e.g. A2ZJSSDBCDIZ77. Pattern: ^[A-Z0-9]{10,21}$.  |

## Details

This API retrieves public profile details for third-party merchants on Amazon Mexico (Amazon.com.mx). It requires an Amazon seller merchant ID as input to return registration details, storefront links, and historical feedback ratings.

### Use cases

- Inspect business identity and registered address lines for a merchant found in product offers.
- Track merchant feedback scores and review counts across 30-day, 90-day, 12-month, and lifetime windows.
- Direct shoppers to a merchant's specific Amazon.com.mx storefront catalog page.
- Screen marketplace sellers for reliability before making purchasing or sourcing decisions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-mx/seller" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"seller_id": "AVDBXBAVVSXLQ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `seller_id` | string | Yes | Amazon merchant id, e.g. A2ZJSSDBCDIZ77. Pattern: ^[A-Z0-9]{10,21}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": [],
  "business_name": "SERVICIOS COMERCIALES AMAZON MEXICO",
  "country": "MX",
  "feedback_summary_text": "Recién lanzado Sin comentarios",
  "name": "Amazon México",
  "observed_at_ms": 1798473982167,
  "ratings": {
    "lifetime": {
      "count": null,
      "rating": null
    },
    "ninety_days": {
      "count": null,
      "rating": null
    },
    "thirty_days": {
      "count": null,
      "rating": null
    },
    "twelve_months": {
      "count": null,
      "rating": null
    }
  },
  "seller_id": "AVDBXBAVVSXLQ",
  "storefront_url": "https://www.amazon.com.mx/s?ie=UTF8&marketplaceID=A1AM78C64UM0Y8&me=AVDBXBAVVSXLQ",
  "url": "https://www.amazon.com.mx/sp?ie=UTF8&seller=AVDBXBAVVSXLQ"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `seller_id` | The Amazon merchant identifier queried, as an alphanumeric string. |
| `name` | Public display name of the seller on Amazon.com.mx. |
| `business_name` | Legal registered entity name associated with the seller account. |
| `country` | Two-letter ISO country code associated with the seller's registration. |
| `address` | List of physical business address lines registered to the seller. |
| `feedback_summary_text` | Headline text summarizing recent customer feedback status. |
| `ratings.thirty_days.rating` | Average positive feedback percentage or star rating over the past 30 days, or null if unrated. |
| `ratings.lifetime.count` | Total count of feedback ratings received across the seller's entire history, or null if unavailable. |
| `storefront_url` | Direct URL to the seller's product listing storefront on Amazon Mexico. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the profile data was recorded. |

### Notes

- The seller_id parameter must be an uppercase alphanumeric string between 10 and 21 characters, typically obtained from [amazon-com-mx/offers](offers.md) or [amazon-com-mx/product](product.md).
- Rating values and counts for time buckets will return as null if the seller has no recorded feedback or is newly launched.
- Address fields may return as an empty array if public physical address details are not exposed for the account.
- Data comes from Amazon México and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-mx/seller.json`](../../../catalog/models/amazon-com-mx/seller.json) · Store page: https://www.sandbase.ai/model/amazon-com-mx/seller
