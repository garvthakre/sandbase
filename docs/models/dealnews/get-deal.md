# DealNews Deal Details API: pricing, parameters and code examples

`dealnews/get-deal` · data API · DealNews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dealnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dealnews%2Fget-deal#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After trending_deals, search_deals or store_deals, or when the user pastes a dealnews.com deal link, to read the full deal and check its price and end date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Fget-deal#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Fget-deal#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dealnews/get-deal", "id": "22545480"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dealnews/get-deal', {'id': '22545480'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dealnews/get-deal", {
  "id": "22545480"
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
	result, err := c.Run(ctx, "dealnews/get-deal", sandbase.Params{
		"id": "22545480",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dealnews/get-deal` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Numeric deal id, e.g. 22376190. Pattern: ^\s*[0-9]{1,10}\s*$.  |
| `url` | string |  | A dealnews.com deal URL ending in /<id>.html.  |

## Details

The DealNews Get Deal API retrieves detailed structured data for a single deal listed on DealNews using either a deal ID or a deal page URL. The response includes product information, merchant pricing, coupon codes, availability, and expiration dates parsed directly from the deal page. It is typically used to inspect the full specifications of a deal discovered through search or list endpoints.

### Use cases

- Verify the current price, currency, and stock availability of a specific deal before redirecting a shopper.
- Parse pasted DealNews URLs in user chat or forums to display rich product summaries and discount badges.
- Track deal expiration dates and timestamps to automatically archive or de-list expired promotional items.
- Extract associated coupon codes and editor summaries after selecting candidate items from list endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dealnews/get-deal" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "22545480"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Numeric deal id, e.g. 22376190. Pattern: ^\s*[0-9]{1,10}\s*$. |
| `url` | string | No | A dealnews.com deal URL ending in /<id>.html. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "InStock",
  "brand": "Nautica",
  "category": null,
  "coupon_code": null,
  "currency": "USD",
  "description": "Best Buy has this Nautica Core 45 charging bundle for $19. That's a new all-time low on Amazon. It's a 4-piece set with two 45W USB-C wall chargers and two 6...",
  "id": "22545480",
  "image_url": "https://d.dlnws.com/64599/1798472329-c34225e8-36dd-4e47-bbf0-2e67d2745360.webp?h=900&w=900",
  "kind": "product",
  "list_price": null,
  "modified_at": "2026-12-28T11:00:46-05:00",
  "name": "Nautica Core 45 2-Pack 45W USB-C Fast Chargers w/ 60W USB-C Cables",
  "observed_at_ms": 1798477180305,
  "price": 19,
  "published_at": "2026-12-28T10:38:55-05:00",
  "source_url": "https://www.dealnews.com/Nautica-Core-45-2-Pack-45-W-USB-C-Fast-Chargers-w-60-W-USB-C-Cables-for-19-free-shipping/22545480.html",
  "starts_at": null,
  "store": "Best Buy",
  "title": "Nautica Core 45 2-Pack 45W USB-C Fast Chargers w/ 60W USB-C Cables: $19",
  "url": "https://www.dealnews.com/Nautica-Core-45-2-Pack-45-W-USB-C-Fast-Chargers-w-60-W-USB-C-Cables-for-19-free-shipping/22545480.html",
  "valid_until": "2026-12-29"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier of the deal as a string. |
| `title` | The full headline of the deal listing, typically including the product name and price. |
| `price` | The current promotional purchase price of the item as a number. |
| `currency` | The ISO 4217 currency code for the price, such as 'USD'. |
| `availability` | The stock status indicator, matching schema.org values such as 'InStock'. |
| `store` | The name of the retailer or merchant offering the deal. |
| `kind` | The deal classification, distinguishing between an individual product offer ('product') or a broader promotional event. |
| `valid_until` | The expiration date of the promotion formatted as an ISO 8601 date string (YYYY-MM-DD). |
| `coupon_code` | The promo code required at checkout to obtain the advertised price, or null if none is required. |
| `published_at` | The timestamp when the deal was first posted, in ISO 8601 format with timezone offset. |

### Notes

- Queries accept either a numeric `id` string (1 to 10 digits) or a full DealNews URL ending in `/<id>.html`.
- Fields such as `coupon_code`, `list_price`, and `category` return `null` when not applicable to the deal or omitted by the merchant.
- Use endpoints like [dealnews/search-deals](search-deals.md) or [dealnews/trending-deals](trending-deals.md) to obtain deal IDs for batch lookup.
- Data comes from DealNews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dealnews/get-deal.json`](../../../catalog/models/dealnews/get-deal.json) · Store page: https://www.sandbase.ai/model/dealnews/get-deal
