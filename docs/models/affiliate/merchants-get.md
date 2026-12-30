# Affiliate.com Merchants Get API: pricing, parameters and code examples

`affiliate/merchants-get` · data API · Affiliate.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/affiliate-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=affiliate%2Fmerchants-get#inspect)

**Price:** variable (reference: $0.05) · **Modes:** sync

Read one merchant's full profile, network, canonical record and link templates by an ID from merchants/search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.05)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fmerchants-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fmerchants-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "affiliate/merchants-get", "id": "939726"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('affiliate/merchants-get', {'id': '939726'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("affiliate/merchants-get", {
  "id": "939726"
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
	result, err := c.Run(ctx, "affiliate/merchants-get", sandbase.Params{
		"id": "939726",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/affiliate/merchants-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Merchant ID from merchants/search: numeric id, `nmer_` object_id, `mer_` canonical ID or slug.  |

## Details

This endpoint retrieves the full profile and network association for a single merchant. It accepts a merchant identifier, which can be a numeric ID, an `nmer_` object ID, a `mer_` canonical ID, or a slug. The response returns merchant metadata, tracking domains, supported features, and network details under the `data` object.

### Use cases

- Fetch complete merchant metadata and supported currencies for an ID discovered via search.
- Inspect the affiliate network and tracking provider configurations associated with a merchant.
- Verify whether a merchant provides product catalog feeds prior to indexing items.
- Resolve an `nmer_` network-specific merchant identifier to its canonical profile.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/affiliate/merchants-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "939726"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Merchant ID from merchants/search: numeric id, `nmer_` object_id, `mer_` canonical ID or slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "canonical": null,
    "categories": [],
    "cookie_duration": null,
    "countries": [
      "US"
    ],
    "countries_origin": [
      "US"
    ],
    "currencies": [
      "USD"
    ],
    "description": "Cuddleux is a home textile brand specializing in plush faux fur blankets that combine comfort, texture, and everyday style. Our collection features versatile...",
    "domains": [
      "https://www.amazon.com"
    ],
    "feed_languages": [],
    "home_url": null,
    "icon_url": "https://placehold.co/112x32/EBF4FF/7F9CF56?text=%09Cuddleux+US",
    "id": 939726,
    "logo_url": "https://placehold.co/112x32/EBF4FF/7F9CF56?text=%09Cuddleux+US",
    "name": "\tCuddleux US",
    "network": {
      "canonical_id": "net_01kkgbymyxfw6wg9yr9d9ywfw3",
      "icon_url": "https://img.affiliate.com/logos/groups/92/64x64.png",
      "id": 9200,
      "links": {
        "canonical": "https://api.affiliate.com/v1/networks/net_01kkgbymyxfw6wg9yr9d9ywfw3?extended=1",
        "self": "https://api.affiliate.com/v1/networks/rnet_01kkgbytebeqggqqd33sjn6dxe?extended=1"
      },
      "logo_url": "https://img.affiliate.com/logos/groups/92/64x64.png",
      "name": "Levanta",
      "region": "US",
      "slug": "rnet_3sjn6dxe",
      "url": "https://levanta.io"
    },
    "object_id": "nmer_01kzcz611x7q2q1h93bq5wm01a",
    "origin_id": "b3d9f41b-15ba-42ea-ac61-b784797915fb",
    "origin_name": null,
    "product_count": 10,
    "providers": [
      {
        "approval": null,
        "deeplink": null,
        "outclick": null,
        "provider": "network",
        "status": null,
        "status_changed_at": null,
        "supports_deeplinking": null,
        "template": null,
        "url": null
      }
    ],
    "slug": "nmer_bq5wm01a",
    "supports": {
      "products": true,
      "promotions": false,
      "services": false
    },
    "supports_deeplinking": null
  },
  "meta": {}
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.id` | The unique numeric identifier for the merchant. |
| `data.object_id` | The prefixed identifier string for the merchant record, typically starting with `nmer_`. |
| `data.name` | The display name of the merchant. |
| `data.domains[]` | Array of base website domain URLs associated with this merchant. |
| `data.currencies[]` | Array of standard three-letter currency codes supported by the merchant program. |
| `data.network.name` | The name of the affiliate network managing this merchant program. |
| `data.product_count` | The total number of indexed products available for this merchant. |
| `data.supports.products` | Boolean indicating whether the merchant supports product-level catalog data. |
| `data.providers[]` | List of link provider configurations, deeplink settings, and approval statuses for outbound links. |

### Notes

- The `id` parameter accepts a numeric ID, an `nmer_` object ID, a `mer_` canonical ID, or a slug string.
- Merchant IDs can be retrieved by searching catalog listings through [affiliate/merchants-search](merchants-search.md).
- Further details about the merchant's network can be retrieved by passing `data.network.canonical_id` to [affiliate/networks-get](networks-get.md).
- Data comes from Affiliate.com and is returned as the source publishes it.

### Pricing

$0.05 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/affiliate/merchants-get.json`](../../../catalog/models/affiliate/merchants-get.json) · Store page: https://www.sandbase.ai/model/affiliate/merchants-get
