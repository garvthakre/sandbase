# Cars & Bids Auction API: pricing, parameters and code examples

`carsandbids/auction` · data API · Cars & Bids · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cars-bids.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsandbids%2Fauction#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full detail for an auction id from `search_auctions`, a sitemap or a pasted https://carsandbids.com/auctions/{id}/{slug} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fauction#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fauction#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsandbids/auction", "auction_id": "rx1EZbVO"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsandbids/auction', {'auction_id': 'rx1EZbVO'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsandbids/auction", {
  "auction_id": "rx1EZbVO"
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
	result, err := c.Run(ctx, "carsandbids/auction", sandbase.Params{
		"auction_id": "rx1EZbVO",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsandbids/auction` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Listing URL https://carsandbids.com/auctions/{id}/{slug}; alternative to `auction_id`.  |
| `auction_id` | string |  | 8-character Cars & Bids auction id, e.g. `K1N4Qwxx` (the segment after /auctions/ in a listing URL, and `id` in search results). Pattern: ^[A-Za-z0-9]{8}$.  |
| `include_photos` | boolean |  | Include the full photo gallery (exterior, interior, mechanical, docs, other) with rendered URLs.  |

## Details

The Cars & Bids Auction API returns detailed data for a single listing, including vehicle specifications, seller information, written listing sections, video links, and live bidding statistics. Requests require either an 8-character auction ID or a full Cars & Bids listing URL.

### Use cases

- Retrieve vehicle specifications and condition details for an auction discovered via [carsandbids/search-auctions](search-auctions.md).
- Track the current high bid, bid count, and watcher count of an ongoing auction in real time.
- Extract historical vehicle details, such as VIN, mileage, and Carfax report links, for pricing analysis.
- Parse structured description sections, including modifications, equipment, and known flaws, for vehicle database ingestion.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsandbids/auction" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"auction_id": "rx1EZbVO"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_id` | string | No | 8-character Cars & Bids auction id, e.g. `K1N4Qwxx` (the segment after /auctions/ in a listing URL, and `id` in search results). Pattern: ^[A-Za-z0-9]{8}$. |
| `include_photos` | boolean | No | Include the full photo gallery (exterior, interior, mechanical, docs, other) with rendered URLs. |
| `url` | string | No | Listing URL https://carsandbids.com/auctions/{id}/{slug}; alternative to `auction_id`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_style_code": 1,
  "canceled_message": null,
  "currency": "USD",
  "drive_train_code": 2,
  "engine": "8.4L V10",
  "exterior_color": "Anodized Carbon",
  "featured": true,
  "highlighted_points": [],
  "history_report": {
    "expiry": "2027-05-09T16:39:21.000+00:00",
    "url": "https://www.carfax.com/vehiclehistory/ar20/tPq_iTm4zbCXsPGR4-71CxJBHr0i2gWxJx0gZ8kdBW-yzGoYUFaKTDxxvYmlg5xRb7zoJzT_3eLaluy_sjiU24e_bbOwKoCUHShChd_G",
    "vendor": "carfax"
  },
  "id": "rx1EZbVO",
  "inspection_report_url": null,
  "interior_color": "TA Black/Orange",
  "is_notable": false,
  "location": "Armonk, NY 10504",
  "main_photo_url": "https://media.carsandbids.com/cdn-cgi/image/width=768,quality=70/9004500a220bf3a3d455d15ee052cf8c332606f8/photos/DodgeViperGTSAnodizedCarbonSpecialEdition201...",
  "make": "Dodge",
  "make_slug": "dodge",
  "mileage": 8600,
  "mileage_text": null,
  "model": "Viper",
  "model_slug": "viper",
  "no_reserve": false,
  "observed_at_ms": 1798477422652,
  "photo_count": 180,
  "sections": {
    "doug": null,
    "equipment": "This SRT Viper GTS is an Anodized Carbon Special Edition model. A window sticker is provided in the photo gallery, and a partial list of notable equipment re...",
    "highlights": "THIS... is a 2014 Dodge SRT Viper GTS TA Anodized Carbon Special Edition, finished in Anodized Carbon with a TA Black and orange interior.\n- This is number 4...",
    "known_flaws": "- Chips on carbon fiber front splitter\n- Some scratches on front bumper\n- The seller notes an intermittent P0128 fault code, reportedly caused by a lower-tem...",
    "modifications": "Notable modifications reported by the seller include:\n- Upgraded camshafts\n- Upgraded cylinder heads\n- Upgraded headers\n- ECU tune \n- Black finish on wheels\n...",
    "other_items": "- 2 keys\n- Owner's manual\n- Window sticker",
    "ownership_history": "The seller reportedly purchased this Viper in August 2021 and has added about 3,700 miles since.",
    "recent_service_history": "Some service history is detailed in the attached `Carfax` history report.",
    "seller_notes": "- Due to the modifications performed to this Viper, it may not pass emissions testing in some states. As always, it's the **buyer's responsibility** to perfo..."
  },
  "seller": {
    "id": "9Aq4PMyP",
    "is_certified_seller": false,
    "username": "Vipergtsta"
  },
  "seller_type_code": 1,
  "stats": {
    "auction_end": "2026-12-28T18:30:00.000+00:00",
    "auction_start": "2026-12-17T18:00:00.000+00:00",
    "bids": 32,
    "buyer_username": null,
    "comments": 63,
    "current_bid": 140000,
    "current_bidder_username": "BBMTJ",
    "questions": 0,
    "sale_amount": null,
    "views": 28337,
    "watchers": 1590
  },
  "status": "live",
  "sub_title": "1 of 10 Built, 9k Miles, 6-Speed Manual, 8.4L V10 Power",
  "title": "2014 Dodge SRT Viper GTS TA Anodized Carbon Special Edition",
  "title_status": "Clean (NY)",
  "transmission": "manual",
  "transmission_code": 2,
  "transmission_details": "6-Speed",
  "url": "https://carsandbids.com/auctions/rx1EZbVO/2014-dodge-srt-viper-gts-ta-anodized-carbon-special-edition",
  "videos": [
    {
      "duration_s": 52.902,
      "id": "KZqon6XZ",
      "provider": "cloudflare_stream",
      "title": "Start-up engine bay",
      "url": "https://video.carsandbids.com/6296a788d3e2020998a20d166e1ebce7/iframe"
    }
  ],
  "vin": "1C3ADEBZ5EV500042",
  "year": 2014
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique 8-character alphanumeric identifier for the auction. |
| `vin` | The 17-character Vehicle Identification Number. |
| `mileage` | The odometer reading of the vehicle as an integer. |
| `history_report.url` | Direct URL to the third-party vehicle history report, such as Carfax. |
| `sections.known_flaws` | Markdown-formatted text listing cosmetic, mechanical, or functional issues noted by the seller or platform. |
| `seller.username` | The account username of the listing's seller. |
| `stats.current_bid` | The current highest bid amount in the listing's currency. |
| `stats.auction_end` | ISO 8601 timestamp marking the scheduled end of the auction. |
| `videos[].url` | Direct URL to an embeddable video stream for walkarounds, cold starts, or driving footage. |
| `status` | The current lifecycle state of the listing, such as 'live'. |

### Notes

- You can identify the listing by providing either `auction_id` as an 8-character string or the complete web address via `url`.
- Large photo galleries containing 100 to 200 images are omitted by default unless `include_photos` is explicitly set to `true`.
- Auction discussion threads are not included in this endpoint; use [carsandbids/auction-comments](auction-comments.md) to fetch comments.
- Data comes from Cars & Bids and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsandbids/auction.json`](../../../catalog/models/carsandbids/auction.json) · Store page: https://www.sandbase.ai/model/carsandbids/auction
