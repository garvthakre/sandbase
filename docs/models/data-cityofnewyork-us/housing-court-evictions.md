# NYC Open Data Housing Court Evictions API: pricing, parameters and code examples

`data-cityofnewyork-us/housing-court-evictions` · data API · NYC Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nyc-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofnewyork-us%2Fhousing-court-evictions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Was anyone evicted at an NYC address, building (bin), lot (bbl) or unit; what happened under a housing court index number; recent evictions in a ZIP or borough.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fhousing-court-evictions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fhousing-court-evictions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofnewyork-us/housing-court-evictions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofnewyork-us/housing-court-evictions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofnewyork-us/housing-court-evictions", {});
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
	result, err := c.Run(ctx, "data-cityofnewyork-us/housing-court-evictions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofnewyork-us/housing-court-evictions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bbl` | string |  | Borough-Block-Lot: 10 digits (2033350193) or 2-3335-193. resolve_address returns it.  |
| `bin` | string |  | 7-digit Building Identification Number. resolve_address returns it. Pattern: ^[1-5][0-9]{6}$.  |
| `zip` | string |  | 5-digit ZIP code. Pattern: ^[0-9]{5}$.  |
| `limit` | number |  | Records per page (1-100, default 25).  |
| `cursor` | string |  | next_cursor of the previous page.  |
| `borough` | string |  | Manhattan, Bronx, Brooklyn, Queens or Staten Island, case-insensitive.  |
| `apartment` | string |  | Unit exactly as published, case-insensitive (5E); a leading Apt or # is dropped.  |
| `address_param` | string |  | Address words in order, matched against the published eviction address (3190 Rochambeau Avenue). A leading house number is anchored. report numbered streets as the marshals do (EAST 163 STREET) or use bbl.  |
| `property_type` | string |  | Only residential or only commercial premises.  |
| `executed_since` | string |  | Executed on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `executed_until` | string |  | Executed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `court_index_number` | string |  | Housing court index number: 322236/26, 322236/2026 or the court's LT-322236-26/BX. Matches the marshal's spellings with a county letter prefix or a suffix.  |

## Details

This API searches executed evictions and legal possessions carried out by New York City Marshals from 2017 to the present, ordered newest first. You can query records using location identifiers like address strings, apartment numbers, BBL, BIN, ZIP code, borough, or by housing court index number and date ranges. It returns court index numbers, docket details, dates, and property identifiers, but does not include tenant or landlord names.

### Use cases

- Check whether an eviction was executed at a specific NYC building, lot, or apartment unit.
- Track the final execution status of a housing court case using its index number.
- Monitor recent residential or commercial eviction activity within a specific ZIP code or borough.
- Verify whether a marshal took legal possession of a commercial space following court proceedings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofnewyork-us/housing-court-evictions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Address words in order, matched against the published eviction address (3190 Rochambeau Avenue). A leading house number is anchored. report numbered streets as the marshals do (EAST 163 STREET) or use bbl. |
| `apartment` | string | No | Unit exactly as published, case-insensitive (5E); a leading Apt or # is dropped. |
| `bbl` | string | No | Borough-Block-Lot: 10 digits (2033350193) or 2-3335-193. resolve_address returns it. |
| `bin` | string | No | 7-digit Building Identification Number. resolve_address returns it. Pattern: ^[1-5][0-9]{6}$. |
| `borough` | string | No | Manhattan, Bronx, Brooklyn, Queens or Staten Island, case-insensitive. |
| `court_index_number` | string | No | Housing court index number: 322236/26, 322236/2026 or the court's LT-322236-26/BX. Matches the marshal's spellings with a county letter prefix or a suffix. |
| `cursor` | string | No | next_cursor of the previous page. |
| `executed_since` | string | No | Executed on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `executed_until` | string | No | Executed on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Records per page (1-100, default 25). |
| `property_type` | string | No | Only residential or only commercial premises. |
| `zip` | string | No | 5-digit ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "6z8x-wfk4",
    "name": "Evictions",
    "portal": "data.cityofnewyork.us",
    "updated_at": "2026-12-27T12:44:08Z",
    "url": "https://data.cityofnewyork.us/d/6z8x-wfk4"
  },
  "license": {
    "attribution": "NYC Department of Investigation (City Marshals), via NYC Open Data",
    "name": "NYC Open Data Terms of Use",
    "url": "https://opendata.cityofnewyork.us/overview/#termsofuse"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798441474988,
  "records": [
    {
      "action": "possession",
      "address": "2800-2810 BAILEY AVENUE",
      "apartment": "53D",
      "bbl": "2032590006",
      "bin": "2015865",
      "borough": "Bronx",
      "court_index_number": "0304529/24",
      "docket_number": "027349",
      "ejectment": false,
      "executed_date": "2026-12-18",
      "latitude": 40.873356,
      "longitude": -73.905554,
      "marshal": {
        "first_name": "David",
        "last_name": "Smith"
      },
      "nta": "Van Cortlandt Village",
      "property_type": "residential",
      "zip": "10463"
    }
  ],
  "source_url": "https://data.cityofnewyork.us/resource/6z8x-wfk4.json?%24order=executed_date+DESC%2Ccourt_index_number%2Cdocket_number&%24limit=25&%24offset=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].action` | The type of legal action executed, such as possession. |
| `records[].address` | The street address of the premises as recorded by the city marshal. |
| `records[].apartment` | The specific unit or apartment designation where the execution occurred. |
| `records[].bbl` | The 10-digit Borough-Block-Lot identifier for the property parcel. |
| `records[].bin` | The 7-digit Building Identification Number assigned by the Department of Buildings. |
| `records[].court_index_number` | The housing court case index number associated with the eviction warrant. |
| `records[].executed_date` | The date the marshal executed the eviction or possession, formatted as YYYY-MM-DD. |
| `records[].marshal.last_name` | The last name of the NYC city marshal who executed the court order. |
| `records[].property_type` | The classification of the premises, indicating residential or commercial use. |
| `next_cursor` | The pagination token to provide in the cursor parameter of the next request. |

### Notes

- To handle variations in street spelling, look up standard identifiers using [property-records-resolve-address](property-records-resolve-address.md) before querying by BBL or BIN.
- Only cases where a marshal completed an eviction or possession are present; filings, dismissals, and cases settled prior to execution are not included.
- Pagination is handled via the cursor parameter using the value from next_cursor, with page sizes up to 100 records using limit.
- Under NY Real Property Law 227-f, landlords are prohibited from denying rental applications based on past housing court proceedings, and this data must not be used for adverse tenant screening decisions.
- Data comes from NYC Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofnewyork-us/housing-court-evictions.json`](../../../catalog/models/data-cityofnewyork-us/housing-court-evictions.json) · Store page: https://www.sandbase.ai/model/data-cityofnewyork-us/housing-court-evictions
