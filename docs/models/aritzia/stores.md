# Aritzia US Stores API: pricing, parameters and code examples

`aritzia/stores` · data API · Aritzia US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aritzia-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aritzia%2Fstores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find boutiques and their hours near a US location.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aritzia%2Fstores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aritzia%2Fstores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aritzia/stores", "postal_code": "10001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aritzia/stores', {'postal_code': '10001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aritzia/stores", {
  "postal_code": "10001"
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
	result, err := c.Run(ctx, "aritzia/stores", sandbase.Params{
		"postal_code": "10001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aritzia/stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `country` | string |  | Country.  |
| `language` | string |  | Language.  |
| `latitude` | number |  | Latitude.  |
| `longitude` | number |  | Longitude.  |
| `postal_code` | string |  | US ZIP code, e.g. 10001. Pattern: ^[0-9]{5}$.  |

## Details

The Aritzia US Stores API returns boutique locations, addresses, contact phone numbers, operating schedules, and calculated distances. It accepts a 5-digit US ZIP code or a latitude and longitude coordinate pair. Returned store IDs correspond to the physical store availability identifiers used across the storefront.

### Use cases

- Identify the closest Aritzia boutique and calculate distance for a user-provided ZIP code.
- Display weekly operating hours and telephone numbers on a store locator interface.
- Map user coordinates to store IDs to cross-reference with store pickup and inventory endpoints.
- Audit boutique closures and standard weekly hours across a metropolitan area.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aritzia/stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"postal_code": "10001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Country. |
| `language` | string | No | Language. |
| `latitude` | number | No | Latitude. |
| `longitude` | number | No | Longitude. |
| `postal_code` | string | No | US ZIP code, e.g. 10001. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 14,
  "country": "US",
  "language": "en",
  "latitude": null,
  "longitude": null,
  "observed_at_ms": 1798477522282,
  "postal_code": "10001",
  "stores": [
    {
      "address": "20 Hudson Yards, New York, New York, 10001, US",
      "distance": 0.33,
      "hours": [
        {
          "day": "Monday",
          "hours": "10:00 am - 9:00 pm"
        }
      ],
      "hours_html": "<div class=\"hours-block\">\r\n<div class=\"oh-display\"><span class=\"oh-display-days\">Monday:</span> <span class=\"oh-display-hours\">10:00 am - 9:00 pm</span></div...",
      "id": "2617",
      "image_url": "https://www.aritzia.com/on/demandware.static/-/Sites/default/dw36898e39/images/slot/storeImages/2021/hudson-yards-image.jpg",
      "is_closest": true,
      "name": "Hudson Yards",
      "phone": "(212) 564-2760"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of store locations returned in the search results. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the store records were retrieved. |
| `stores[].id` | Unique string identifier for the store, matching the store availability IDs used on the site. |
| `stores[].name` | Public name of the boutique location. |
| `stores[].address` | Full street address of the boutique, including street, city, state, postal code, and country. |
| `stores[].distance` | Distance in miles from the queried coordinates or postal code to the boutique. |
| `stores[].is_closest` | Boolean flag indicating whether this store is the closest location to the search input. |
| `stores[].phone` | Formatted telephone contact number for the store. |
| `stores[].hours[].day` | Day of the week for the scheduled operating hours. |
| `stores[].hours[].hours` | Operating hours interval (for example, '10:00 am - 9:00 pm') or 'CLOSED'. |

### Notes

- Queries must provide either a 5-digit US ZIP code matching the pattern ^[0-9]{5}$ in `postal_code` or a numeric `latitude` and `longitude` pair.
- When querying by `postal_code`, the top-level `latitude` and `longitude` fields in the response return as null.
- Store IDs returned in this endpoint can be used with product details retrieved via [aritzia/product](product.md) to evaluate local store availability.
- Data comes from Aritzia US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aritzia/stores.json`](../../../catalog/models/aritzia/stores.json) · Store page: https://www.sandbase.ai/model/aritzia/stores
