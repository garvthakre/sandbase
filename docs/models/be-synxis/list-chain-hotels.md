# SynXis booking engine (be.synxis.com) List Chain Hotels API: pricing, parameters and code examples

`be-synxis/list-chain-hotels` · data API · SynXis booking engine (be.synxis.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/synxis-booking-engine-be-synxis-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=be-synxis%2Flist-chain-hotels#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover hotel ids for a chain before calling get_availability, get_lead_rates or get_hotel.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=be-synxis%2Flist-chain-hotels#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=be-synxis%2Flist-chain-hotels#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "be-synxis/list-chain-hotels", "chain_id": "5154"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('be-synxis/list-chain-hotels', {'chain_id': '5154'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("be-synxis/list-chain-hotels", {
  "chain_id": "5154"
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
	result, err := c.Run(ctx, "be-synxis/list-chain-hotels", sandbase.Params{
		"chain_id": "5154",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/be-synxis/list-chain-hotels` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `seed` | number |  | Sort seed; keep it constant while paging.  |
| `locale` | string |  | Pattern: ^[a-z]{2}-[A-Z]{2}$.  |
| `chain_id` | string | yes | Pattern: ^[0-9]{1,8}$.  |
| `page_size` | number |  | Page size.  |
| `continuation` | string |  | Paging.Start offset returned as `continuation` by the previous page. Pattern: ^[0-9]{1,6}$.  |

## Details

This API returns a paginated list of hotels operating under a specific SynXis chain identifier, including property addresses, coordinates, direct booking URLs, contact info, and brand associations. It requires a numeric chain ID and supports optional pagination, locale, and sorting parameters.

### Use cases

- Discover active hotel IDs across a hotel group before querying rates or room availability.
- Map geographical coordinates and addresses for all properties in a specific hotel chain.
- Export direct booking URLs and property contact details for directory listings.
- Track operational status and brand classifications across a hotel portfolio.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/be-synxis/list-chain-hotels" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"chain_id": "5154"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chain_id` | string | Yes | Pattern: ^[0-9]{1,8}$. |
| `continuation` | string | No | Paging.Start offset returned as `continuation` by the previous page. Pattern: ^[0-9]{1,6}$. |
| `locale` | string | No | Pattern: ^[a-z]{2}-[A-Z]{2}$. |
| `page_size` | number | No | Page size. |
| `seed` | number | No | Sort seed; keep it constant while paging. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brands": [
    {
      "code": "DESIGN",
      "id": "28119",
      "name": "Design Hotels"
    }
  ],
  "chain_id": "5154",
  "chains": [
    {
      "code": "DESIGN",
      "id": "5154",
      "name": "Design Hotels Inc."
    }
  ],
  "continuation": "20",
  "count": 20,
  "hotels": [
    {
      "address": {
        "city": "Baltimore",
        "country": "United States",
        "country_code": "US",
        "lines": [
          "2 E. Read Street"
        ],
        "postal_code": "21202"
      },
      "booking_url": "https://be.synxis.com/?chain=5154&hotel=48339&level=hotel&locale=en-US",
      "brand_ids": [
        "28119"
      ],
      "contact": {
        "email": "info@hotelulysses.com",
        "phones": [
          {
            "number": "1-443-6828578",
            "type": "Voice1"
          }
        ],
        "website": "https://ash.world/hotels/ulysses/"
      },
      "hotel_id": "48339",
      "images": [
        "https://controlcenter-p1.synxis.com/hotel/48339/Images/Banner/banner-hotel-ulysses-sbe.jpg"
      ],
      "latitude": 39.29984,
      "longitude": -76.61545,
      "name": "Hotel Ulysses",
      "status": "Open"
    }
  ],
  "observed_at_ms": 1798441487073,
  "start": 0,
  "total": 400
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chain_id` | The numeric identifier of the hotel chain queried. |
| `total` | Total number of hotels associated with this chain ID. |
| `continuation` | Offset token to supply as the continuation parameter on the next page request. |
| `brands[].id` | Unique identifier for a brand under the chain. |
| `hotels[].hotel_id` | Unique numeric identifier for the hotel, used in downstream booking and rate endpoints. |
| `hotels[].name` | Official display name of the hotel property. |
| `hotels[].status` | Operational status of the hotel, such as Open. |
| `hotels[].address.country_code` | Two-letter ISO country code where the hotel is situated. |
| `hotels[].latitude` | Geographic latitude of the hotel in decimal degrees. |
| `hotels[].booking_url` | Direct URL to the property's page on the SynXis booking engine. |

### Notes

- The engine sorts hotels randomly by default; pass a fixed integer in the seed parameter to ensure stable ordering while paginating.
- Pagination is handled by passing the string value from continuation into the subsequent request's continuation parameter.
- Querying an unrecognized chain ID returns a not_found error.
- Use the retrieved hotel_id values to query property details in [be-synxis/get-hotel](get-hotel.md) or check rates in [be-synxis/get-lead-rates](get-lead-rates.md).
- Data comes from SynXis booking engine (be.synxis.com) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/be-synxis/list-chain-hotels.json`](../../../catalog/models/be-synxis/list-chain-hotels.json) · Store page: https://www.sandbase.ai/model/be-synxis/list-chain-hotels
