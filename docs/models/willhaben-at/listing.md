# willhaben Listing API: pricing, parameters and code examples

`willhaben-at/listing` · data API · willhaben · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/willhaben.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=willhaben-at%2Flisting#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking one listing found with a search or pasted as a willhaben.at link: is it still available, and its price, description, full photo gallery, floor plans and details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "willhaben-at/listing", "listing_id": 799657892}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('willhaben-at/listing', {'listing_id': 799657892})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("willhaben-at/listing", {
  "listing_id": 799657892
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
	result, err := c.Run(ctx, "willhaben-at/listing", sandbase.Params{
		"listing_id": 799657892,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/willhaben-at/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A willhaben.at listing URL, e.g. https://www.willhaben.at/iad/object?adId=207741518. Give url or listing_id, not both.  |
| `listing_id` | number |  | The willhaben-Code, e.g. 207741518.  |

## Details

The willhaben Listing API returns comprehensive details for a single willhaben.at ad, including its status, price, photos, description, and market-specific attributes. It accepts either a direct listing URL or a numeric willhaben-Code as input. Supported categories include second-hand goods, cars, caravans, motorhomes, and real estate.

### Use cases

- Verify whether a previously saved willhaben listing is active, reserved, or sold.
- Extract complete photo galleries and full item descriptions for specific ads.
- Retrieve market-specific structured attributes such as vehicle mileage or real estate floor plans.
- Monitor listing price adjustments by tracking changes between current and previous values.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/willhaben-at/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": 799657892}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | number | No | The willhaben-Code, e.g. 207741518. |
| `url` | string | No | A willhaben.at listing URL, e.g. https://www.willhaben.at/iad/object?adId=207741518. Give url or listing_id, not both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contacts_masked": false,
  "currency": "EUR",
  "description": "Ensemble von 3 versilberten VALENTI-Kannen für Kaffee, Tee, Milch, Made in Spain.\nVerpackungs- und Versandkosten Österreich EUR 10,--, Fixpreis.\nDa es sich u...",
  "first_published_at": "2026-12-28T16:50:33+01:00",
  "goods": {
    "attributes": [
      {
        "name": "Zustand",
        "values": [
          {
            "code": "23",
            "name": "Gebraucht"
          }
        ]
      }
    ],
    "category": [
      "Wohnen / Haushalt / Gastronomie"
    ],
    "category_code": "5499",
    "condition": "used",
    "delivery": [
      "pickup"
    ],
    "free": false
  },
  "home": null,
  "listing_id": 799657892,
  "location": {
    "area_code": "117155",
    "country": "Österreich",
    "district": "Bregenz",
    "district_code": "802",
    "place": "Lauterach",
    "postal_code": "6923",
    "state": "Vorarlberg",
    "street_address": null
  },
  "market": "goods",
  "observed_at_ms": 1798476452637,
  "photos": [
    "https://cache.willhaben.at/mmo/2/799/657/892_1227771950.jpg"
  ],
  "previous_price_eur": null,
  "price_eur": 75,
  "price_text": "€ 75",
  "published_at": "2026-12-28T16:50:33+01:00",
  "seller_name": null,
  "seller_type": "private",
  "status": "active",
  "status_label": "aktiv",
  "title": "KANNEN SET VALENTI SPANIEN",
  "updated_at": "2026-12-28T16:50:33+01:00",
  "url": "https://www.willhaben.at/iad/object?adId=799657892",
  "vehicle": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status` | The availability status of the listing, such as active, reserved, or sold. |
| `price_eur` | The current asking price expressed as an integer in EUR. |
| `photos[]` | Direct URLs pointing to the full-size images associated with the listing. |
| `market` | The category market the item belongs to, such as goods, vehicle, or home. |
| `goods.condition` | The standardized condition of the second-hand item, such as used or new. |
| `goods.attributes[].values[].name` | The display label for specific listing attributes like condition or delivery methods. |
| `location.postal_code` | The postal code where the listed item or property is located. |
| `seller_type` | Indicates whether the listing is posted by a private seller or a commercial account. |
| `first_published_at` | The ISO 8601 timestamp with timezone offset showing when the listing was first published. |

### Notes

- Provide either `listing_id` or `url` in the request body, but not both.
- Expired or deleted listings return a `not_found` error, and unsupported categories such as motorcycles, trucks, and jobs are refused.
- To find item identifiers before fetching details, use [willhaben-at/search-goods](search-goods.md), [willhaben-at/search-homes](search-homes.md), or [willhaben-at/search-vehicles](search-vehicles.md).
- Data comes from willhaben and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/willhaben-at/listing.json`](../../../catalog/models/willhaben-at/listing.json) · Store page: https://www.sandbase.ai/model/willhaben-at/listing
