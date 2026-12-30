# Marktplaats Listing API: pricing, parameters and code examples

`marktplaats-nl/listing` · data API · Marktplaats · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/marktplaats.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marktplaats-nl%2Flisting#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details of one classified found with search or pasted as a marktplaats.nl/v/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marktplaats-nl%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marktplaats-nl%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marktplaats-nl/listing", "listing_id": "m1276819345"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marktplaats-nl/listing', {'listing_id': 'm1276819345'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marktplaats-nl/listing", {
  "listing_id": "m1276819345"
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
	result, err := c.Run(ctx, "marktplaats-nl/listing", sandbase.Params{
		"listing_id": "m1276819345",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marktplaats-nl/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A marktplaats.nl listing URL, https://www.marktplaats.nl/v/{category}/{subcategory}/{id}-{slug}. Pattern: ^https?://(?:www\.)?marktplaats\.nl/(?:v/[^/]+/[^/]+/)?[am][0-9]{6,12}(?:[-/?#]\|$).  |
| `listing_id` | string |  | Listing id from search, e.g. m2455434748 (a... for Admarkt ads). Pattern: ^[am][0-9]{6,12}$.  |

## Details

This API retrieves full listing details for a single Marktplaats advertisement, including its title, description, attributes, image URLs, bidding status, and shipping options. It also returns public seller profile metrics such as account age, review score, and verification status. It requires either a listing ID or a full Marktplaats advertisement URL.

### Use cases

- Extract complete item specifications, descriptions, and high-resolution photo URLs for individual ads.
- Inspect available shipping carrier options and associated parcel delivery costs for an item.
- Assess seller credibility by checking review counts, average ratings, and identity verifications.
- Track active bid values and listing engagement metrics like view and favorite counts over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marktplaats-nl/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "m1276819345"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | string | No | Listing id from search, e.g. m2455434748 (a... for Admarkt ads). Pattern: ^[am][0-9]{6,12}$. |
| `url` | string | No | A marktplaats.nl listing URL, https://www.marktplaats.nl/v/{category}/{subcategory}/{id}-{slug}. Pattern: ^https?://(?:www\.)?marktplaats\.nl/(?:v/[^/]+/[^/]+/)?[am][0-9]{6,12}(?:[-/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": [
    {
      "label": "Type",
      "value": "Brommerreparatie, Fietsreparatie"
    }
  ],
  "bids": {
    "count": 0,
    "enabled": false,
    "items": [],
    "minimum_bid": null
  },
  "brand": null,
  "buy_it_now": false,
  "category": {
    "full_name": "Fietsenmakers en Bromfietsenmakers",
    "id": 1421,
    "name": "Fietsenmakers en Bromfietsenmakers",
    "parent_id": 1098,
    "parent_name": "Diensten en Vakmensen"
  },
  "condition": null,
  "country": "NL",
  "currency": "EUR",
  "description": "Van Rijswijk Tweewielers, Al 109 jaar de fietsenmaker van Tilburg.\n\nSinds 2015 mag Van Rijswijk Tweewielers zich bij Koninklijke Beschikking Hofleverancier n...",
  "favorite_count": 2,
  "images": [
    "https://images.marktplaats.com/api/v1/hz-mp-pro-listing/images/9c/9ce1054f-a53d-4da1-b3db-54ce7f99bcfc?rule=ecg_mp_eps$_86.jpg"
  ],
  "listing_id": "m1276819345",
  "location": {
    "city": "Tilburg",
    "country_code": "NL"
  },
  "observed_at_ms": 1798442056188,
  "posted_at": "2018-04-18T08:57:48Z",
  "price": null,
  "price_type": "see_description",
  "price_type_raw": "SEE_DESCRIPTION",
  "reserved": false,
  "seller": {
    "id": 14393007,
    "member_for": "16 jaar",
    "member_years": 16,
    "name": "Van Rijswijk Tweewielers",
    "profile_url": "https://www.marktplaats.nl/smb-profile/profile/14393007/",
    "rating": 4.5,
    "review_count": 8,
    "type": "business",
    "verifications": {
      "bank_account": true,
      "business": false,
      "identity": true,
      "phone_number": true
    }
  },
  "shipping": {
    "method": null,
    "offered": null,
    "options": [
      {
        "carrier": "dhl-nl",
        "details": "max. 80 x 50 x 35 cm",
        "price": 3.29,
        "title": "Pakket 0 - 10 kg",
        "type": "Stuur naar afhaalpunt"
      }
    ]
  },
  "title": "Van Rijswijk Tweewielers",
  "url": "https://www.marktplaats.nl/v/diensten-en-vakmensen/fietsenmakers-en-bromfietsenmakers/m1276819345-van-rijswijk-tweewielers",
  "view_count": 6425
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listing_id` | The unique Marktplaats ad identifier prefixed with 'm' (standard ads) or 'a' (Admarkt ads). |
| `price_type` | The classification of the ad's pricing structure, such as 'see_description', 'bidding', or 'fixed'. |
| `posted_at` | The publication date and time formatted as an ISO 8601 UTC timestamp. |
| `attributes[].label` | The category-specific specification name, such as 'Type' or 'Service'. |
| `attributes[].value` | The corresponding value or comma-separated values for the specification label. |
| `seller.rating` | The seller's average customer review score on a 5-point scale. |
| `seller.verifications` | A map of booleans indicating completed verification checks, such as bank account, identity, and phone number. |
| `shipping.options[].price` | The delivery cost in EUR for a specific carrier and package size option. |

### Notes

- Identify listings using either `listing_id` (pattern `^[am][0-9]{6,12}$`) or a valid `url` starting with `https://www.marktplaats.nl/v/`.
- IDs can be sourced from search results via the [marktplaats-nl/search](search.md) API.
- Seller contact details such as direct email addresses and phone numbers are never returned.
- Attributes like `price`, `brand`, and `condition` return `null` if the listing seller omitted them.
- Data comes from Marktplaats and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marktplaats-nl/listing.json`](../../../catalog/models/marktplaats-nl/listing.json) · Store page: https://www.sandbase.ai/model/marktplaats-nl/listing
