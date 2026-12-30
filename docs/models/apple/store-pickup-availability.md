# Apple Store Pickup Availability API: pricing, parameters and code examples

`apple/store-pickup-availability` · data API · Apple Store · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-store.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apple%2Fstore-pickup-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Checking where a stocked Apple product can be picked up.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fstore-pickup-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fstore-pickup-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apple/store-pickup-availability", "location": "台北", "part": "MHQK4TA/A", "storefront": "tw"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apple/store-pickup-availability', {'location': '台北', 'part': 'MHQK4TA/A', 'storefront': 'tw'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apple/store-pickup-availability", {
  "location": "台北",
  "part": "MHQK4TA/A",
  "storefront": "tw"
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
	result, err := c.Run(ctx, "apple/store-pickup-availability", sandbase.Params{
		"location": "台北",
		"part": "MHQK4TA/A",
		"storefront": "tw",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apple/store-pickup-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `part` | string | yes | Apple standard part number, e.g. MHQK4TA/A (Taiwan) or MHQK4LL/A (US). Pattern: ^[A-Z0-9]{4,12}/[A-Z]$.  |
| `location` | string | yes | City name or postal code in the storefront's language, e.g. 台北 or 10001.  |
| `storefront` | string | yes | Apple storefront path segment ('tw', 'us', ...). Pattern: ^[a-z]{2}$.  |

## Details

Returns retail store locations and same-day pickup availability for a standard Apple part number. Requests require a two-letter storefront code, an Apple part number, and a search location specified as a city name or postal code.

### Use cases

- Check whether a specific standard Apple device configuration is in stock for same-day store pickup.
- Compare pickup eligibility across multiple Apple retail stores within a metro area.
- Display Apple Store operating hours, street addresses, and contact details for nearby locations.
- Monitor stock availability changes for standard part numbers retrieved from catalog endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apple/store-pickup-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location": "台北", "part": "MHQK4TA/A", "storefront": "tw"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `location` | string | Yes | City name or postal code in the storefront's language, e.g. 台北 or 10001. |
| `part` | string | Yes | Apple standard part number, e.g. MHQK4TA/A (Taiwan) or MHQK4LL/A (US). Pattern: ^[A-Z0-9]{4,12}/[A-Z]$. |
| `storefront` | string | Yes | Apple storefront path segment ('tw', 'us', ...). Pattern: ^[a-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "location": "台北",
  "observed_at_ms": 1798473958312,
  "part": "MHQK4TA/A",
  "storefront": "tw",
  "stores": [
    {
      "address": {
        "line1": "Apple 台北 101",
        "line2": "信義區市府路 45 號",
        "line3": "台北 101 購物中心 1F",
        "postal_code": "110"
      },
      "availability": {
        "pickup_display": "available",
        "pickup_search_quote": "供貨 今天",
        "pickup_type": "店內取貨",
        "store_pick_eligible": true,
        "store_pickup_quote": "今天，地點： Apple 台北 101"
      },
      "city": "台北市",
      "country": "TW",
      "distance_text": "0.0 km",
      "email": "taipei101@apple.com",
      "hours": [
        {
          "days": "週一-週四, 週日",
          "times": "11:00 上午-9:30 下午"
        }
      ],
      "latitude": 25.033626,
      "longitude": 121.564215,
      "name": "台北 101",
      "phone": "0800020005",
      "store_number": "R713",
      "url": "https://www.apple.com/tw/retail/taipei101"
    }
  ],
  "stores_count_text": "2 stores found near 台北",
  "url": "https://www.apple.com/tw/shop/retail/pickup-message?pl=true&parts.0=MHQK4TA%2FA&location=%E5%8F%B0%E5%8C%97"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds representing when the store availability data was checked. |
| `stores[].store_number` | Unique Apple retail store identifier, such as R713. |
| `stores[].name` | Display name of the Apple retail store location. |
| `stores[].address.postal_code` | Postal code where the retail store is located. |
| `stores[].availability.pickup_display` | Current pickup status indicator, such as 'available'. |
| `stores[].availability.store_pick_eligible` | Boolean flag indicating if the product is eligible for in-store pickup at this location. |
| `stores[].distance_text` | Distance from the queried location to the store as a formatted string with units. |
| `stores[].hours[].times` | Store operating hours for the corresponding day range. |
| `stores[].latitude` | Geographic latitude coordinate of the retail store location. |
| `stores_count_text` | Summary string indicating the total number of retail stores matched near the target location. |

### Notes

- The `part` parameter only accepts standard base configuration part numbers matching `^[A-Z0-9]{4,12}/[A-Z]$`; custom configure-to-order builds are not supported.
- The `location` parameter must be provided in the native language or postal format of the selected `storefront` (e.g., '台北' for 'tw' or a zip code like '10001' for 'us').
- Standard part numbers for base models can be retrieved using [apple/mac-configurations](mac-configurations.md), while general store information can be queried via [apple/retail-stores](retail-stores.md).
- Data comes from Apple Store and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apple/store-pickup-availability.json`](../../../catalog/models/apple/store-pickup-availability.json) · Store page: https://www.sandbase.ai/model/apple/store-pickup-availability
