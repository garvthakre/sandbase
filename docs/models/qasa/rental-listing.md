# Qasa Swedish rentals Rental Listing API: pricing, parameters and code examples

`qasa/rental-listing` · data API · Qasa Swedish rentals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/qasa-swedish-rentals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=qasa%2Frental-listing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a Swedish rental listing by ID, including rent and service fee, source UTC dates, description, amenities and photos.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=qasa%2Frental-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=qasa%2Frental-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "qasa/rental-listing", "id": "1463285"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('qasa/rental-listing', {'id': '1463285'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("qasa/rental-listing", {
  "id": "1463285"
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
	result, err := c.Run(ctx, "qasa/rental-listing", sandbase.Params{
		"id": "1463285",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/qasa/rental-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Pattern: ^[0-9]{1,15}$.  |

## Details

This API retrieves full details for a specific Swedish rental listing on Qasa using its numeric listing identifier. It returns property characteristics, pricing, tenant fees, rental duration terms, amenities, location details, and photo URLs.

### Use cases

- Display detailed property specifications and photos for a specific Swedish rental listing.
- Monitor rental pricing and tenant base fee changes on targeted properties over time.
- Verify rental duration availability, start dates, and lease extension conditions.
- Ingest property traits such as furnishing status and pet policies into a housing database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/qasa/rental-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "1463285"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Pattern: ^[0-9]{1,15}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability_note": "Public listing snapshot; dates and status do not confirm occupancy or ability to sign. Source dates are UTC timestamps.",
  "bedroomCount": 1,
  "corporateHome": false,
  "currency": "SEK",
  "description": "Bostadsrätt med radhuskänsla på lilla munkebäcksgatan uthyres.\nEgen altan som går ner till föreningens inhängnade gräsmatta på baksidan. \nKök nyrenoverat och...",
  "duration": {
    "endOptimal": "2027-01-23T00:00:00Z",
    "endUfn": false,
    "possibilityOfExtension": false,
    "startAsap": false,
    "startOptimal": "2026-11-01T00:00:00Z"
  },
  "firsthand": false,
  "id": "1463285",
  "location": {
    "countryCode": "SE",
    "locality": "Göteborg",
    "postalCode": "416 72",
    "route": "Lilla Munkebäcksgatan"
  },
  "observed_at_ms": 1798473111231,
  "publishedAt": "2026-09-15T19:27:06Z",
  "rent": 8300,
  "roomCount": 1,
  "seniorHome": false,
  "shared": false,
  "source_url": "https://qasa.com/se/en/home/1463285",
  "squareMeters": 32,
  "status": "rented_out",
  "studentHome": false,
  "tenantBaseFee": 493,
  "tenantCount": 2,
  "traits": [
    {
      "detail": "partially_furnished",
      "type": "furniture"
    }
  ],
  "type": "apartment",
  "uploads": [
    {
      "type": "home_picture",
      "url": "https://qasa-static-prod.s3-eu-west-1.amazonaws.com/img/cf36b5a5e78e2de6133f454d0029d1c3c267acbabd4f5dac8a2d5b01416b2f7e.jpg"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numerical identifier of the rental listing. |
| `rent` | The monthly rental price, denominated in the specified currency (SEK). |
| `tenantBaseFee` | The additional base service fee charged to the tenant, denominated in SEK. |
| `squareMeters` | The total living area of the property in square meters. |
| `duration.startOptimal` | The preferred lease start date formatted as an ISO 8601 UTC timestamp. |
| `duration.endOptimal` | The preferred lease end date formatted as an ISO 8601 UTC timestamp. |
| `location.locality` | The city or municipality where the rental unit is located. |
| `traits[].type` | The category of an amenity or condition, such as furniture, pets, or washing facilities. |
| `uploads[].url` | The public web URL pointing to an uploaded image of the property. |

### Notes

- The request parameter `id` must be a string consisting of 1 to 15 digits.
- All listing dates, such as `publishedAt` and duration thresholds, are represented as UTC timestamps.
- You can discover valid listing IDs by searching listings using [qasa/rental-search](rental-search.md).
- Data comes from Qasa Swedish rentals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/qasa/rental-listing.json`](../../../catalog/models/qasa/rental-listing.json) · Store page: https://www.sandbase.ai/model/qasa/rental-listing
