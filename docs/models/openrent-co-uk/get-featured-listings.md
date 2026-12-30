# OpenRent UK Rental Property Listings Get Featured Listings API: pricing, parameters and code examples

`openrent-co-uk/get-featured-listings` · data API · OpenRent UK Rental Property Listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openrent-uk-rental-property-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openrent-co-uk%2Fget-featured-listings#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing recently highlighted UK rental listings on OpenRent across major cities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openrent-co-uk%2Fget-featured-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openrent-co-uk%2Fget-featured-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openrent-co-uk/get-featured-listings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openrent-co-uk/get-featured-listings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openrent-co-uk/get-featured-listings", {});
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
	result, err := c.Run(ctx, "openrent-co-uk/get-featured-listings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openrent-co-uk/get-featured-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Optional city slug filter (e.g. 'london', 'manchester', 'birmingham').  |
| `limit` | number |  | Maximum featured listings to return (default 10, max 20).  |
| `available_only` | boolean |  | When true, exclude listings marked as let agreed.  |

## Details

This endpoint retrieves featured UK rental properties currently showcased on the OpenRent homepage, populated with core listing metadata, rent amounts, and location identifiers. It accepts optional filter parameters including an availability flag, a city slug, and a result limit. All requests return a list of featured property objects along with total count metadata.

### Use cases

- Displaying highlighted rental opportunities on a localized UK property portal.
- Sampling current rental price points across major UK cities for market analysis.
- Monitoring newly highlighted listings for tenant lead generation.
- Populating a discovery feed with active, verified rental housing options.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openrent-co-uk/get-featured-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `available_only` | boolean | No | When true, exclude listings marked as let agreed. |
| `city` | string | No | Optional city slug filter (e.g. 'london', 'manchester', 'birmingham'). |
| `limit` | number | No | Maximum featured listings to return (default 10, max 20). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "bathrooms": 1,
      "bedrooms": 3,
      "city": "london",
      "currency": "GBP",
      "description": "A well presented and light three bedroom home in the ever popular Shaftesbury Estate.  The property has an open plan double",
      "details": [
        "3 Beds"
      ],
      "furnishing": "Furnished",
      "id": 3152080,
      "image_url": "https://imagescdn.openrent.co.uk/listings/3152080/o_1kad071gp1hmsg80fhhlg16o35.JPG_homepage.JPG",
      "is_featured": false,
      "is_multi_room": false,
      "is_new": false,
      "last_updated": "around 6 days ago",
      "let_agreed": false,
      "postcode_district": "SW11",
      "rent_per_month": 4000,
      "rent_per_week": 923.08,
      "title": "3 Bed Terraced House, Eversleigh Road, SW11",
      "url": "https://www.openrent.co.uk/property-to-rent/london/3-bed-terraced-house-eversleigh-road-sw11/3152080"
    }
  ],
  "returned": 10,
  "total_featured": 40,
  "url": "https://www.openrent.co.uk/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | The unique numerical identifier for the OpenRent property listing. |
| `items[].title` | The headline title of the listing, including room count, property type, street, and postcode district. |
| `items[].city` | The lowercase city or locality slug where the property is located. |
| `items[].rent_per_month` | The monthly rental price expressed as a whole number in the currency defined by the currency field (e.g., GBP). |
| `items[].rent_per_week` | The weekly rental price calculated in the specified currency. |
| `items[].bedrooms` | The total number of bedrooms available in the property. |
| `items[].bathrooms` | The total number of bathrooms available in the property. |
| `items[].furnishing` | The furnishing state of the property, such as 'Furnished' or 'Unfurnished'. |
| `items[].let_agreed` | Boolean indicating whether a tenancy agreement has already been reached on the property. |
| `total_featured` | The total number of featured properties available matching the criteria on the platform. |

### Notes

- The limit parameter controls the number of items returned, defaulting to 10 with a maximum value of 20.
- Setting available_only to true removes properties where let_agreed is true from the response.
- Use [openrent-co-uk/get-listing](get-listing.md) to fetch full property descriptions, landlord requirements, and full photo galleries using the items[].id value.
- For wider property discovery across non-featured inventory, use [openrent-co-uk/search-listings](search-listings.md).
- Data comes from OpenRent UK Rental Property Listings and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openrent-co-uk/get-featured-listings.json`](../../../catalog/models/openrent-co-uk/get-featured-listings.json) · Store page: https://www.sandbase.ai/model/openrent-co-uk/get-featured-listings
