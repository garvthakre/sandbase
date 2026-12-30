# Walmart Store Details API: pricing, parameters and code examples

`walmart/store` · data API · Walmart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/walmart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=walmart%2Fstore#inspect)

**Price:** variable (reference: $0.00085) · **Modes:** sync

Look up details for a physical Walmart store by its store number. Returns location coordinates, physical address, contact details, retail format, and web link.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.00085**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=walmart%2Fstore#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=walmart%2Fstore#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "walmart/store", "storeId": "2280"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('walmart/store', {'storeId': '2280'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("walmart/store", {
  "storeId": "2280"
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
	result, err := c.Run(ctx, "walmart/store", sandbase.Params{
		"storeId": "2280",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/walmart/store` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `storeId` | string | yes | Walmart store number, as in https://www.walmart.com/store/<storeId>, e.g. 2280.  |

## Details

This endpoint retrieves metadata for a specific Walmart retail location using its numeric store identifier. Returned data includes the location's name, format, street address, geographical coordinates, phone number, and operating hours. It outputs normalized store details in a single response.

### Use cases

- Displaying accurate store addresses and phone numbers on a local business directory.
- Verifying geographic coordinates for logistics and route planning to retail facilities.
- Categorizing store formats such as Supercenters for market presence analysis.
- Embedding direct links and location data into shopping companion applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/walmart/store" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"storeId": "2280"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `storeId` | string | Yes | Walmart store number, as in https://www.walmart.com/store/<storeId>, e.g. 2280. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "address": "600 Showers Dr",
        "city": "Mountain View",
        "country": "US",
        "format": "Walmart Supercenter",
        "hours": null,
        "latitude": 37.400846,
        "longitude": -122.109748,
        "name": "Mountain View Supercenter",
        "phone": "650-917-0796",
        "postalCode": "94040",
        "state": "CA",
        "storeId": "2280",
        "url": "https://www.walmart.com/store/2280"
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether a store matching the provided identifier was found. |
| `data.items[].storeId` | Unique store number identifying the retail location. |
| `data.items[].name` | Official name of the Walmart location. |
| `data.items[].format` | Operational format of the store, such as Walmart Supercenter. |
| `data.items[].address` | Street address of the store. |
| `data.items[].city` | City where the store is located. |
| `data.items[].latitude` | Geographical latitude coordinate of the location. |
| `data.items[].longitude` | Geographical longitude coordinate of the location. |
| `data.items[].phone` | Contact telephone number for the facility. |
| `data.items[].url` | Web address of the store page on the Walmart website. |

### Notes

- The storeId parameter accepts standard Walmart store numbers as a string, matching the ID used in Walmart store web links.
- The hours field may return null if schedule data is unavailable for the requested store.
- Results are returned inside an items array within the data object.

### Pricing

Billed at the data source's reported cost for the call, at most $0.00085 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/walmart/store.json`](../../../catalog/models/walmart/store.json) · Store page: https://www.sandbase.ai/model/walmart/store
