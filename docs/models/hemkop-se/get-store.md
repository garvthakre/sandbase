# Hemköp Store Details API: pricing, parameters and code examples

`hemkop-se/get-store` · data API · Hemköp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hemk-p.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hemkop-se%2Fget-store#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details for a store id from search_stores.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fget-store#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fget-store#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hemkop-se/get-store", "store_id": "4798"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hemkop-se/get-store', {'store_id': '4798'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hemkop-se/get-store", {
  "store_id": "4798"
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
	result, err := c.Run(ctx, "hemkop-se/get-store", sandbase.Params{
		"store_id": "4798",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hemkop-se/get-store` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `store_id` | string | yes | Store id such as 4798. Pattern: ^[0-9]{1,8}$.  |

## Details

Returns profile and operational details for a single Hemköp store, including contact information, geographic coordinates, opening hours, and fulfillment fees. It requires a numeric store ID.

### Use cases

- Displaying store contact details and weekly opening hours on a retail locator page.
- Mapping Hemköp locations on an interactive map using geographic coordinates.
- Checking whether a specific store supports click-and-collect or online grocery delivery.
- Accessing the direct link to a branch's current promotional flyer PDF.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hemkop-se/get-store" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"store_id": "4798"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `store_id` | string | Yes | Store id such as 4798. Pattern: ^[0-9]{1,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "email": "info.alfta@hemkop.se",
    "formatted": "Västanågatan 3, 822 31 Alfta",
    "line1": "Västanågatan 3",
    "phone": "0271-55230",
    "postal_code": "822 31",
    "town": "Alfta"
  },
  "click_and_collect": true,
  "country": "SE",
  "currency": "SEK",
  "customer_service_email": "ehandel@hemkop.se",
  "customer_service_phone": "0771-55 44 00",
  "delivery_cost": "79 kr",
  "flyer_url": "https://hemkop.eo.se/hkp/4798.pdf",
  "franchise_store": true,
  "free_delivery_threshold": "1 900 kr",
  "language": "sv",
  "latitude": 61.3461,
  "longitude": 16.0543,
  "name": "Hemköp Alfta Västanågatan",
  "observed_at_ms": 1798474471425,
  "offers_url": "https://www.hemkop.se/erbjudanden/4798",
  "online_store": true,
  "open": true,
  "opening_hours": [
    "Mån 08:00-21:00"
  ],
  "pickup_in_store_cost": "0 kr",
  "special_opening_hours": [],
  "store_id": "4798"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `store_id` | Unique numeric identifier for the store as a string. |
| `name` | Full display name of the Hemköp store location. |
| `address.formatted` | Complete street address, postal code, and town as a single string. |
| `latitude` | Geographic latitude of the store in decimal degrees. |
| `longitude` | Geographic longitude of the store in decimal degrees. |
| `opening_hours[]` | Regular schedule entry for a day of the week, formatted in Swedish (for example, 'Mån 08:00-21:00'). |
| `click_and_collect` | Boolean flag indicating whether the store offers in-store order pickup. |
| `delivery_cost` | Standard delivery fee as a formatted text string including currency. |
| `flyer_url` | Direct URL to the current store promotional flyer in PDF format. |

### Notes

- The `store_id` parameter must be a numeric string between 1 and 8 digits matching the pattern ^[0-9]{1,8}$.
- Store IDs can be discovered by searching by location using [hemkop-se/search-stores](search-stores.md).
- Pricing fields such as `delivery_cost` and `free_delivery_threshold` are provided as preformatted strings rather than raw numeric values.
- To view current sales and discounts for a retrieved store, query [hemkop-se/list-store-offers](list-store-offers.md).
- Data comes from Hemköp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hemkop-se/get-store.json`](../../../catalog/models/hemkop-se/get-store.json) · Store page: https://www.sandbase.ai/model/hemkop-se/get-store
