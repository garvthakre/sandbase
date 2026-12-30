# FINN.no Listing API: pricing, parameters and code examples

`finn-no/listing` · data API · FINN.no · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finn-no.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finn-no%2Flisting#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking one listing found with a search or pasted as a finn.no link: is it still available, and its price, description, photos and details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finn-no/listing", "listing_id": 483429332}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finn-no/listing', {'listing_id': 483429332})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finn-no/listing", {
  "listing_id": 483429332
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
	result, err := c.Run(ctx, "finn-no/listing", sandbase.Params{
		"listing_id": 483429332,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finn-no/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A finn.no listing URL, e.g. https://www.finn.no/mobility/item/483230109. Give url or listing_id, not both.  |
| `listing_id` | number |  | The FINN-kode, e.g. 483230109.  |

## Details

This API retrieves full details for a single FINN.no listing across second-hand goods, cars, and real estate. It requires either a numeric FINN-kode (listing_id) or a complete finn.no listing URL. The response includes current availability status, pricing in NOK, full item descriptions, media links, and market-specific attributes.

### Use cases

- Verify whether a specific FINN item is currently active, sold, or taken down.
- Extract structured technical attributes such as condition, category, or car mileage for a specific item.
- Retrieve the full list of original image URLs and description text for archiving or review.
- Monitor price changes and update timestamps on high-value real estate or vehicle listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finn-no/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": 483429332}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | number | No | The FINN-kode, e.g. 483230109. |
| `url` | string | No | A finn.no listing URL, e.g. https://www.finn.no/mobility/item/483230109. Give url or listing_id, not both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "available",
  "car": null,
  "contacts_masked": false,
  "currency": "NOK",
  "description": "Iphone 12 Pro Max. 128GB\n\nPent brukt. Kjøpt på finn Januar 2026, kun brukt til jobb sammenheng. \n\nHøytaler man holder ved øret er dårlig, kjøpte den sånn. \n\n...",
  "goods": {
    "attributes": [
      {
        "key": "condition",
        "name": "Tilstand",
        "value": "Pent brukt - I god stand"
      }
    ],
    "buy_now": false,
    "category": [
      "Elektronikk og hvitevarer"
    ],
    "category_code": "2.93.3217.39",
    "shipping": true,
    "trade_type": "Til salgs"
  },
  "home": null,
  "listing_id": 483429332,
  "location": {
    "country_code": "NO",
    "place": "Oslo",
    "postal_code": "0673",
    "street_address": null
  },
  "market": "goods",
  "observed_at_ms": 1798442113071,
  "photos": [
    "https://images.finncdn.no/dynamic/default/item/483429332/188bb22b-2987-4345-901e-851734080848"
  ],
  "price_nok": 2000,
  "published_at": null,
  "seller_type": "private",
  "sold_at": null,
  "sold_label": null,
  "title": "iPhone 12 PRO MAX",
  "updated_at": "2026-12-28T06:44:53.690180+01:00",
  "url": "https://www.finn.no/recommerce/forsale/item/483429332"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `availability` | Current listing status, such as whether the item is available, sold, or removed. |
| `listing_id` | The unique numerical FINN-kode identifier for the listing. |
| `price_nok` | The asking price of the listing in Norwegian Krone (NOK). |
| `market` | The primary FINN marketplace segment the listing belongs to, such as goods, car, or home. |
| `description` | The full unstructured text description provided by the seller. |
| `goods.attributes[].name` | The localized display label for a market-specific property, such as condition or brand. |
| `goods.attributes[].value` | The assigned value for a market-specific property. |
| `location.postal_code` | The four-digit postal code where the item or property is located. |
| `photos[]` | Direct URLs to images hosted on FINN's CDN for the listing. |
| `updated_at` | ISO 8601 timestamp with timezone offset indicating when the listing was last updated. |

### Notes

- Provide either listing_id or url in the request body, but not both.
- This endpoint only supports second-hand goods, cars, and homes; requests for boats, motorcycles, jobs, or other FINN verticals will be rejected.
- To find listing identifiers, use market-specific search endpoints such as [finn-no/search-goods](search-goods.md), [finn-no/search-cars](search-cars.md), or [finn-no/search-homes](search-homes.md).
- Data comes from FINN.no and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finn-no/listing.json`](../../../catalog/models/finn-no/listing.json) · Store page: https://www.sandbase.ai/model/finn-no/listing
