# StreetEasy Rental Search API: pricing, parameters and code examples

`streeteasy/rental-search` · data API · StreetEasy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/streeteasy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=streeteasy%2Frental-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find or monitor rental units in a NYC area or building with filters; page through every result for a daily unit-level availability snapshot.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=streeteasy%2Frental-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=streeteasy%2Frental-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "streeteasy/rental-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('streeteasy/rental-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("streeteasy/rental-search", {});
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
	result, err := c.Run(ctx, "streeteasy/rental-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/streeteasy/rental-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A plain area search URL, https://streeteasy.com/for-rent/<area>. Give filters as fields; URLs with filter segments are rejected. Pattern: ^https?://(www\.)?streeteasy\.com/for-rent/.  |
| `page` | number |  | 1-based page. Defaults to 1.  |
| `sort` | string |  | Defaults to newest.  |
| `areas` | array |  | StreetEasy areas by slug (astoria, upper-west-side, uws, hudson-yards, brooklyn), display name (Upper West Side) or numeric id. Defaults to all NYC when no area, url, building or zip_code is given.  |
| `building` | string |  | Restrict to one building by slug (the-eugene) or numeric id.  |
| `keywords` | string |  | Words StreetEasy matches against listing descriptions.  |
| `max_beds` | number |  | Max beds.  |
| `max_sqft` | number |  | Max sqft.  |
| `min_beds` | number |  | 0 is a studio.  |
| `min_sqft` | number |  | Min sqft.  |
| `per_page` | number |  | Defaults to 50.  |
| `zip_code` | string |  | Pattern: ^\d{5}$.  |
| `amenities` | array |  | Must-have amenities.  |
| `max_price` | number |  | Monthly rent, USD.  |
| `min_baths` | number |  | Min baths.  |
| `min_price` | number |  | Monthly rent, USD.  |
| `available_by` | string |  | Only units available on or before this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `pets_allowed` | boolean |  | Only true filters; false is the same as omitting it.  |
| `available_from` | string |  | Only units available on or after this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$.  |

## Details

This API searches active New York City residential rental listings on StreetEasy based on location, price, layout, amenities, and availability windows. Requests accept optional filter parameters such as neighborhood slugs, ZIP codes, building identifiers, bedroom counts, or keywords, defaulting to citywide search when location parameters are omitted.

### Use cases

- Tracking newly posted rental inventory across specific NYC neighborhoods or ZIP codes.
- Monitoring vacant unit listings and advertised rents within a specific residential building.
- Extracting daily market-wide rental availability snapshots for valuation and market analytics.
- Locating no-fee, pet-friendly apartments matching specific bedroom counts and move-in target dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/streeteasy/rental-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `amenities` | array<string> | No | Must-have amenities. |
| `areas` | array<string> | No | StreetEasy areas by slug (astoria, upper-west-side, uws, hudson-yards, brooklyn), display name (Upper West Side) or numeric id. Defaults to all NYC when no area, url, building or zip_code is given. |
| `available_by` | string | No | Only units available on or before this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `available_from` | string | No | Only units available on or after this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `building` | string | No | Restrict to one building by slug (the-eugene) or numeric id. |
| `keywords` | string | No | Words StreetEasy matches against listing descriptions. |
| `max_beds` | number | No | Max beds. |
| `max_price` | number | No | Monthly rent, USD. |
| `max_sqft` | number | No | Max sqft. |
| `min_baths` | number | No | Min baths. |
| `min_beds` | number | No | 0 is a studio. |
| `min_price` | number | No | Monthly rent, USD. |
| `min_sqft` | number | No | Min sqft. |
| `page` | number | No | 1-based page. Defaults to 1. |
| `per_page` | number | No | Defaults to 50. |
| `pets_allowed` | boolean | No | Only true filters; false is the same as omitting it. |
| `sort` | string | No | Defaults to newest. |
| `url` | string | No | A plain area search URL, https://streeteasy.com/for-rent/<area>. Give filters as fields; URLs with filter segments are rejected. Pattern: ^https?://(www\.)?streeteasy\.com/for-rent/. |
| `zip_code` | string | No | Pattern: ^\d{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "areas": [
    {
      "borough": null,
      "id": 1,
      "name": "All NYC",
      "slug": "nyc"
    }
  ],
  "currency": "USD",
  "has_next_page": true,
  "next_page": 2,
  "observed_at_ms": 1798436893672,
  "page": 1,
  "per_page": 50,
  "results": [
    {
      "area": "East Flatbush",
      "available_at": "2026-12-28",
      "beds": 2,
      "building_type": "TWOFAMILY",
      "full_baths": 1,
      "furnished": false,
      "half_baths": 0,
      "latitude": 40.65057,
      "listed_by": "DV Allen Real Estate Services",
      "listing_id": "5227361",
      "longitude": -73.934814,
      "months_free": null,
      "net_effective_price": null,
      "no_fee": false,
      "photo_url": "https://photos.zillowstatic.com/fp/549b12b31b19a89994b29ee56bc7c32d-se_large_800_400.webp",
      "price": 2800,
      "sqft": null,
      "status": "ACTIVE",
      "street": "453 East 45th Street",
      "unit": "2",
      "url": "https://streeteasy.com/building/453-east-45-street-brooklyn/2"
    }
  ],
  "total_count": 14153,
  "total_pages": 22
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].listing_id` | Unique numeric identifier for the rental listing. |
| `results[].price` | Advertised monthly rent in USD. |
| `results[].beds` | Number of bedrooms in the unit, where 0 denotes a studio. |
| `results[].sqft` | Total floor area of the rental unit in square feet, or null when omitted by the broker. |
| `results[].available_at` | The date the unit becomes available for move-in, formatted as YYYY-MM-DD. |
| `results[].no_fee` | Boolean flag indicating whether the listing does not require a broker fee. |
| `results[].listed_by` | Name of the brokerage or property management firm marketing the unit. |
| `has_next_page` | Boolean flag indicating whether more listings match the search criteria on subsequent pages. |
| `total_count` | Total number of active listings matching the supplied search criteria. |

### Notes

- Pagination is 1-based using `page` and returns up to 500 listings per page via `per_page` (defaults to 50).
- Availability window filters `available_from` and `available_by` require dates in `YYYY-MM-DD` format.
- For detailed fee schedules, unit amenities, and full descriptions of a single unit, use [streeteasy/rental-listing](rental-listing.md).
- For property-level management contacts, building amenities, and past sales or rental records, use [streeteasy/building](building.md).
- Data comes from StreetEasy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/streeteasy/rental-search.json`](../../../catalog/models/streeteasy/rental-search.json) · Store page: https://www.sandbase.ai/model/streeteasy/rental-search
