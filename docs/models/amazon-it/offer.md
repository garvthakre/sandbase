# Amazon Italy Offer API: pricing, parameters and code examples

`amazon-it/offer` · data API · Amazon Italy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-italy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-it%2Foffer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the featured buy-box offer for one Amazon.it ASIN or product URL: EUR price, list price and discount, stock state and text, seller and shipper, Prime badge, delivery promise and the 'Nuovo e usato (N) da ...'…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-it%2Foffer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-it%2Foffer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-it/offer", "asin": "B07MW7V3Y7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-it/offer', {'asin': 'B07MW7V3Y7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-it/offer", {
  "asin": "B07MW7V3Y7"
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
	result, err := c.Run(ctx, "amazon-it/offer", sandbase.Params{
		"asin": "B07MW7V3Y7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-it/offer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.it /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.it/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.it ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |
| `deliver_to_italy` | boolean |  | Move the guest session's delivery location to Italy before reading the page (one extra request pair), so Italian offers, prices, delivery promises and Prime eligibility are shown. False keeps Amazon's default location…  |

## Details

This API retrieves current Buy Box offer details for products on Amazon Italy (Amazon.it) using an ASIN or product page URL. It returns real-time offer data including EUR pricing, stock availability, seller information, fulfillment method, and estimated delivery dates. By default, it retrieves offers as seen by an Italian delivery address.

### Use cases

- Track Buy Box ownership and competitor seller IDs on Amazon.it listings.
- Monitor product availability status and real-time EUR price changes for Italian catalog items.
- Verify shipping estimates and Prime delivery eligibility from Italian regional viewpoints.
- Identify whether third-party sellers or Amazon directly fulfill and sell specific items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-it/offer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B07MW7V3Y7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.it ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `deliver_to_italy` | boolean | No | Move the guest session's delivery location to Italy before reading the page (one extra request pair), so Italian offers, prices, delivery promises and Prime eligibility are shown. False keeps Amazon's default location for the leased exit (outside Italy: export catalogue, 'Amazon US' offers). |
| `url` | string | No | HTTPS amazon.it /dp/ASIN or /gp/product/ASIN URL. Supply this or asin. Pattern: ^https://(?:www\.)?amazon\.it/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B07MW7V3Y7",
  "asin_redirected": false,
  "availability_text": "Disponibilità immediata",
  "country": "IT",
  "deliver_to_italy": true,
  "delivery_date_text": "martedì, 5 gennaio",
  "delivery_location": "Il tuo indirizzo di consegna: 26100",
  "delivery_price_text": "GRATUITA",
  "delivery_text": "Consegna GRATUITA martedì, 5 gennaio sul tuo primo ordine",
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": null,
    "currency": null,
    "display": null
  },
  "observed_at_ms": 1798477161220,
  "offer_state": "featured_offer",
  "other_offers_text": null,
  "price": {
    "amount": 10.99,
    "currency": "EUR",
    "display": "10,99 €"
  },
  "requested_asin": "B07MW7V3Y7",
  "savings_percent": null,
  "secondary_delivery_text": null,
  "seller": "GeeekPi-IT",
  "seller_id": "A187Y4UVM6ZA0X",
  "ships_from": "Amazon",
  "sold_by_amazon": false,
  "title": "GeeekPi Cavi per Fotocamera Raspberry Pi Zero e Zero W, 16cm e 30cm, FFC Cable, 15Pin a 22Pin, Oro-2, 0.3 Metri",
  "url": "https://www.amazon.it/dp/B07MW7V3Y7"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The resolved 10-character Amazon Standard Identification Number for the listing. |
| `price.amount` | The current featured Buy Box price as a decimal number. |
| `price.currency` | The currency code for the offer price, typically EUR. |
| `in_stock` | A boolean indicating whether the featured offer is currently in stock. |
| `availability_text` | The raw stock status string displayed on the page, such as 'Disponibilità immediata'. |
| `seller` | The display name of the merchant providing the featured offer. |
| `seller_id` | The unique Amazon merchant identifier for the seller. |
| `ships_from` | The entity responsible for fulfillment and shipping, such as 'Amazon'. |
| `delivery_text` | The complete delivery promise text shown to the user on Amazon.it. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the offer data was retrieved. |

### Notes

- Requires either a 10-character 'asin' or a valid Amazon.it product 'url' matching the /dp/ or /gp/product/ pattern.
- The 'deliver_to_italy' parameter defaults to setting an Italian postal code; setting it to false may show export prices and cross-border sellers.
- This endpoint only extracts the single featured Buy Box offer; full secondary seller drawers ('all offers') cannot be retrieved.
- For broader catalog data or discovery, use [amazon-it/search](search.md) or inspect complete item metadata via [amazon-it/product](product.md).
- Data comes from Amazon Italy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-it/offer.json`](../../../catalog/models/amazon-it/offer.json) · Store page: https://www.sandbase.ai/model/amazon-it/offer
