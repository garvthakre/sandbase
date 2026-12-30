# Sotheby's Auction API: pricing, parameters and code examples

`sothebys/auction` · data API · Sotheby's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sotheby-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sothebys%2Fauction#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use after search (an Auction hit's id, or a Lot hit's auction URL) or when the user pastes https://www.sothebys.com/en/buy/auction/{year}/{slug}.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Fauction#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Fauction#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sothebys/auction", "auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sothebys/auction', {'auction_id': '68744939-7fe5-4007-8eaf-e0e16c505130'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sothebys/auction", {
  "auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130"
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
	result, err := c.Run(ctx, "sothebys/auction", sandbase.Params{
		"auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sothebys/auction` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A sothebys.com auction (or lot) page URL instead of auction_id or slug + year.  |
| `slug` | string |  | The auction URL slug, e.g. magnum-opus-evening-auction; requires year.  |
| `year` | string |  | The year segment of the auction URL. Pattern: ^[0-9]{4}$.  |
| `auction_id` | string |  | The auction uuid (GraphQL auctionId, Algolia Auction objectID). Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |

## Details

This API retrieves metadata and schedule details for a single Sotheby's auction. It accepts an auction UUID, a combination of URL slug and four-digit year, or a direct sothebys.com auction page URL. Returned data includes auction title, sale number, key dates, exhibition schedules, departments, session lot ranges, and banner images.

### Use cases

- Look up auction dates, locations, and session schedules using an ID found via search.
- Parse an auction URL pasted by a user to retrieve official sale metadata and departments.
- Monitor auction state changes and publication of final sale results after bidding closes.
- Extract the unique auction UUID required to fetch individual lot listings from the auction lots endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sothebys/auction" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_id` | string | No | The auction uuid (GraphQL auctionId, Algolia Auction objectID). Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `slug` | string | No | The auction URL slug, e.g. magnum-opus-evening-auction; requires year. |
| `url` | string | No | A sothebys.com auction (or lot) page URL instead of auction_id or slug + year. |
| `year` | string | No | The year segment of the auction URL. Pattern: ^[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130",
  "currency": "USD",
  "dates": {
    "accepts_bids": "2026-10-02T19:00Z",
    "closed": "2026-10-22T01:02:24.414999Z",
    "goes_live": "2026-10-21T23:00Z",
    "published": "2026-06-26T21:49:31.676429Z",
    "starts_to_close": null
  },
  "department_names": [
    "Ancient Sculpture and Works of Art"
  ],
  "exhibitions": [
    {
      "dates": [
        {
          "end": "2026-10-17T17:00",
          "start": "2026-10-17T10:00"
        }
      ],
      "location": "New York",
      "timezone": "America/New_York"
    }
  ],
  "has_conditions_of_sale": true,
  "hide_lot_numbers": false,
  "images": [
    {
      "height": 938,
      "title": "banner-N12500_BJ2CQ_T1_04_Cropped.jpg",
      "url": "https://sothebys-md.brightspotcdn.com/dims4/default/d17dcb8/2147483647/strip/true/crop/2000x458+0+0/resize/4096x938!/quality/90/?url=http%3A%2F%2Fsothebys-br...",
      "width": 4096
    }
  ],
  "is_closed": true,
  "location": "New York",
  "observed_at_ms": 1798477436498,
  "overview": "<p><a href=\"https://www.sothebys.com/en/series/magnum-opus-a-private-collection-of-exceptional-art-and-objects-through-the-ages\" rel=\"noopener noreferrer\" ta...",
  "sale_number": "N12500",
  "sale_result": null,
  "sessions": [
    {
      "from_lot": 1,
      "scheduled_opening": "2026-10-21T23:00Z",
      "session_id": 0,
      "to_lot": 64
    }
  ],
  "short_slug": "XiZa5HBiKX",
  "slug": "magnum-opus-evening-auction",
  "state": "Closed",
  "timezone": "America/New_York",
  "title": "Magnum Opus | Evening Auction",
  "type": "Live",
  "url": "https://www.sothebys.com/en/buy/auction/2026/magnum-opus-evening-auction",
  "year": "2026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auction_id` | The standard UUID identifying the auction across Sotheby's systems. |
| `sale_number` | The catalog sale code assigned by Sotheby's, such as N12500. |
| `dates.goes_live` | ISO 8601 UTC timestamp when live bidding begins. |
| `dates.closed` | ISO 8601 UTC timestamp when the auction concluded, or null if still ongoing. |
| `department_names[]` | Name of a Sotheby's department associated with the items in this auction. |
| `exhibitions[].dates[]` | Public viewing window containing ISO-formatted start and end date-times. |
| `images[].url` | Direct URL to a promotional banner or catalog image for the auction. |
| `sale_result` | Total sales amount once closed, zero while open, or null when results are suppressed. |
| `sessions[].from_lot` | Starting lot number for a specific auction session. |
| `sessions[].to_lot` | Ending lot number for a specific auction session. |

### Notes

- Provide either an `auction_id` UUID, a `url` string, or both `slug` and `year` (`^[0-9]{4}$`) together.
- To retrieve individual items listed under the auction, use the `auction_id` with [sothebys/auction-lots](auction-lots.md).
- Auction identifiers can be discovered via [sothebys/search](search.md).
- Data comes from Sotheby's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sothebys/auction.json`](../../../catalog/models/sothebys/auction.json) · Store page: https://www.sandbase.ai/model/sothebys/auction
