# Auction.com Search Listings API: pricing, parameters and code examples

`auction/search-listings` · data API · Auction.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auction-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auction%2Fsearch-listings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding auction properties in an area; listing sold (closed) auctions with winning bids; locating a listing_id for get_listing, get_valuation or get_auction_status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fsearch-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fsearch-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auction/search-listings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auction/search-listings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auction/search-listings", {});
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
	result, err := c.Run(ctx, "auction/search-listings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auction/search-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit ZIP code. Pattern: ^[0-9]{5}$.  |
| `city` | string |  | City name, for example Atlanta. Combine with state.  |
| `sort` | string |  | Site sort keys: auction date (default), newly added, price low-high / high-low, sqft low-high / high-low, recommended.  |
| `limit` | number |  | Page size.  |
| `query` | string |  | Free text (address, ZIP, city) sent to the site's search box filter.  |
| `state` | string |  | Two-letter US state code, for example GA. Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | County name without the word County, for example Miami-Dade. Combine with state.  |
| `offset` | number |  | Continuation: pass next_offset from the previous page.  |
| `beds_min` | number |  | Beds min.  |
| `sqft_max` | number |  | Sqft max.  |
| `sqft_min` | number |  | Sqft min.  |
| `baths_min` | number |  | Baths min.  |
| `price_max` | number |  | USD  |
| `price_min` | number |  | USD  |
| `asset_type` | array |  | Asset classes (site filter 'Asset type').  |
| `listing_type` | array |  | Listing states to include. closed means sold. Defaults to ["active"].  |
| `property_type` | array |  | Property type.  |
| `auction_format` | string |  | Auction format.  |
| `year_built_min` | number |  | Year built min.  |

## Details

This API returns a paginated list of residential real estate auction cards, containing property specifications, auction schedules, and current bid metrics. It accepts optional geographic filters such as state, city, county, or ZIP code, as well as property dimensions, price boundaries, asset types, and auction formats.

### Use cases

- Locate active foreclosure and bank-owned property auctions within a specified city or ZIP code.
- Retrieve historical closed auctions to evaluate past winning bids in a local market.
- Filter available real estate inventory by physical criteria such as minimum bedrooms, square footage, and build year.
- Collect listing identifiers to query detailed property data using the get-listing endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auction/search-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset_type` | array<string> | No | Asset classes (site filter 'Asset type'). |
| `auction_format` | string | No | Auction format. |
| `baths_min` | number | No | Baths min. |
| `beds_min` | number | No | Beds min. |
| `city` | string | No | City name, for example Atlanta. Combine with state. |
| `county` | string | No | County name without the word County, for example Miami-Dade. Combine with state. |
| `limit` | number | No | Page size. |
| `listing_type` | array<string> | No | Listing states to include. closed means sold. Defaults to ["active"]. |
| `offset` | number | No | Continuation: pass next_offset from the previous page. |
| `price_max` | number | No | USD |
| `price_min` | number | No | USD |
| `property_type` | array<string> | No | Property type. |
| `query` | string | No | Free text (address, ZIP, city) sent to the site's search box filter. |
| `sort` | string | No | Site sort keys: auction date (default), newly added, price low-high / high-low, sqft low-high / high-low, recommended. |
| `sqft_max` | number | No | Sqft max. |
| `sqft_min` | number | No | Sqft min. |
| `state` | string | No | Two-letter US state code, for example GA. Pattern: ^[A-Za-z]{2}$. |
| `year_built_min` | number | No | Year built min. |
| `zip` | string | No | Five-digit ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "US",
  "currency": "USD",
  "filters": {
    "limit": 20,
    "listing_type": "active",
    "offset": 0,
    "sort": "auction_date_order",
    "version": 1
  },
  "limit": 20,
  "listings": [
    {
      "address": {
        "city": "MAPLE HEIGHTS",
        "county": "Cuyahoga",
        "lines": [
          "21502 Franklin Rd"
        ],
        "postal_code": "44137",
        "state": "OH",
        "street": "21502 FRANKLIN RD"
      },
      "asset_type": "FORECLOSURE",
      "auction": {
        "end_date": null,
        "is_online": false,
        "start_date": "2026-12-28T08:00:00Z",
        "starting_bid": null
      },
      "bathrooms": 1,
      "bedrooms": 2,
      "bidding": null,
      "coordinates": {
        "lat": 41.4208024,
        "lon": -81.5289206
      },
      "currency": "USD",
      "event_code": "E-32806B",
      "listing_id": "2283220",
      "listing_status": "SALE_PENDING",
      "listing_status_group": "ACTIVE",
      "listing_status_label": "Dec 28",
      "lot_size_acres": 0.13,
      "marketing_tags": [
        "UTRY"
      ],
      "occupancy_status": "OCCUPIED",
      "primary_photo": "https://adc-tenbox-prod.imgix.net/resi/propertyImages/1432091/5170045ord00875019_1.v1.jpeg?auto=compress,format",
      "product_type": "TRUSTEE",
      "property_id": "1432091",
      "square_footage": 720,
      "structure_type": "SINGLE_FAMILY_HOME",
      "structure_type_group": "SINGLE_FAMILY",
      "url": "https://www.auction.com/details/21502-franklin-rd-maple-heights-oh-2283220",
      "urn": "adc:listing:2283220",
      "valuation": null,
      "year_built": 1947
    }
  ],
  "next_offset": 20,
  "observed_at_ms": 1798474163390,
  "offset": 0,
  "total_count": 19806
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listings[].listing_id` | Unique string identifier for the listing. |
| `listings[].listing_status` | Current lifecycle status of the listing, such as SALE_PENDING or AUCTION_IN_PROGRESS. |
| `listings[].asset_type` | Asset classification category, such as FORECLOSURE or BANK_OWNED. |
| `listings[].auction.start_date` | Auction opening timestamp in ISO 8601 UTC format. |
| `listings[].auction.starting_bid` | Initial opening bid amount in USD, or null if not yet determined. |
| `listings[].bidding.current_highest_bid` | Highest recorded bid amount in USD for an active auction segment, or null if unavailable. |
| `listings[].address.lines` | Array of formatted address lines containing street, city, state, and county information. |
| `listings[].square_footage` | Total finished interior area of the property measured in square feet. |
| `next_offset` | Integer offset value to supply in the offset parameter for retrieving the subsequent page of results. |
| `total_count` | Total number of property records matching the submitted query parameters across all pages. |

### Notes

- Pagination uses offset tracking; supply the value from next_offset to the offset request parameter to retrieve subsequent pages.
- Location queries using city or county must be paired with a two-letter US state code in the state parameter.
- The listing_type parameter defaults to active listings, but can be set to closed to retrieve completed auctions.
- Use the listing_id from any search result to retrieve full property details via [auction/get-listing](get-listing.md) or live bidding states via [auction/get-auction-status](get-auction-status.md).
- Data comes from Auction.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auction/search-listings.json`](../../../catalog/models/auction/search-listings.json) · Store page: https://www.sandbase.ai/model/auction/search-listings
