# City of Seattle Open Data Search Permits API: pricing, parameters and code examples

`data-seattle/search-permits` · data API · City of Seattle Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-seattle-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-seattle%2Fsearch-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Permit history at an address, a contractor's jobs, new permits or land use decisions since a date, large projects above a value.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-seattle%2Fsearch-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-seattle%2Fsearch-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-seattle/search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-seattle/search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-seattle/search-permits", {});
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
	result, err := c.Run(ctx, "data-seattle/search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-seattle/search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit site ZIP code, for example 98103. Pattern: ^[0-9]{5}$.  |
| `kind` | string |  | Which SDCI dataset: building (Building Permits 76t5-zqzr: construction, additions, demolition, grading, roofing, shoreline and critical-area exemptions), trade (Trade Permits c87v-5hwh: mechanical, furnace,…  |
| `sort` | string |  | Order, newest or largest first, missing values last. Defaults to issued_desc, or applied_desc when only application dates are filtered, or decided_desc (land_use only) when decision dates are filtered.  |
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | The next_cursor of the previous page. Pattern: ^[0-9]{1,7}$.  |
| `status` | string |  | Words matched against the current status, for example Issued, Completed, Reviews In Process, Published.  |
| `contractor` | string |  | Contractor company words, case-insensitive substring, for example Greenwood Heating.  |
| `description` | string |  | Words matched in order against the work description, for example ADU, solar, heat pump, demolish.  |
| `permit_type` | string |  | Words matched against the permit type, class and work type, for example New, Demolition, Multifamily, Fire Sprinkler, Design Review.  |
| `issued_since` | string |  | First issue date, inclusive (YYYY-MM-DD). Poll for newly issued permits with this and sort issued_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Last issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Site address words, case-insensitive, matched in order as a substring: 400 Broad St, 1959 NE Pacific. Use Seattle's abbreviations (ST, AVE, NE).  |
| `applied_since` | string |  | First application date, inclusive (YYYY-MM-DD). Poll for new applications with this; without issue-date filters the default sort becomes applied_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `applied_until` | string |  | Last application date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `decided_since` | string |  | First land use decision date, inclusive (YYYY-MM-DD). Kind land_use only; the default sort becomes decided_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `decided_until` | string |  | Last land use decision date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `min_valuation` | number |  | Only permits whose estimated project cost is at least this many US dollars.  |
| `related_land_use_permit` | string |  | Building permits that implement this land use permit (the relatedmup column), for example 3018806-LU. Kind building only. Pattern: ^[0-9]{7}-[A-Za-z]{2}(-[0-9]{3})?$.  |

## Details

This API searches permit records from the City of Seattle Department of Construction and Inspections across building, trade, electrical, and land use datasets. It accepts optional filters including site address, ZIP code, contractor, permit status, work description, valuation thresholds, and application, issuance, or decision date windows. Responses return standardized permit records sorted newest first by default.

### Use cases

- Review historical building, trade, and electrical permits filed for a specific street address.
- Poll for newly applied or issued permits across Seattle using date filter thresholds.
- Identify major commercial construction developments by filtering for permits above a minimum valuation.
- Find all building permits that implement a specific master land use decision number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-seattle/search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Site address words, case-insensitive, matched in order as a substring: 400 Broad St, 1959 NE Pacific. Use Seattle's abbreviations (ST, AVE, NE). |
| `applied_since` | string | No | First application date, inclusive (YYYY-MM-DD). Poll for new applications with this; without issue-date filters the default sort becomes applied_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `applied_until` | string | No | Last application date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `contractor` | string | No | Contractor company words, case-insensitive substring, for example Greenwood Heating. |
| `cursor` | string | No | The next_cursor of the previous page. Pattern: ^[0-9]{1,7}$. |
| `decided_since` | string | No | First land use decision date, inclusive (YYYY-MM-DD). Kind land_use only; the default sort becomes decided_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `decided_until` | string | No | Last land use decision date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `description` | string | No | Words matched in order against the work description, for example ADU, solar, heat pump, demolish. |
| `issued_since` | string | No | First issue date, inclusive (YYYY-MM-DD). Poll for newly issued permits with this and sort issued_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Last issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `kind` | string | No | Which SDCI dataset: building (Building Permits 76t5-zqzr: construction, additions, demolition, grading, roofing, shoreline and critical-area exemptions), trade (Trade Permits c87v-5hwh: mechanical, furnace, refrigeration, elevator, boiler, sign and fire sprinkler), electrical (Electrical Permits c4tj-daue) or land_use (Land Use Permits ht3q-kdvx: master use permits, design review and early design guidance, the land use decisions that precede building permits). |
| `limit` | number | No | Records per page. |
| `min_valuation` | number | No | Only permits whose estimated project cost is at least this many US dollars. |
| `permit_type` | string | No | Words matched against the permit type, class and work type, for example New, Demolition, Multifamily, Fire Sprinkler, Design Review. |
| `related_land_use_permit` | string | No | Building permits that implement this land use permit (the relatedmup column), for example 3018806-LU. Kind building only. Pattern: ^[0-9]{7}-[A-Za-z]{2}(-[0-9]{3})?$. |
| `sort` | string | No | Order, newest or largest first, missing values last. Defaults to issued_desc, or applied_desc when only application dates are filtered, or decided_desc (land_use only) when decision dates are filtered. |
| `status` | string | No | Words matched against the current status, for example Issued, Completed, Reviews In Process, Published. |
| `zip` | string | No | Five-digit site ZIP code, for example 98103. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "76t5-zqzr",
    "name": "Building Permits",
    "portal": "data.seattle.gov",
    "updated_at": "2026-12-28T02:07:09Z",
    "url": "https://data.seattle.gov/d/76t5-zqzr"
  },
  "jurisdiction": {
    "county": "King County",
    "name": "City of Seattle",
    "state": "WA"
  },
  "license": {
    "attribution": "City of Seattle, Seattle Department of Construction and Inspections: Building Permits (https://data.seattle.gov/d/76t5-zqzr)",
    "name": "Public Domain",
    "url": "https://data.seattle.gov/stories/s/Terms-of-Use/6ukr-wvup"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473521269,
  "records": [
    {
      "address": "2415 55TH AVE SW",
      "applied_date": "2026-11-12",
      "city": "SEATTLE",
      "completed_date": null,
      "contractors": [],
      "description": "Construct foundation repair to existing two family dwelling per plan.",
      "expires_date": "2028-06-26",
      "housing_units": 0,
      "issued_date": "2026-12-26",
      "land_use": null,
      "latitude": 47.58170511,
      "license": {
        "attribution": "City of Seattle, Seattle Department of Construction and Inspections: Building Permits (https://data.seattle.gov/d/76t5-zqzr)",
        "name": "Public Domain",
        "url": "https://data.seattle.gov/stories/s/Terms-of-Use/6ukr-wvup"
      },
      "longitude": -122.40290135,
      "parcel_id": null,
      "permit_class": "Single Family/Duplex",
      "permit_number": "7164887-CN",
      "permit_type": "Building",
      "source_url": "https://services.seattle.gov/portal/customize/LinkToRecord.aspx?altId=7164887-CN",
      "square_feet": null,
      "state": "WA",
      "status": "Issued",
      "valuation_usd": 40000,
      "work_class": "Addition/Alteration",
      "zip": "98116"
    }
  ],
  "source_url": "https://data.seattle.gov/resource/76t5-zqzr.json?%24order=issueddate+DESC+NULL+LAST%2C+%3Aid&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of permit records returned on the current page. |
| `next_cursor` | Pagination cursor string to provide in the cursor parameter for the next page of results. |
| `dataset.updated_at` | ISO 8601 timestamp indicating when the city dataset was last refreshed. |
| `records[].permit_number` | Official Seattle permit identifier, such as 7164887-CN. |
| `records[].status` | Current processing or approval status of the permit, such as Issued or Completed. |
| `records[].valuation_usd` | Estimated project cost in US dollars. |
| `records[].description` | Text description detailing the proposed scope of work. |
| `records[].applied_date` | Date the permit application was submitted, formatted as YYYY-MM-DD. |
| `records[].issued_date` | Date the permit was granted, formatted as YYYY-MM-DD. |
| `records[].source_url` | Web URL linking to the permit's detail page on the Seattle Services Portal. |

### Notes

- Date parameters must use YYYY-MM-DD format, and address searches require standard street abbreviations like ST, AVE, and NE.
- Pagination uses the cursor parameter populated with next_cursor; queries with no matching records return a count of 0.
- To look up full record details for a known permit ID, use [data-seattle/get-permit](get-permit.md), or view aggregate rankings using [data-seattle/contractor-activity](contractor-activity.md).
- Data comes from City of Seattle Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-seattle/search-permits.json`](../../../catalog/models/data-seattle/search-permits.json) · Store page: https://www.sandbase.ai/model/data-seattle/search-permits
