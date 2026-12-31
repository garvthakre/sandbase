# Vehicle Data Registered Makes API: pricing, parameters and code examples

`vehicle-data/makes` · data API · Vehicle Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vehicle-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vehicle-data%2Fmakes#inspect)

**Price:** $0.0045 per run in this example (actual price may vary) · **Modes:** sync

List and search vehicle makes registered with the NHTSA, including passenger cars, motorcycles, and trailers. Filter results using optional keyword matching and traverse records with page tokens.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.0045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vehicle-data%2Fmakes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vehicle-data%2Fmakes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vehicle-data/makes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vehicle-data/makes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vehicle-data/makes", {});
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
	result, err := c.Run(ctx, "vehicle-data/makes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vehicle-data/makes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string |  | Search words, up to 100 characters. makes matches part of the make name, vehicle_variables the attribute's name, group and description, recalls the defect, component and remedy, complaints the owner's account and…  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token.  |

## Details

This endpoint returns vehicle makes registered for sale in the United States. Queries accept an optional text keyword to match partial make names, returning up to 200 records per call. Responses include official make identifiers, names, and cursor tokens for pagination.

### Use cases

- Populate make selection dropdowns in automotive inventory management forms.
- Validate manufacturer names against official NHTSA registration records.
- Power typeahead search fields in car shopping and insurance quotation portals.
- Map internal automotive catalog entries to standardized NHTSA make identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vehicle-data/makes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | No | Search words, up to 100 characters. makes matches part of the make name, vehicle_variables the attribute's name, group and description, recalls the defect, component and remedy, complaints the owner's account and component, investigations the subject, summary and component. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "makes",
  "count": 200,
  "next_page_token": "pt1.D28fcSOwt67iKCIWejKKr1P7IsGVqI0BOB12DfuEsc3gcxmDxol-VMKyQC1bkzx2IVOeGcPQcwRSAtD8bfoSk3594j3Z1cuJsBW61c1k81XThZUwiWppXRaIWfN6fMUPK9INb_bfFxZL-VoXvn8LgTJo9...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "vehicle_data",
  "results": [
    {
      "attribution": "Public vehicle information from U.S. DOT NHTSA vPIC API (https://vpic.nhtsa.dot.gov/api/). Covers vehicles registered/sold in the U.S.",
      "collected_at": "2026-12-27T14:58:47+00:00",
      "license": "US-Public-Domain",
      "make_id": "12858",
      "make_name": "#1 ALPINE CUSTOMS",
      "platform": "vehicle_data",
      "rank": 1,
      "source": "nhtsa_vpic",
      "total_count": 12496
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of records returned in the current response page. |
| `next_page_token` | Cursor token required to retrieve the next page of results. |
| `pagination.has_more` | True if more records exist beyond the current page. |
| `results[].make_id` | Unique numerical identifier assigned to the vehicle make. |
| `results[].make_name` | Official registered name of the vehicle make. |
| `results[].rank` | Numeric position of the record within the ordered result set. |
| `results[].total_count` | Total count of records matching the query across all pages. |

### Notes

- The keyword parameter accepts up to 100 characters and matches substrings in the make name.
- Each page returns up to 200 items.
- Omit page_token on the initial call, then provide next_page_token into page_token with all other parameters unchanged to retrieve the next page.
- The final page of results contains no next_page_token.

### Pricing

$0.0045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vehicle-data/makes.json`](../../../catalog/models/vehicle-data/makes.json) · Store page: https://www.sandbase.ai/model/vehicle-data/makes
