# Floor & Decor Store Details API: pricing, parameters and code examples

`flooranddecor/get-store` · data API · Floor & Decor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/floor-decor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flooranddecor%2Fget-store#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After find_stores, or when a store id is known from a /store/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Fget-store#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Fget-store#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flooranddecor/get-store", "store_id": "101"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flooranddecor/get-store', {'store_id': '101'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flooranddecor/get-store", {
  "store_id": "101"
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
	result, err := c.Run(ctx, "flooranddecor/get-store", sandbase.Params{
		"store_id": "101",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flooranddecor/get-store` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `store_id` | string | yes | Numeric store id as used in /store/{city}/{ST}/{zip}/{storeId} URLs and by find_stores (e.g. 101). Pattern: ^[0-9]{1,4}$.  |

## Details

The Floor & Decor Get Store API retrieves metadata for an individual store using its numeric identifier. It returns the store name, street address, geographic coordinates, weekly operating schedules, direct map URLs, and contact numbers.

### Use cases

- Displaying weekly store hours and location details on an internal branch directory.
- Connecting contractor accounts to the store's dedicated Pro hotline for commercial orders.
- Mapping physical store locations alongside customer addresses using geographic coordinates.
- Resolving store IDs returned by product inventory lookups into readable location names and addresses.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flooranddecor/get-store" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"store_id": "101"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `store_id` | string | Yes | Numeric store id as used in /store/{city}/{ST}/{zip}/{storeId} URLs and by find_stores (e.g. 101). Pattern: ^[0-9]{1,4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Atlanta",
    "country": "United States",
    "postal_code": "30329",
    "region": "GA",
    "street": "1690 NE Expressway NE",
    "street2": null
  },
  "hours": [
    {
      "closes": "20:00",
      "days": [
        "Monday"
      ],
      "opens": "07:00"
    }
  ],
  "id": "101",
  "latitude": 33.8381,
  "longitude": -84.325,
  "map_url": "http://maps.google.com/maps/place?cid=11029054608418066788",
  "name": "I85",
  "observed_at_ms": 1798474267010,
  "phone": "(404) 315-6287",
  "pro_hotline": "(404) 940-8636",
  "url": "https://www.flooranddecor.com/store/atlanta/GA/30329/101"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The numeric identifier for the store matching the requested store ID. |
| `name` | The branch or market name assigned to the store. |
| `address.street` | The primary street address of the store. |
| `latitude` | The geographic latitude coordinate of the store in decimal degrees. |
| `longitude` | The geographic longitude coordinate of the store in decimal degrees. |
| `hours[].days` | An array of weekday names that share the specified operating schedule. |
| `hours[].opens` | The store opening time in 24-hour HH:MM format. |
| `hours[].closes` | The store closing time in 24-hour HH:MM format. |
| `pro_hotline` | The direct telephone number for the store's professional and contractor customer service desk. |
| `map_url` | A direct Google Maps URL linking to the location place ID. |

### Notes

- The store_id parameter must be a numeric string between 1 and 4 digits matching the pattern ^[0-9]{1,4}$.
- To look up unknown store IDs by location or proximity, use [flooranddecor/find-stores](find-stores.md).
- Opening and closing hours are presented in local store time using 24-hour format.
- Data comes from Floor & Decor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flooranddecor/get-store.json`](../../../catalog/models/flooranddecor/get-store.json) · Store page: https://www.sandbase.ai/model/flooranddecor/get-store
