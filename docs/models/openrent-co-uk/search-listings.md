# OpenRent UK Rental Property Listings Search Listings API: pricing, parameters and code examples

`openrent-co-uk/search-listings` · data API · OpenRent UK Rental Property Listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openrent-uk-rental-property-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openrent-co-uk%2Fsearch-listings#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding available flats, houses, studios, or rooms to rent across UK cities and postcode districts on OpenRent.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openrent-co-uk%2Fsearch-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openrent-co-uk%2Fsearch-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openrent-co-uk/search-listings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openrent-co-uk/search-listings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openrent-co-uk/search-listings", {});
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
	result, err := c.Run(ctx, "openrent-co-uk/search-listings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openrent-co-uk/search-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum listings to return (default 10, max 20).  |
| `query` | string |  | Optional keyword matched against listing city, address slug, or title.  |
| `bedrooms` | number |  | Optional exact bedroom count filter (0 matches studio flats).  |
| `location` | string |  | City, town, borough, or UK postcode district filter (e.g. 'london', 'manchester', 'sw15').  |
| `max_rent` | number |  | Optional maximum monthly rent in GBP.  |
| `min_rent` | number |  | Optional minimum monthly rent in GBP.  |
| `property_type` | string |  | Optional property type filter.  |
| `available_only` | boolean |  | When true, exclude listings marked as let agreed.  |

## Details

This API retrieves active UK rental listings from OpenRent with live pricing, property dimensions, and status details. It accepts optional search filters including geographic location, minimum and maximum monthly rent, bedroom counts, and availability status. All request parameters are optional, allowing broad searches or precise queries.

### Use cases

- Find available two-bedroom flats in a specific London postcode district within a defined monthly budget.
- Filter out let-agreed properties to show only actively rentable houses in Manchester.
- Search studio apartments by setting the bedroom parameter to zero.
- Monitor rental price rates across specific cities by querying listings by town name.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openrent-co-uk/search-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `available_only` | boolean | No | When true, exclude listings marked as let agreed. |
| `bedrooms` | number | No | Optional exact bedroom count filter (0 matches studio flats). |
| `limit` | number | No | Maximum listings to return (default 10, max 20). |
| `location` | string | No | City, town, borough, or UK postcode district filter (e.g. 'london', 'manchester', 'sw15'). |
| `max_rent` | number | No | Optional maximum monthly rent in GBP. |
| `min_rent` | number | No | Optional minimum monthly rent in GBP. |
| `property_type` | string | No | Optional property type filter. |
| `query` | string | No | Optional keyword matched against listing city, address slug, or title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "bathrooms": 1,
      "bedrooms": 4,
      "city": "ashington",
      "currency": "GBP",
      "description": "Lets Manage North East Ltd is delighted to present this lovely, modern 4-bed family home. The house comprises of:  Living r",
      "details": [
        "4 Beds"
      ],
      "furnishing": "Unfurnished",
      "id": 38095,
      "image_url": "https://imagescdn.openrent.co.uk/listings/38095/o_1k8r7s3v71daj18delr9n1mnkia.JPG_homepage.JPG",
      "is_featured": false,
      "is_multi_room": false,
      "is_new": false,
      "last_updated": "around 3 weeks ago",
      "let_agreed": false,
      "postcode_district": "NE63",
      "rent_per_month": 795,
      "rent_per_week": 183.46,
      "title": "4 Bed Terraced House, Beatrice St, NE63",
      "url": "https://www.openrent.co.uk/property-to-rent/ashington/4-bed-terraced-house-beatrice-st-ne63/38095"
    }
  ],
  "matched_in_index": 25000,
  "returned": 10,
  "total_indexed": 25000,
  "url": "https://www.openrent.co.uk/sitemap-listings-1.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique integer identifier for the OpenRent listing. |
| `items[].title` | Summary headline of the property, including bedroom count, property type, street, and postcode district. |
| `items[].rent_per_month` | Monthly rental price in GBP. |
| `items[].rent_per_week` | Weekly rental price equivalent in GBP. |
| `items[].postcode_district` | Outward code of the UK postcode where the property is located (e.g., NE63 or SL1). |
| `items[].bedrooms` | Number of bedrooms available, where 0 indicates a studio flat. |
| `items[].furnishing` | Furnishing state of the property, such as 'Unfurnished' or 'Furnishing at tenant choice'. |
| `items[].let_agreed` | Boolean indicating whether a tenancy agreement has already been accepted on the property. |
| `matched_in_index` | Total count of properties in the index that match the specified search criteria. |
| `returned` | Total number of listing objects returned in the current response. |

### Notes

- The 'limit' parameter controls page size with a default of 10 and a maximum value of 20.
- Set 'bedrooms' to 0 to specifically search for studio apartments.
- Use 'available_only' set to true to exclude listings marked with 'let_agreed' set to true.
- To look up full property details for an individual listing ID, use [openrent-co-uk/get-listing](get-listing.md).
- Data comes from OpenRent UK Rental Property Listings and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openrent-co-uk/search-listings.json`](../../../catalog/models/openrent-co-uk/search-listings.json) · Store page: https://www.sandbase.ai/model/openrent-co-uk/search-listings
