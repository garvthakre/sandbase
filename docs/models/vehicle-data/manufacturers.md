# Vehicle Data Manufacturers API: pricing, parameters and code examples

`vehicle-data/manufacturers` · data API · Vehicle Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vehicle-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vehicle-data%2Fmanufacturers#inspect)

**Price:** $0.288 per run in this example (actual price may vary) · **Modes:** sync

List vehicle and equipment manufacturers registered with NHTSA for vehicles sold or registered in the United States. Filter results by manufacturer type or paginate through records using page tokens.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.288 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.288)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vehicle-data%2Fmanufacturers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vehicle-data%2Fmanufacturers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vehicle-data/manufacturers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vehicle-data/manufacturers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vehicle-data/manufacturers", {});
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
	result, err := c.Run(ctx, "vehicle-data/manufacturers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vehicle-data/manufacturers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token.  |
| `manufacturer_type` | string |  | Keep one kind of manufacturer, such as Completed Vehicle, Incomplete or Intermediate; part of the name works. Left out, every kind is listed.  |

## Details

This endpoint returns vehicle and equipment manufacturers registered with NHTSA, including company names, countries, IDs, and supported vehicle categories. You can supply an optional manufacturer type filter to narrow results or leave it blank to list all entries. Results return up to 100 records per page.

### Use cases

- Map automotive brand names to registered legal corporate entities.
- Filter and catalog active manufacturers by category, such as passenger cars or trucks.
- Verify registered country of origin for equipment and vehicle builders.
- Maintain an internal database of manufacturers approved to sell in the U.S. market.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vehicle-data/manufacturers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `manufacturer_type` | string | No | Keep one kind of manufacturer, such as Completed Vehicle, Incomplete or Intermediate; part of the name works. Left out, every kind is listed. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "manufacturers",
  "count": 100,
  "next_page_token": "pt1.DhVB8WYSfLIP1O9KnKN5QEUT_DUL9RZiEIqxYoKDfspcmwreBgOpBIakT-lri_WW3ckbi55wrsuKYZ3OEf706ezhA2j2tvYzUypNVuKIGyYTaMROV9Ki6FK4-eQTk0bN-RLhYcuL0opHi9HtBX1hwIOkd...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "vehicle_data",
  "results": [
    {
      "attribution": "Public vehicle information from U.S. DOT NHTSA vPIC API (https://vpic.nhtsa.dot.gov/api/). Covers vehicles registered/sold in the U.S.",
      "collected_at": "2026-12-27T14:58:57+00:00",
      "common_name": "Tesla",
      "country": "UNITED STATES (USA)",
      "legal_name": "TESLA, INC.",
      "license": "US-Public-Domain",
      "manufacturer_id": "955",
      "platform": "vehicle_data",
      "rank": 1,
      "source": "nhtsa_vpic",
      "vehicle_types": [
        "Passenger Car"
      ]
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of manufacturer records returned in the current response page. |
| `next_page_token` | A token string used to fetch the subsequent page of records. |
| `pagination.has_more` | Indicates whether additional pages of manufacturer records exist. |
| `results[].manufacturer_id` | The unique numeric identifier assigned to the manufacturer by NHTSA. |
| `results[].legal_name` | The official registered corporate name of the manufacturer. |
| `results[].common_name` | The consumer-facing brand or trade name of the manufacturer. |
| `results[].country` | The registered country of origin for the manufacturer. |
| `results[].vehicle_types[]` | The vehicle classes certified or produced by the manufacturer. |

### Notes

- Each response returns up to 100 manufacturer records per page.
- To paginate, pass the next_page_token string as the page_token parameter on the next request; the last page omits next_page_token.
- The manufacturer_type parameter accepts partial string matches, such as Incomplete or Completed Vehicle.

### Pricing

$0.288 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vehicle-data/manufacturers.json`](../../../catalog/models/vehicle-data/manufacturers.json) · Store page: https://www.sandbase.ai/model/vehicle-data/manufacturers
