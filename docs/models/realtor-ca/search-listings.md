# REALTOR.ca Search Listings API: pricing, parameters and code examples

`realtor-ca/search-listings` · data API · REALTOR.ca · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/realtor-ca.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=realtor-ca%2Fsearch-listings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery of Canadian for-sale or rental listings by city, neighbourhood, map area or MLS number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=realtor-ca%2Fsearch-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=realtor-ca%2Fsearch-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "realtor-ca/search-listings", "geo_id": "g30_dpz89rm7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('realtor-ca/search-listings', {'geo_id': 'g30_dpz89rm7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("realtor-ca/search-listings", {
  "geo_id": "g30_dpz89rm7"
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
	result, err := c.Run(ctx, "realtor-ca/search-listings", sandbase.Params{
		"geo_id": "g30_dpz89rm7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/realtor-ca/search-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page. The source serves at most 50 pages and 600 records per query (`page * page_size` may not exceed 600).  |
| `sort` | string |  | Site sort codes 6-D, 6-A, 1-A, 1-D.  |
| `bounds` | object |  | Map bounding box in WGS84 degrees (south, north, west, east).  |
| `geo_id` | string |  | A REALTOR.ca GeoId from resolve_location or an earlier search (e.g. `g30_dpz89rm7` for Toronto, ON). Pattern: ^g[0-9]{1,3}_[a-z0-9]{3,16}$.  |
| `beds_min` | number |  | Minimum bedrooms (BedRange `N-0`).  |
| `location` | string |  | Place name as typed on the site (`City, PR`, a neighbourhood, a region). Geocoded with the site's SubAreaSearch; the first match's GeoId is searched, or its map viewport when the site gives the place no GeoId. Exactly…  |
| `baths_min` | number |  | Minimum bathrooms (BathRange `N-0`).  |
| `page_size` | number |  | Rows per page (RecordsPerPage).  |
| `price_max` | number |  | Whole CAD; RentMax for `rent`, PriceMax otherwise.  |
| `price_min` | number |  | Whole CAD. For `rent` searches this is the monthly rent floor (RentMin), otherwise the asking price floor (PriceMin).  |
| `mls_number` | string |  | One MLS(R) number (`ReferenceNumber`), e.g. `C14136190`. Returns that listing's card when it is active. Pattern: ^[A-Za-z0-9]{3,20}$.  |
| `transaction` | string |  | `sale` (TransactionTypeId 2) or `rent` (3, residential rentals and commercial leases). Sold listings are behind sign-in on the site and are not available.  |
| `building_type` | string |  | Site building type (BuildingTypeId). Residential searches only.  |
| `property_type` | string |  | Site property type (PropertySearchTypeId). The first eight are the residential group (PropertyTypeGroupID 1), the rest the commercial group (2). Ignored for `mls_number` lookups.  |

## Details

This API retrieves active Canadian property listings for sale or rent from REALTOR.ca. Searches require exactly one geographic target—a location name, a REALTOR.ca GeoId, a bounding box, or an MLS number—alongside optional filters for price, building type, bedrooms, and bathrooms. Each response returns paginated summary listing cards containing pricing, address details, coordinates, agent information, and thumbnail photos.

### Use cases

- Discovering new residential or commercial real estate listings across a specific Canadian municipality or neighborhood.
- Monitoring rental price trends and unit availability within a targeted map bounding box.
- Retrieving the high-level summary card and listing status for a specific property via its MLS number.
- Powering real estate search interfaces that require filtering by bedroom count, bathroom count, and property classification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/realtor-ca/search-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"geo_id": "g30_dpz89rm7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `baths_min` | number | No | Minimum bathrooms (BathRange `N-0`). |
| `beds_min` | number | No | Minimum bedrooms (BedRange `N-0`). |
| `bounds` | object | No | Map bounding box in WGS84 degrees (south, north, west, east). |
| `building_type` | string | No | Site building type (BuildingTypeId). Residential searches only. |
| `geo_id` | string | No | A REALTOR.ca GeoId from resolve_location or an earlier search (e.g. `g30_dpz89rm7` for Toronto, ON). Pattern: ^g[0-9]{1,3}_[a-z0-9]{3,16}$. |
| `location` | string | No | Place name as typed on the site (`City, PR`, a neighbourhood, a region). Geocoded with the site's SubAreaSearch; the first match's GeoId is searched, or its map viewport when the site gives the place no GeoId. Exactly one of `location`, `geo_id`, `bounds` or `mls_number`. |
| `mls_number` | string | No | One MLS(R) number (`ReferenceNumber`), e.g. `C14136190`. Returns that listing's card when it is active. Pattern: ^[A-Za-z0-9]{3,20}$. |
| `page` | number | No | 1-based page. The source serves at most 50 pages and 600 records per query (`page * page_size` may not exceed 600). |
| `page_size` | number | No | Rows per page (RecordsPerPage). |
| `price_max` | number | No | Whole CAD; RentMax for `rent`, PriceMax otherwise. |
| `price_min` | number | No | Whole CAD. For `rent` searches this is the monthly rent floor (RentMin), otherwise the asking price floor (PriceMin). |
| `property_type` | string | No | Site property type (PropertySearchTypeId). The first eight are the residential group (PropertyTypeGroupID 1), the rest the commercial group (2). Ignored for `mls_number` lookups. |
| `sort` | string | No | Site sort codes 6-D, 6-A, 1-A, 1-D. |
| `transaction` | string | No | `sale` (TransactionTypeId 2) or `rent` (3, residential rentals and commercial leases). Sold listings are behind sign-in on the site and are not available. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bounds": null,
  "count": 25,
  "currency": "CAD",
  "max_records": 600,
  "mls_number": null,
  "next_cursor": "2",
  "observed_at_ms": 1798442095739,
  "page": 1,
  "page_size": 25,
  "property_type": "residential",
  "records": [
    {
      "address": {
        "line1": "2615 - 19 WESTERN BATTERY ROAD",
        "locality": "Toronto (Niagara), Ontario M6K3S4",
        "postal_code": "M6K3S4",
        "province": "Ontario",
        "text": "2615 - 19 WESTERN BATTERY ROAD, Toronto (Niagara), Ontario M6K3S4"
      },
      "agent": {
        "brokerage": {
          "name": "CENTURY 21 MYPRO REALTY",
          "organization_id": "286915",
          "url": "https://www.realtor.ca/office/firm/286915/century-21-mypro-realty-3000-highway-7-e-201-markham-ontario-l3r6e1"
        },
        "individual_id": "2193868",
        "name": "JEN TAI",
        "position": "Salesperson",
        "url": "https://www.realtor.ca/agent/2193868/jen-tai-3000-highway-7-e-201-markham-ontario-l3r6e1"
      },
      "amenities": "Security/Concierge, Exercise Centre, Visitor Parking, Storage - Locker",
      "amenities_nearby": "Beach, Park, Public Transit, Schools",
      "bathrooms": "2",
      "bedrooms": "2 + 1",
      "building_type": "Apartment",
      "inserted_at": "2026-12-28T04:23:16Z",
      "interior_size": "55.7414 m2",
      "land_size": null,
      "lat": 43.6396291,
      "listing_id": "30613441",
      "lng": -79.4114633,
      "mls_number": "C14275142",
      "ownership_type": "Condominium/Strata",
      "parking_spaces": "1",
      "parking_type": "Underground, Garage",
      "photos": [
        "https://cdn.realtor.ca/listings/TS639340105968400000/reb82/highres/2/c14275142_1.jpg"
      ],
      "price": {
        "amount": 675000,
        "currency": "CAD",
        "period": null,
        "text": "$675,000"
      },
      "property_type": "Single Family",
      "public_remarks": null,
      "status_id": "1",
      "storeys": null,
      "time_on_realtor": "2 hours ago",
      "transaction": "sale",
      "url": "https://www.realtor.ca/real-estate/30613441/2615-19-western-battery-road-toronto-niagara"
    }
  ],
  "resolved_location": {
    "geo_id": "g30_dpz89rm7",
    "lat": null,
    "lng": null,
    "name": "g30_dpz89rm7",
    "viewport": null
  },
  "sort": "newest",
  "total_pages": 24,
  "total_records": 7509,
  "transaction": "sale"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].listing_id` | Unique REALTOR.ca listing identifier string. |
| `records[].mls_number` | Listing reference number assigned by the local real estate board. |
| `records[].price.amount` | Total purchase price or rental rate expressed as an integer in the listing currency. |
| `records[].interior_size` | Total interior floor area reported as a string, typically in square meters. |
| `records[].lat` | Latitude of the property in decimal degrees (WGS84). |
| `records[].lng` | Longitude of the property in decimal degrees (WGS84). |
| `records[].inserted_at` | Timestamp indicating when the listing was first indexed, formatted as an ISO 8601 UTC date-time string. |
| `records[].agent.brokerage.name` | Name of the brokerage representing the seller or landlord. |
| `next_cursor` | Page indicator to pass back into the page parameter to retrieve the next set of results. |
| `total_records` | Total number of listings matching the search criteria across all pages. |

### Notes

- Exactly one location query parameter must be provided: location, geo_id, bounds, or mls_number; use [realtor-ca/resolve-location](resolve-location.md) to convert a place name into a GeoId or bounding box.
- A single query is capped at 50 pages and 600 records total (page * page_size <= 600); narrow your geographic or price filters if a search exceeds these bounds.
- For full property descriptions, comprehensive attribute tables, and high-resolution photo sets, pass the resulting identifier to [realtor-ca/get-listing](get-listing.md).
- Data comes from REALTOR.ca and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/realtor-ca/search-listings.json`](../../../catalog/models/realtor-ca/search-listings.json) · Store page: https://www.sandbase.ai/model/realtor-ca/search-listings
