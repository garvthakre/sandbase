# OpenRent UK Rental Property Listings Get Listing API: pricing, parameters and code examples

`openrent-co-uk/get-listing` · data API · OpenRent UK Rental Property Listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openrent-uk-rental-property-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openrent-co-uk%2Fget-listing#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking live rent, availability (let agreed status), bedrooms, furnishing, and summary for a known OpenRent property ID or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openrent-co-uk%2Fget-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openrent-co-uk%2Fget-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openrent-co-uk/get-listing", "property_id": 3152080}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openrent-co-uk/get-listing', {'property_id': 3152080})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openrent-co-uk/get-listing", {
  "property_id": 3152080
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
	result, err := c.Run(ctx, "openrent-co-uk/get-listing", sandbase.Params{
		"property_id": 3152080,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openrent-co-uk/get-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | OpenRent property URL (e.g. https://www.openrent.co.uk/property-to-rent/london/5-bed-end-terrace-findon-road-w12/532548).  |
| `property_id` | number |  | Numeric OpenRent property ID (e.g. 532548).  |

## Details

The OpenRent UK Rental Property Listings Get Listing API retrieves complete listing details for a specific rental property on OpenRent. It accepts either a numeric property ID or a canonical OpenRent property URL as input. The response provides core property attributes, pricing, availability status, and media links.

### Use cases

- Verify whether a known rental listing has been marked as let agreed.
- Monitor weekly and monthly price updates on tracked rental properties.
- Extract bedroom, bathroom, and furnishing specifications for internal property records.
- Retrieve the primary image and full description text for a specific property profile.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openrent-co-uk/get-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"property_id": 3152080}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `property_id` | number | No | Numeric OpenRent property ID (e.g. 532548). |
| `url` | string | No | OpenRent property URL (e.g. https://www.openrent.co.uk/property-to-rent/london/5-bed-end-terrace-findon-road-w12/532548). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "listing": {
    "bathrooms": 1,
    "bedrooms": 3,
    "city": null,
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
    "url": "https://www.openrent.co.uk/3152080"
  },
  "url": "https://www.openrent.co.uk/3152080"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listing.id` | The unique numeric identifier for the OpenRent property listing. |
| `listing.rent_per_month` | The monthly rental price as an integer in GBP. |
| `listing.rent_per_week` | The weekly rental price calculated as a floating-point number in GBP. |
| `listing.let_agreed` | A boolean indicating whether a tenancy agreement has already been accepted for the property. |
| `listing.bedrooms` | The total number of bedrooms available in the property. |
| `listing.bathrooms` | The total number of bathrooms available in the property. |
| `listing.furnishing` | The furnishing state of the rental, such as 'Furnished'. |
| `listing.postcode_district` | The outward code or district of the property's UK postcode, such as 'SW11'. |
| `listing.details[]` | Summary text tags highlighting key features like bedroom count, bathroom count, and furnishing state. |
| `listing.image_url` | The direct URL to the primary display photograph for the listing. |

### Notes

- You must provide either 'property_id' as a number or 'url' as a string to retrieve property details.
- Fields like 'city' may return null if the location is defined only by district or postcode.
- To discover IDs for listings across specific geographic areas, use the [openrent-co-uk/search-listings](search-listings.md) API.
- Data comes from OpenRent UK Rental Property Listings and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openrent-co-uk/get-listing.json`](../../../catalog/models/openrent-co-uk/get-listing.json) · Store page: https://www.sandbase.ai/model/openrent-co-uk/get-listing
