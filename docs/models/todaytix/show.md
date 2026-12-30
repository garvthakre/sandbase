# TodayTix Show API: pricing, parameters and code examples

`todaytix/show` · data API · TodayTix · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/todaytix.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=todaytix%2Fshow#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for a show id from search_shows, or for a pasted todaytix.com show URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Fshow#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Fshow#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "todaytix/show", "show_id": 25598}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('todaytix/show', {'show_id': 25598})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("todaytix/show", {
  "show_id": 25598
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
	result, err := c.Run(ctx, "todaytix/show", sandbase.Params{
		"show_id": 25598,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/todaytix/show` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A todaytix.com show page URL, https://www.todaytix.com/{region}/shows/{id}-{slug}, instead of show_id.  |
| `show_id` | number |  | Numeric TodayTix show id (from search_shows or the show page URL /{region}/shows/{id}-{slug}). Exactly one of show_id or url.  |

## Details

The TodayTix Show API returns full metadata for a single production, including show descriptions, admission policies, seating chart assets, and low-price thresholds. When active for a show, it also provides public Rush policy disclosures such as opening times and fee breakdowns. The endpoint accepts either a numeric TodayTix show ID or a complete TodayTix show page URL.

### Use cases

- Displaying detailed synopsis, imagery, and venue details on an event profile page.
- Checking active ticket inventory flags for regular, lottery, and rush availability.
- Retrieving the seating chart vector graphic URL for a specific theatre production.
- Displaying Rush policy terms, opening hours, and pricing notes to ticket buyers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/todaytix/show" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"show_id": 25598}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `show_id` | number | No | Numeric TodayTix show id (from search_shows or the show page URL /{region}/shows/{id}-{slug}). Exactly one of show_id or url. |
| `url` | string | No | A todaytix.com show page URL, https://www.todaytix.com/{region}/shows/{id}-{slug}, instead of show_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "admission_type": "TIMED",
  "availability": {
    "lottery_active": false,
    "lottery_tickets": false,
    "regular_tickets": true,
    "rush_active": true,
    "rush_tickets": false
  },
  "avg_rating": 4.75636,
  "booking_end_date": "2027-01-03",
  "booking_start_date": "2026-12-28",
  "category": {
    "id": 8,
    "name": "Musicals",
    "slug": "musicals"
  },
  "delivery_method": "E-ticket",
  "description": "What would happen after *Romeo & Juliet* if Juliet didn't die? That's the question this pop-fueled musical, from songwriting icon Max Martin and a writer on ...",
  "display_name": "& Juliet",
  "end_date": "2027-01-03",
  "hero_image_url": "https://images.ctfassets.net/6pezt69ih962/1pePhHDlaO3Ll7GWC0YkL1/80b1aac734fa1a7ca7c950883f84cc24/_J-Nov2025Update-TodayTix-1440x580-ALT.jpg",
  "hero_subtitle": "Packed with your fave pop hits",
  "id": 25598,
  "inventory_selection_mode": "CHART",
  "location_id": 1,
  "location_seo_name": "nyc",
  "lottery_banner_text": null,
  "max_tickets": 8,
  "min_tickets": 1,
  "name": "& Juliet on Broadway",
  "observed_at_ms": 1798476551108,
  "on_sale_date": "2022-07-07T14:30:39Z",
  "poster_image_url": "https://images.ctfassets.net/6pezt69ih962/WPJrqheYFVWFD2kA0sDuJ/be06ca6f24c542418557616196f97e49/_J-Nov2025Update-TodayTix-480x720.jpg",
  "prices": {
    "currency": "USD",
    "fees": "unknown",
    "lottery_low": null,
    "max_discount_percentage": 0,
    "regular_low": {
      "currency": "USD",
      "display": "$99",
      "value": 99
    },
    "regular_low_face_value": {
      "currency": "USD",
      "display": "$99",
      "value": 99
    },
    "rush_low": {
      "currency": "USD",
      "display": "$49",
      "value": 49
    }
  },
  "product_type": "SHOW",
  "promotion": null,
  "rating_count": 788,
  "review_summary": {
    "audience_acclaimed": true,
    "description": "Must See!",
    "five_star_score": 4.7,
    "reviews_count": 12789,
    "score": 93
  },
  "rush_banner_text": "$49 Rush tickets",
  "rush_settings": {
    "card_description": "Our mobile Rush for $49 tickets opens at 9:00 AM daily. Tickets are limited, so don't miss out!",
    "card_title": "$49 Rush tickets",
    "fee_text_per_ticket": "incl. $8 fee",
    "hero_badge_text_available": "$49 Rush tickets on sale now!",
    "hero_badge_text_unavailable": "$49 Rush tickets",
    "price": {
      "currency": "USD",
      "display": "$49",
      "value": 49
    },
    "remaining_tickets_starting_count": 4
  },
  "sales_message": "The Olivier Award-winning musical that asks: what if Juliet didn’t end it all over Romeo? Pop anthems from Max Martin.",
  "savings_message": null,
  "seating_chart_url": "https://img.ttix.io/prod/1656347538233_1652563399821_NEW_doubtfire.svg",
  "slug": "and-juliet-on-broadway",
  "source_url": "https://api.todaytix.com/api/v2/shows?fieldset=SHOW_SUMMARY&id=25598&context=TRANSACTIONAL&limit=1&offset=0&includeAggregations=false",
  "start_date": "2022-10-28",
  "subcategories": [
    {
      "id": 49,
      "name": "Stars on Stage",
      "slug": "stars-on-stage"
    }
  ],
  "url": "https://www.todaytix.com/nyc/shows/25598-and-juliet-on-broadway",
  "venue": {
    "id": "8390",
    "name": "Stephen Sondheim Theatre",
    "slug": "stephen-sondheim-theatre",
    "url": "https://www.todaytix.com/nyc/venues/stephen-sondheim-theatre"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Numeric unique identifier for the TodayTix show. |
| `availability.rush_active` | Boolean indicating whether a Rush ticket program is currently active for the production. |
| `booking_start_date` | ISO 8601 date string (YYYY-MM-DD) indicating the start of the current booking window. |
| `prices.regular_low.value` | Numeric minimum base ticket price for standard admissions, denominated in the currency specified in prices.currency. |
| `rush_settings.card_description` | Human-readable explanation of the Rush program rules, opening time, and ticket access details. |
| `rush_settings.price.value` | Numeric price for a single Rush ticket in the specified currency. |
| `seating_chart_url` | Direct URL to the SVG diagram of the venue's seating arrangement for this production. |
| `venue.name` | Name of the theatre or venue hosting the performance. |

### Notes

- Requests require exactly one identifier parameter: provide either 'show_id' or 'url', but not both.
- Show IDs can be retrieved from search results using [todaytix/search-shows](search-shows.md).
- Lottery and Rush data fields are read-only disclosures and do not enter lotteries or hold inventory.
- Data comes from TodayTix and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/todaytix/show.json`](../../../catalog/models/todaytix/show.json) · Store page: https://www.sandbase.ai/model/todaytix/show
