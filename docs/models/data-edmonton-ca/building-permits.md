# City of Edmonton Open Data Building Permits API: pricing, parameters and code examples

`data-edmonton-ca/building-permits` · data API · City of Edmonton Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-edmonton-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-edmonton-ca%2Fbuilding-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Permit activity at an address or in a neighbourhood, large commercial permits above a value, or permits issued in a period.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fbuilding-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Fbuilding-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-edmonton-ca/building-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-edmonton-ca/building-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-edmonton-ca/building-permits", {});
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
	result, err := c.Run(ctx, "data-edmonton-ca/building-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-edmonton-ca/building-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | Record offset to start from: the next_cursor of the previous page. Pattern: ^[0-9]{1,12}$.  |
| `work_type` | string |  | Case-insensitive substring of the work type, for example Demolition or New.  |
| `description` | string |  | Case-insensitive substring of the job description.  |
| `issued_since` | string |  | First issue date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Last issue date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `job_category` | string |  | Job category, case-insensitive exact match, for example Commercial Final or Home Improvement.  |
| `address_param` | string |  | Case-insensitive substring of the permit address, for example 86 STREET NW or 4503 - 86 STREET NW.  |
| `building_type` | string |  | Case-insensitive substring of the building type, for example Apartment or Row Houses.  |
| `neighbourhood` | string |  | Neighbourhood name, case-insensitive exact match, for example DOWNTOWN.  |
| `min_construction_value` | number |  | Only permits with a construction value at or above this amount (CAD).  |

## Details

Returns building permits issued by the City of Edmonton since 2009, ordered from newest to oldest. Requests accept optional filters for address substrings, neighbourhoods, job categories, building types, minimum construction values, and date ranges.

### Use cases

- Track recent renovation and construction permits issued within a specific neighbourhood.
- Identify high-value commercial construction projects exceeding a minimum estimated value.
- Look up permit activity associated with a specific street name or property address.
- Analyze municipal building permit issuance trends across defined calendar windows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-edmonton-ca/building-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Case-insensitive substring of the permit address, for example 86 STREET NW or 4503 - 86 STREET NW. |
| `building_type` | string | No | Case-insensitive substring of the building type, for example Apartment or Row Houses. |
| `cursor` | string | No | Record offset to start from: the next_cursor of the previous page. Pattern: ^[0-9]{1,12}$. |
| `description` | string | No | Case-insensitive substring of the job description. |
| `issued_since` | string | No | First issue date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Last issue date, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `job_category` | string | No | Job category, case-insensitive exact match, for example Commercial Final or Home Improvement. |
| `limit` | number | No | Records per page. |
| `min_construction_value` | number | No | Only permits with a construction value at or above this amount (CAD). |
| `neighbourhood` | string | No | Neighbourhood name, case-insensitive exact match, for example DOWNTOWN. |
| `work_type` | string | No | Case-insensitive substring of the work type, for example Demolition or New. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "data_last_modified": "Mon, 28 Dec 2026 10:21:46 GMT",
  "dataset_id": "24uj-dj8v",
  "dataset_url": "https://data.edmonton.ca/d/24uj-dj8v",
  "limit": 25,
  "next_cursor": "25",
  "observed_at_ms": 1798473804551,
  "offset": 0,
  "permits": [
    {
      "address": "15503 - 87 AVENUE NW",
      "building_type": "Apartments (310)",
      "business_improvement_area": null,
      "construction_value": 2021621,
      "floor_area": 0,
      "issue_date": "2026-12-24",
      "job_category": "Commercial Final",
      "job_description": "To construct Exterior Alterations (Window and patio doors replacement on side elevations) to an existing apartment building. ”Whitehall Square”",
      "latitude": 53.51831786064711,
      "legal_description": "SW-26-52-25-4",
      "longitude": -113.58839718417474,
      "neighbourhood": "LYNNWOOD",
      "neighbourhood_number": "4280",
      "occupancy_granted_date": null,
      "permit_date": "2026-12-24",
      "row_id": "1-691987413",
      "units_added": 0,
      "work_type": "(03) Interior Alterations",
      "zoning": "RL"
    }
  ],
  "source_url": "https://data.edmonton.ca/resource/24uj-dj8v.json?%24order=issue_date+DESC%2C+%3Aid&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of permit records returned in the current response. |
| `next_cursor` | Offset token to supply as the cursor parameter to retrieve the next page of results. |
| `permits[].address` | Full street address of the permitted property. |
| `permits[].building_type` | Structure classification and numeric category code. |
| `permits[].construction_value` | Estimated monetary value of the construction work in Canadian dollars (CAD). |
| `permits[].issue_date` | Date the permit was issued, formatted as YYYY-MM-DD. |
| `permits[].job_category` | Permit classification category, such as Commercial Final. |
| `permits[].job_description` | Text summary detailing the scope of construction or alteration work. |
| `permits[].neighbourhood` | Name of the Edmonton neighbourhood where the permit was issued. |
| `permits[].row_id` | Unique record identifier assigned to the permit in the source dataset. |

### Notes

- Date filters issued_since and issued_until require the YYYY-MM-DD format.
- Pagination uses limit and cursor, where cursor corresponds to the numeric string returned in next_cursor.
- Requests that yield no matching records return an HTTP 200 response with count set to 0 and an empty permits array.
- Records do not include formal permit numbers or applicant names; for other permit classes like development or trade permits, query [data-edmonton-ca/datasets](datasets.md) and [data-edmonton-ca/rows](rows.md).
- Data comes from City of Edmonton Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-edmonton-ca/building-permits.json`](../../../catalog/models/data-edmonton-ca/building-permits.json) · Store page: https://www.sandbase.ai/model/data-edmonton-ca/building-permits
