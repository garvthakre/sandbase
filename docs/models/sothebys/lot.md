# Sotheby's Lot API: pricing, parameters and code examples

`sothebys/lot` · data API · Sotheby's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sotheby-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sothebys%2Flot#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use with a lot_id from auction_lots or a search Lot hit's id, or when the user pastes https://www.sothebys.com/en/buy/auction/{year}/{auction-slug}/{lot-slug}.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Flot#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Flot#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sothebys/lot", "lot_id": "a94c29d7-6d3b-44ad-9f2e-989b18826b37"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sothebys/lot', {'lot_id': 'a94c29d7-6d3b-44ad-9f2e-989b18826b37'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sothebys/lot", {
  "lot_id": "a94c29d7-6d3b-44ad-9f2e-989b18826b37"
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
	result, err := c.Run(ctx, "sothebys/lot", sandbase.Params{
		"lot_id": "a94c29d7-6d3b-44ad-9f2e-989b18826b37",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sothebys/lot` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A sothebys.com lot page URL instead of lot_id or the slug parts.  |
| `year` | string |  | Pattern: ^[0-9]{4}$.  |
| `lot_id` | string |  | The lot uuid (GraphQL lotId, Algolia Lot objectID). Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |
| `lot_slug` | string |  | Lot slug.  |
| `auction_slug` | string |  | Auction slug.  |

## Details

This API retrieves detailed metadata for a single Sotheby's auction lot, including its catalog description, estimates, images, and bidding or realized price results. Requests accept either a unique lot UUID, a complete Sotheby's lot page URL, or a combination of the year, auction slug, and lot slug. It also provides the parent auction's scheduling, location, and sale status.

### Use cases

- Look up final realized hammer prices and buyer's premiums for completed auction lots.
- Retrieve high-resolution artwork image URLs alongside full provenance and literature texts.
- Parse lot identifiers from user-provided Sotheby's URLs to monitor bidding activity.
- Display auction context and low-to-high estimates for upcoming live or online sales.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sothebys/lot" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lot_id": "a94c29d7-6d3b-44ad-9f2e-989b18826b37"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_slug` | string | No | Auction slug. |
| `lot_id` | string | No | The lot uuid (GraphQL lotId, Algolia Lot objectID). Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `lot_slug` | string | No | Lot slug. |
| `url` | string | No | A sothebys.com lot page URL instead of lot_id or the slug parts. |
| `year` | string | No | Pattern: ^[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction": {
    "auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130",
    "currency": "USD",
    "dates": {
      "accepts_bids": "2026-10-02T19:00Z",
      "goes_live": "2026-10-21T23:00Z",
      "starts_to_close": null
    },
    "location": "New York",
    "sale_number": "N12500",
    "slug": "magnum-opus-evening-auction",
    "state": "Closed",
    "timezone": "America/New_York",
    "title": "Magnum Opus | Evening Auction",
    "type": "Live",
    "url": "https://www.sothebys.com/en/buy/auction/2026/magnum-opus-evening-auction",
    "year": "2026"
  },
  "bid_state": {
    "bid_method": "Absentee",
    "bid_phase": "Closed",
    "closing_time": null,
    "current_bid": null,
    "final_price": {
      "amount": 121600,
      "currency": "USD"
    },
    "is_closed": true,
    "is_sold": true,
    "number_of_bids": null,
    "reserve_met": false,
    "result_visible": true,
    "starting_bid": {
      "amount": 80000,
      "currency": "USD"
    }
  },
  "catalogue_note": "<p><em>The Vollard Suite</em> is Picasso’s most important series of etchings. Created in bouts of fervent activity between 1930 and 1937, the series was retr...",
  "condition_report_requires_login": true,
  "creators": "Pablo Picasso",
  "description": "<p><strong>Pablo Picasso</strong></p><p>Málaga 1881 - 1973 Mougins</p><p><em>Minotaure aveugle guidé par une fillette dans la nuit</em>, from the <em>Vollard...",
  "designation_line": null,
  "estimate": {
    "currency": "USD",
    "high": 150000,
    "low": 100000,
    "upon_request": false
  },
  "exhibition": null,
  "images": [
    {
      "height": 3162,
      "title": "N12500_BY5HW_T1_02_A",
      "url": "https://sothebys-md.brightspotcdn.com/dims4/default/7c1e426/2147483647/strip/false/crop/2000x1544+0+0/resize/4096x3162!/quality/90/?url=http%3A%2F%2Fsothebys...",
      "width": 4096
    }
  ],
  "literature": "<p>G. Bloch, <em>Pablo Picasso, catalogue de l’œuvre gravé et lithographié, 1904-1967</em>, vol. I, Bern 1968, cat. no. 225, pp. 72-73 , another impression i...",
  "lot_id": "a94c29d7-6d3b-44ad-9f2e-989b18826b37",
  "lot_number": "19",
  "observed_at_ms": 1798477444680,
  "provenance": "<p>Henri M. Petiet (1894-1980), Paris;</p><p>Private Collection, Paris (acquired by descent from the above);</p><p>With C.G. Boerner, New York;</p><p>From wh...",
  "sale_number": "N12500",
  "slug": "minotaure-aveugle-guide-par-une-fillette-dans-la",
  "subtitle": null,
  "symbols": [
    {
      "description": "Sotheby’s has a financial interest in the sale of this lot, as Sotheby’s has guaranteed a minimum price to the seller for one or more lots, regardless of the...",
      "id": "GuaranteedProperty",
      "name": "Guaranteed Property"
    }
  ],
  "tags": [],
  "title": "Minotaure aveugle guidé par une fillette dans la nuit, from the Vollard suite (Bloch 225; Baer 437)",
  "translated_languages": [],
  "url": "https://www.sothebys.com/en/buy/auction/2026/magnum-opus-evening-auction/minotaure-aveugle-guide-par-une-fillette-dans-la",
  "withdrawn_state": "NotAffected"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lot_id` | The unique UUID identifying the auction lot. |
| `title` | The primary artwork or object title as listed in the auction catalog. |
| `creators` | The name or attribution string for the artist or maker associated with the lot. |
| `estimate.low` | The low pre-sale estimate value as an integer in the currency specified by estimate.currency. |
| `estimate.high` | The high pre-sale estimate value as an integer in the currency specified by estimate.currency. |
| `bid_state.final_price.amount` | The realized sale price including the buyer's premium as an integer. |
| `bid_state.is_sold` | Boolean indicating whether the lot was successfully sold at auction. |
| `auction.sale_number` | The internal Sotheby's sale reference code, such as N12500. |
| `images[].url` | Direct HTTPS URL to the catalog image asset. |
| `symbols[].name` | The label of any regulatory or financial conditions applied to the lot, such as guaranteed property or irrevocable bids. |

### Notes

- You can identify a lot using its UUID (`lot_id`), a full Sotheby's lot URL, or the combination of `year`, `auction_slug`, and `lot_slug`.
- To obtain `lot_id` values in bulk across an entire sale or query, use [sothebys/auction-lots](auction-lots.md) or [sothebys/search](search.md).
- Fields such as `catalogue_note`, `description`, `literature`, and `provenance` return formatted HTML strings or null if omitted from the catalog.
- Data comes from Sotheby's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sothebys/lot.json`](../../../catalog/models/sothebys/lot.json) · Store page: https://www.sandbase.ai/model/sothebys/lot
