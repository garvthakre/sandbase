# Realtor.com Property Listings API: pricing, parameters and code examples

`realtor/listing-search` · data API · Realtor.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/realtor-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=realtor%2Flisting-search#inspect)

**Price:** variable (reference: $0.042) · **Modes:** sync

Search real estate listings on Realtor.com by location with optional filters for price, beds, baths, and property type. Returns normalized property details including address, list price, agent contact info, and media.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.042**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=realtor%2Flisting-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=realtor%2Flisting-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "realtor/listing-search", "location": "Austin, TX"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('realtor/listing-search', {'location': 'Austin, TX'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("realtor/listing-search", {
  "location": "Austin, TX"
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
	result, err := c.Run(ctx, "realtor/listing-search", sandbase.Params{
		"location": "Austin, TX",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/realtor/listing-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Maximum number of results to return (1-25, default 25). You are billed per result returned, so a lower limit costs less. range 1–25 |
| `bedsMin` | integer |  | Minimum number of bedrooms (e.g. 3). range 0– |
| `keyword` | string |  | Free-text keyword that must appear in the listing description (e.g. 'pool').  |
| `bathsMin` | integer |  | Minimum number of bathrooms (e.g. 2). range 0– |
| `location` | string | yes | City, ZIP code, neighborhood or state to search (e.g. Las Vegas, NV).  |
| `priceMax` | integer |  | Maximum listing price in USD (e.g. 750000). range 0– |
| `priceMin` | integer |  | Minimum listing price in USD (e.g. 250000). range 0– |
| `searchMode` | string |  | Listing type to search: for_sale or sold (e.g. for_sale). one of: `for_sale`, `sold`; default `"for_sale"` |
| `propertyTypes` | array |  | Filter by one or more property types; omit for all types (e.g. ["single_family", "townhomes"]).  |
| `searchStatuses` | array |  | Listing statuses to include in for_sale mode; omit for active For Sale + Ready to Build. Ignored in sold mode (e.g. ["for_sale", "pending"]).  |

## Details

This endpoint retrieves real estate property records matching geographic and property criteria from Realtor.com. Each result supplies data on listing prices, addresses, dimensions, bedroom and bathroom counts, broker contacts, and photo links. You provide a location string such as a city, neighborhood, or ZIP code, along with optional numeric ranges and status filters.

### Use cases

- Track active single-family home inventory across target ZIP codes.
- Identify recently sold residential lots within specific price ranges.
- Aggregate agent and broker contact information for local market analysis.
- Filter condominium listings that contain specific keywords like pool or patio.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/realtor/listing-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 3, "location": "Austin, TX"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `location` | string | Yes | City, ZIP code, neighborhood or state to search (e.g. Las Vegas, NV). |
| `limit` | integer | No | Maximum number of results to return (1-25, default 25). You are billed per result returned, so a lower limit costs less. |
| `bedsMin` | integer | No | Minimum number of bedrooms (e.g. 3). |
| `keyword` | string | No | Free-text keyword that must appear in the listing description (e.g. 'pool'). |
| `bathsMin` | integer | No | Minimum number of bathrooms (e.g. 2). |
| `priceMax` | integer | No | Maximum listing price in USD (e.g. 750000). |
| `priceMin` | integer | No | Minimum listing price in USD (e.g. 250000). |
| `searchMode` | string | No | Listing type to search: for_sale or sold (e.g. for_sale). |
| `propertyTypes` | array<string> | No | Filter by one or more property types; omit for all types (e.g. ["single_family", "townhomes"]). |
| `searchStatuses` | array<string> | No | Listing statuses to include in for_sale mode; omit for active For Sale + Ready to Build. Ignored in sold mode (e.g. ["for_sale", "pending"]). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "addressLine": "14812 Avery Ranch Blvd Apt 20",
        "agentEmail": "saekyungkim100@gmail.com",
        "agentName": "Sae Kim",
        "agentPhone": "(703) 303-5676",
        "baths": "3.0",
        "beds": 3,
        "brokerName": "Msa Realty, Llc",
        "city": "Austin",
        "country": "US",
        "county": "Williamson",
        "createdUtc": 1798500747,
        "description": "Location, location, location! Move-in ready 3-bedroom townhome-style condo in sought-after Avery Ranch! Enjoy an open living area with a fireplace, dining, a...",
        "garageSpaces": 2,
        "image": "http://ap.rdcpix.com/783aeac7fc3fd75873ed522b944a5a56l-m1948022299s.jpg",
        "images": [
          "http://ap.rdcpix.com/783aeac7fc3fd75873ed522b944a5a56l-m1948022299s.jpg"
        ],
        "latitude": 30.498342,
        "listingId": "3004832363",
        "longitude": -97.778308,
        "mlsName": "mls",
        "postalCode": "78717",
        "price": 399000,
        "pricePerSqft": 217,
        "propertyId": "8085485526",
        "propertyType": "condos",
        "sqft": 1836,
        "state": "TX",
        "status": "for_sale",
        "stories": 2,
        "tags": [
          "central_air"
        ],
        "taxAssessedValue": null,
        "title": "14812 Avery Ranch Blvd Apt 20",
        "updatedUtc": 1798504689,
        "url": "https://www.realtor.com/realestateandhomes-detail/14812-Avery-Ranch-Blvd-Apt-20_Austin_TX_78717_M80854-85526",
        "yearBuilt": 2005
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.items[].listingId` | Unique identifier for the property listing. |
| `data.items[].addressLine` | Street address of the property. |
| `data.items[].price` | Listing price of the property in USD. |
| `data.items[].beds` | Total count of bedrooms in the residence. |
| `data.items[].baths` | Total count of bathrooms in the residence. |
| `data.items[].sqft` | Interior living space measured in square feet. |
| `data.items[].agentName` | Full name of the designated listing agent. |
| `data.items[].images[]` | Web address of a listing photograph. |
| `data.items[].status` | Current listing state, such as for_sale. |
| `found` | Boolean flag indicating whether matching records were discovered. |

### Notes

- The location parameter accepts a city and state, neighborhood name, or postal code.
- The limit parameter accepts an integer from 1 to 25, defaulting to 25.
- The searchMode parameter switches between active market inventory (for_sale) and closed transactions (sold).
- Filtering by searchStatuses is evaluated only when searchMode is set to for_sale.

### Pricing

Billed at the data source's reported cost for the call, at most $0.042 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/realtor/listing-search.json`](../../../catalog/models/realtor/listing-search.json) · Store page: https://www.sandbase.ai/model/realtor/listing-search
