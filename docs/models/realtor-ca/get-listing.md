# REALTOR.ca Property Details API: pricing, parameters and code examples

`realtor-ca/get-listing` · data API · REALTOR.ca · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/realtor-ca.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=realtor-ca%2Fget-listing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_listings (or from a pasted REALTOR.ca listing URL) to read the full description, the Property Summary / Building / Land tables and all photos of one listing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=realtor-ca%2Fget-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=realtor-ca%2Fget-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "realtor-ca/get-listing", "listing_id": "30465446"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('realtor-ca/get-listing', {'listing_id': '30465446'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("realtor-ca/get-listing", {
  "listing_id": "30465446"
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
	result, err := c.Run(ctx, "realtor-ca/get-listing", sandbase.Params{
		"listing_id": "30465446",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/realtor-ca/get-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A REALTOR.ca listing URL (`https://www.realtor.ca/real-estate/{id}/{slug}` or `/immobilier/{id}/{slug}`).  |
| `listing_id` | string |  | REALTOR.ca property id (the number after `/real-estate/`). Exactly one of `listing_id` or `url`. Pattern: ^[0-9]{5,12}$.  |

## Details

The REALTOR.ca Get Listing API retrieves complete property detail records including pricing, descriptions, structured feature tables, coordinates, and high-resolution photo URLs for a single Canadian listing. It requires either a numeric REALTOR.ca property ID or a full REALTOR.ca listing URL. Use this endpoint to view deep listing specifications found after executing a broader search.

### Use cases

- Load complete listing specifications, including square footage and room counts, for a detailed property profile page.
- Retrieve high-resolution image galleries for individual real estate properties by listing ID.
- Extract structured summary tables covering building attributes, amenities, and community features.
- Monitor active listing status, price changes, and scheduled open houses for a targeted MLS number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/realtor-ca/get-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "30465446"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | string | No | REALTOR.ca property id (the number after `/real-estate/`). Exactly one of `listing_id` or `url`. Pattern: ^[0-9]{5,12}$. |
| `url` | string | No | A REALTOR.ca listing URL (`https://www.realtor.ca/real-estate/{id}/{slug}` or `/immobilier/{id}/{slug}`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Toronto (Church-Yonge Corridor)",
    "postal_code": "M5B1M4",
    "province": "Ontario",
    "text": "3005 - 197 YONGE STREET, Toronto (Church-Yonge Corridor), Ontario M5B1M4"
  },
  "agent_id": "1408964",
  "bathrooms": "1",
  "bedrooms": "2",
  "building_amenities": "Storage - Locker",
  "building_type": "Apartment",
  "category": "Single Family > Apartment",
  "community_features": "Pets Allowed With Restrictions",
  "description": "Bright And Spacious Corner Junior 2 bedrooms according to the Builder. Each bedroom with window. Best Southeast Exposure To CN Tower And Lake View. Higher Le...",
  "details": [
    {
      "group": null,
      "label": "Property Type",
      "section": "Property Summary",
      "value": "Single Family"
    }
  ],
  "has_open_house": false,
  "interior_size": "55.7414 m2",
  "land_size": null,
  "lat": 43.6533394,
  "listing_id": "30465446",
  "lng": -79.3795399,
  "mls_number": "C14136190",
  "observed_at_ms": 1798442095750,
  "parking_type": "No Garage",
  "photo_count": 13,
  "photos": [
    "https://cdn.realtor.ca/listings/TS639290933405300000/reb82/highres/0/c14136190_1.jpg"
  ],
  "price": {
    "amount": 548000,
    "currency": "CAD",
    "period": null,
    "text": "$548,000"
  },
  "property_type": "Single Family",
  "province_code": "ON",
  "status": "active",
  "storeys": null,
  "title": "3005 - 197 YONGE STREET, Toronto (Church-Yonge Corridor), Ontario M5B1M4",
  "transaction": "sale",
  "url": "https://www.realtor.ca/real-estate/30465446/3005-197-yonge-street-toronto-church-yonge-corridor",
  "zoning": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listing_id` | The unique REALTOR.ca property identifier as a string of digits. |
| `mls_number` | The official Multiple Listing Service (MLS) tracking code for the property. |
| `price.amount` | The listing price expressed as an integer in the currency specified by price.currency. |
| `address.text` | The full formatted street address, including unit number, city, province, and postal code. |
| `lat` | The latitude coordinate of the property location in decimal degrees. |
| `lng` | The longitude coordinate of the property location in decimal degrees. |
| `details[]` | An array of structured metadata items grouped by section, such as Property Summary or Building. |
| `details[].label` | The field name for the structured detail entry, such as 'Building Type' or 'Square Footage'. |
| `photos[]` | A list of CDN image URLs linking directly to high-resolution listing photos. |
| `has_open_house` | A boolean indicating whether an upcoming open house is scheduled for the property. |

### Notes

- Requests require exactly one identifier: either `listing_id` (a 5 to 12 digit string) or `url` (a full REALTOR.ca listing URL).
- Coordinates (`lat` and `lng`) and structured specifications may return null if not provided in the original listing.
- To discover listing IDs across geographic areas or municipalities, use [realtor-ca/search-listings](search-listings.md).
- Data comes from REALTOR.ca and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/realtor-ca/get-listing.json`](../../../catalog/models/realtor-ca/get-listing.json) · Store page: https://www.sandbase.ai/model/realtor-ca/get-listing
