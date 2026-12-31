# PS Auction Item Details API: pricing, parameters and code examples

`psauction-se/get-item` · data API · PS Auction · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ps-auction.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=psauction-se%2Fget-item#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_items or list_auction_items returned an item_number, or when given a https://psauction.se/item/view/{number}/{slug} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Fget-item#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Fget-item#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "psauction-se/get-item", "item_number": "1631221"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('psauction-se/get-item', {'item_number': '1631221'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("psauction-se/get-item", {
  "item_number": "1631221"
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
	result, err := c.Run(ctx, "psauction-se/get-item", sandbase.Params{
		"item_number": "1631221",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/psauction-se/get-item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A psauction.se or psauction.com lot URL, `https://psauction.se/item/view/{number}/{slug}`.  |
| `language` | string |  | Language.  |
| `item_number` | string |  | Public lot number (`nr`), e.g. `1593784`. Exactly one of item_number or url. Pattern: ^[0-9]{1,12}$.  |

## Details

The PS Auction Get Item API returns comprehensive details for a single auction lot, including current bids, item descriptions, high-resolution media, auction dates, and fulfillment logistics. Requests require exactly one identifier: either a numeric public lot number or a complete PS Auction item URL.

### Use cases

- Load complete lot descriptions, condition notes, and multi-resolution images into an external catalog or inventory system.
- Monitor real-time bidding thresholds, including the leading bid, next acceptable bid increment, and reserve status for a targeted item.
- Retrieve logistical instructions, such as collection timeframes, warehouse coordinates, and shipping conditions for winning bidders.
- Verify financial parameters including applicable VAT percentages, minimum service fees, and accepted bidding entity restrictions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/psauction-se/get-item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_number": "1631221"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_number` | string | No | Public lot number (`nr`), e.g. `1593784`. Exactly one of item_number or url. Pattern: ^[0-9]{1,12}$. |
| `language` | string | No | Language. |
| `url` | string | No | A psauction.se or psauction.com lot URL, `https://psauction.se/item/view/{number}/{slug}`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active": false,
  "attributes": [],
  "auction": {
    "auction_number": 71696,
    "id": 71746,
    "item_count": 1,
    "name": "Stort parti med skor & kläder",
    "slug": "stort-parti-med-skor-klader",
    "url": "https://psauction.se/auction/71696/stort-parti-med-skor-klader"
  },
  "auction_type": {
    "content_html": "<p><strong>Avyttring</strong></p>\n\n<p>Avyttring inneb&auml;r att en uppdragsgivare har gods de &ouml;nskar s&auml;lja. Det kan t ex vara ett f&ouml;rr&aring;...",
    "value": "divestment"
  },
  "bid_count": 92,
  "bid_step": 100,
  "cancellation_message": null,
  "cancelled": false,
  "carbon_savings": null,
  "condition": null,
  "contacts": [
    {
      "email": "objekt.svenljunga@ps.se",
      "name": "Objektsfrågor Svenljunga",
      "phone": null
    }
  ],
  "currency": "SEK",
  "delivery_events": [
    {
      "address": "Kindsvägen 44",
      "city": "Svenljunga",
      "ends_at": null,
      "notes_html": "<p><strong>Utl&auml;mning sker efter tidsbokning p&aring; nedan l&auml;nk.</strong></p>\n\n<p><em><strong>Boka din tid f&ouml;r utl&auml;mning via l&auml;nken:...",
      "postal_code": "51250",
      "starts_at": null
    }
  ],
  "delivery_terms_html": [
    "<p>Betalning skall vara oss tillhanda innan utl&auml;mning kan ske s&aring; betala i god tid. Ha g&auml;rna&nbsp;fakturakopia till hans n&auml;r ni kommer ti..."
  ],
  "description_html": "<p>Omfattande parti med kl&auml;der, skor, accessoarer och butiksinredning. Partiet &auml;r f&ouml;rdelat p&aring; totalt cirka 75 helpallar och burar.</p>\n\n...",
  "ends_at": "2026-12-29T09:00:00+00:00",
  "exhibition_events": [
    {
      "address": "Kindsvägen 44",
      "city": "Svenljunga",
      "ends_at": null,
      "notes_html": "<p>Ingen visning planerad. Kontakta kundtj&auml;nst vid&nbsp;intresse.&nbsp;</p>",
      "postal_code": "51250",
      "starts_at": null
    }
  ],
  "exhibition_terms_html": [],
  "files": [],
  "has_video": false,
  "id": 2063849,
  "images": [
    {
      "description": "1631221-1 Kläder, skor och butiksinredning - ca 75 pallar/burar",
      "sources": [
        {
          "url": "https://d2q01ftr6ua4w.cloudfront.net/assets/images/03b5361c3ddf00a834bf09907389b921a3261479.png?t=1797576593",
          "webp_url": null,
          "width": 1448
        }
      ],
      "url": "https://d2q01ftr6ua4w.cloudfront.net/assets/images/03b5361c3ddf00a834bf09907389b921a3261479.png?t=1797576593"
    }
  ],
  "item_number": "1631221",
  "item_type": {
    "english_slug": "stock-lots",
    "id": 171,
    "name": "Varulager & partier",
    "parent": {
      "english_slug": "miscellaneous",
      "id": 83,
      "name": "Diverse",
      "slug": "diverse"
    },
    "slug": "varulager-partier"
  },
  "language": "sv",
  "leading_bid": 19500,
  "location": "51250 Svenljunga Västra Götaland Sverige",
  "next_bid": 19600,
  "no_reserve": false,
  "observed_at_ms": 1798477409581,
  "only_company_bidders": false,
  "remarks": "<p>Kl&auml;derna har f&ouml;rvarats i ett kallager. Smuts, damm, m&ouml;gel, f&aring;gelspillning och annan nedsmutsning f&ouml;rekommer p&aring; vissa pall....",
  "reserve_price_reached": false,
  "service_fee": {
    "amount": 3120,
    "applies": true,
    "minimum": 250,
    "type": "percentage",
    "vat_percent": 25
  },
  "shipping": {
    "login_required_for_price": true,
    "price": null,
    "price_vat": null,
    "text_html": "<p>Detta objekt g&aring;r att f&aring; fraktat.&nbsp;</p>\n\n<p>F&ouml;r fraktoffert v&auml;nligen kontakta <a href=\"mailto:Frakt@ps.se?subject=Fraktoffert\">Fr...",
    "type": "available"
  },
  "shipping_terms_html": [
    "<p>OBS! Eventuell pall och palltillbeh&ouml;r som syns p&aring; bilden ing&aring;r ej i objektet om detta inte &auml;r angett i beskrivningen.</p>"
  ],
  "slug": "klader-skor-och-butiksinredning-ca-75-pallar-burar",
  "terms_html": [
    "<p>Buden &auml;r bindande och serviceavgiften debiteras p&aring; alla objekt. Eventuella avvikelser fr&aring;n likv&auml;rdiga begagnade varor beskrivs under..."
  ],
  "title": "Kläder, skor och butiksinredning - ca 75 pallar/burar",
  "url": "https://psauction.se/item/view/1631221/klader-skor-och-butiksinredning-ca-75-pallar-burar"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_number` | The unique public lot identification number as a string of digits. |
| `leading_bid` | The highest currently placed bid on the item, expressed in the lot currency (e.g., SEK). |
| `next_bid` | The minimum allowed bid amount required for the next placement, expressed in the lot currency. |
| `reserve_price_reached` | A boolean indicating whether the current highest bid has met or exceeded the seller's secret reserve price. |
| `ends_at` | The planned closing date and time of the auction lot in ISO 8601 UTC format. |
| `service_fee.amount` | The calculated buyer fee amount in local currency based on current bidding and rate tiers. |
| `images[].sources[].url` | The direct image CDN asset URL available at the specified pixel width. |
| `delivery_events[].address` | The street address where the physical item must be picked up or inspected. |
| `auction.auction_number` | The numeric identifier of the overarching auction sale grouping this item. |

### Notes

- The request must supply exactly one of either `item_number` (a 1 to 12 digit string) or a canonical `url` string; providing both or neither will result in a validation error.
- Identifiers can be sourced directly from the item lists provided by [psauction-se/search-items](search-items.md) or [psauction-se/list-auction-items](list-auction-items.md).
- Individual bidder identity and complete historical bidding logs require authenticated user sessions on the platform and are omitted from this response.
- Non-existent or unrecognized lot identifiers return an error response indicating `not_found`.
- Data comes from PS Auction and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/psauction-se/get-item.json`](../../../catalog/models/psauction-se/get-item.json) · Store page: https://www.sandbase.ai/model/psauction-se/get-item
