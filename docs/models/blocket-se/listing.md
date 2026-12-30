# Blocket Listing API: pricing, parameters and code examples

`blocket-se/listing` · data API · Blocket · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blocket.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=blocket-se%2Flisting#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking one listing found with a search or pasted as a blocket.se link: is it still available, and its price, description, photos, specifications and equipment.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=blocket-se%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=blocket-se%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "blocket-se/listing", "listing_id": 29244392}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('blocket-se/listing', {'listing_id': 29244392})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("blocket-se/listing", {
  "listing_id": 29244392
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
	result, err := c.Run(ctx, "blocket-se/listing", sandbase.Params{
		"listing_id": 29244392,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/blocket-se/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A blocket.se listing URL, e.g. https://www.blocket.se/mobility/item/22546701. Give url or listing_id, not both.  |
| `listing_id` | number |  | The number at the end of the listing URL, e.g. 22546701.  |

## Details

This API retrieves full details for an individual second-hand goods or car listing on blocket.se. Requests require either a numeric listing ID or a complete Blocket item URL. It returns listing status, price in SEK, seller information, photos, descriptions, and category-specific attributes.

### Use cases

- Verify if a specific item is still available, sold, or taken down.
- Extract full item descriptions, dimensions, and image URLs discovered via catalog searches.
- Retrieve vehicle specifications, mileage, and inspection history from a car listing URL.
- Track price updates and status changes for specific monitored items over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/blocket-se/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": 29244392}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | number | No | The number at the end of the listing URL, e.g. 22546701. |
| `url` | string | No | A blocket.se listing URL, e.g. https://www.blocket.se/mobility/item/22546701. Give url or listing_id, not both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "available",
  "car": null,
  "contacts_masked": false,
  "currency": "SEK",
  "description": "Passa på att uppgradera barnrummet genom att köpa en fin byrå till en riktigt mellandagspris.",
  "goods": {
    "attributes": [
      {
        "key": "condition",
        "name": "Skick",
        "value": "Bra skick - varsamt använd"
      }
    ],
    "buy_now": false,
    "category": [
      "Möbler och inredning"
    ],
    "category_code": "2.78.8345.221",
    "shipping": true,
    "shipping_price": null,
    "trade_type": "Säljes"
  },
  "listing_id": 29244392,
  "location": {
    "country_code": "SE",
    "place": "Norrköping",
    "postal_code": "60217",
    "street_address": null
  },
  "market": "goods",
  "observed_at_ms": 1798476478790,
  "photos": [
    "https://images.blocketcdn.se/dynamic/default/item/29244392/128372bb-445a-489d-9f8f-181fd37323af"
  ],
  "price_sek": 200,
  "published_at": null,
  "seller_type": "private",
  "sold_at": null,
  "sold_label": null,
  "title": "Ikea Robin byrå",
  "updated_at": "2026-12-28T16:48:54.916751+01:00",
  "url": "https://www.blocket.se/recommerce/forsale/item/29244392"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `availability` | Current status of the listing, such as available or sold. |
| `price_sek` | Item price formatted as an integer in Swedish Krona (SEK). |
| `description` | Full textual description posted by the seller. |
| `photos[]` | Array of CDN image URLs associated with the listing. |
| `location.place` | Town, city, or district name where the item is located. |
| `goods.attributes[].name` | Label for an item property, such as condition, height, or depth. |
| `goods.shipping` | Boolean indicating whether the seller offers delivery or shipping. |
| `seller_type` | Category of the seller, such as private or commercial. |
| `updated_at` | ISO 8601 timestamp with timezone offset indicating when the listing was last modified. |

### Notes

- Pass either listing_id or url in the request body, but not both.
- This endpoint only supports second-hand goods and cars; listings for real estate, jobs, boats, motorcycles, and caravans are rejected.
- You can discover listing IDs using [blocket-se/search-goods](search-goods.md) or [blocket-se/search-cars](search-cars.md).
- Data comes from Blocket and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/blocket-se/listing.json`](../../../catalog/models/blocket-se/listing.json) · Store page: https://www.sandbase.ai/model/blocket-se/listing
