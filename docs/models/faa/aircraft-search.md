# FAA public records Aircraft Search API: pricing, parameters and code examples

`faa/aircraft-search` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Faircraft-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the tail numbers an operator owns or every aircraft with a given serial number, then call `aircraft` for the detail record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Faircraft-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Faircraft-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/aircraft-search", "serial_number": "2781"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/aircraft-search', {'serial_number': '2781'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/aircraft-search", {
  "serial_number": "2781"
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
	result, err := c.Run(ctx, "faa/aircraft-search", sandbase.Params{
		"serial_number": "2781",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/aircraft-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page (50 rows each); the continuation cursor is the next page number.  |
| `owner_name` | string |  | Registered owner name or its beginning, e.g. JETBLUE.  |
| `sort_option` | number |  | Registry sort option: 1 N-number (default), 2 serial number, 3 manufacturer/model, 4 owner name; 5 (owner state) is accepted by the name search only.  |
| `serial_number` | string |  | Manufacturer serial number, e.g. 2781.  |

## Details

This API searches the FAA aircraft registry by airframe serial number or registered owner name. It returns a paginated list of up to 50 aircraft per page, including registration N-numbers, make, model, and owner address details. Queries require either an owner name prefix or a manufacturer serial number.

### Use cases

- Identify all aircraft tail numbers registered to a specific operator or holding company.
- Find all airframes registered under a specific manufacturer serial number.
- Extract N-numbers for an owner to look up detailed airworthiness records with faa/aircraft.
- Audit fleet size and address distribution for an aviation company.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/aircraft-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"serial_number": "2781"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `owner_name` | string | No | Registered owner name or its beginning, e.g. JETBLUE. |
| `page` | number | No | Result page (50 rows each); the continuation cursor is the next page number. |
| `serial_number` | string | No | Manufacturer serial number, e.g. 2781. |
| `sort_option` | number | No | Registry sort option: 1 N-number (default), 2 serial number, 3 manufacturer/model, 4 owner name; 5 (owner state) is accepted by the name search only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aircraft": [
    {
      "manufacturer": "ERCOUPE",
      "model": "415-C",
      "n_number": "N2158H",
      "owner_address": null,
      "owner_name": "MR & MRS MELVIN E HUEY OR SURVIVOR THEREOF",
      "serial_number": "2781",
      "source_url": "https://registry.faa.gov/AircraftInquiry/Search/NNumberResult?nNumberTxt=N2158H"
    }
  ],
  "count": 15,
  "observed_at_ms": 1798442734563,
  "page": 1,
  "pages": 1,
  "query": {
    "kind": "serial_number",
    "value": "2781"
  },
  "showing_from": 1,
  "showing_to": 15,
  "source_url": "https://registry.faa.gov/AircraftInquiry/Search/SerialNumberResult?Serialtxt=2781&sort_option=1&Page=1",
  "total": 15
}
```

### Response fields

| Field | Meaning |
|---|---|
| `aircraft[].n_number` | The aircraft registration tail number, prefixed with N. |
| `aircraft[].serial_number` | The manufacturer-assigned serial number for the airframe. |
| `aircraft[].manufacturer` | The name of the aircraft manufacturer as recorded in the registry. |
| `aircraft[].model` | The aircraft model designation. |
| `aircraft[].owner_name` | The full name of the registered owner or operating entity. |
| `aircraft[].owner_address` | The mailing address on file for the registered owner, or null if omitted. |
| `page` | The current 1-based page number of the search results. |
| `pages` | The total number of result pages available for the query. |
| `total` | The total count of matching aircraft found across all pages. |

### Notes

- The `owner_name` parameter matches as an uppercase prefix against names in the registry.
- Results return up to 50 aircraft per page; pass consecutive numbers to `page` to page through results.
- Use `sort_option` to sort by N-number (1), serial number (2), make/model (3), or owner name (4); option 5 (owner state) is only supported for owner name searches.
- To view full airframe specifications for a match, pass the `n_number` to [faa/aircraft](aircraft.md); for dealer certificate lookups, use [faa/dealer-search](dealer-search.md).
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/aircraft-search.json`](../../../catalog/models/faa/aircraft-search.json) · Store page: https://www.sandbase.ai/model/faa/aircraft-search
