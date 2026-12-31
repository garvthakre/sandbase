# City of Cincinnati Open Data Code Enforcement Cases API: pricing, parameters and code examples

`data-cincinnati-oh/search-code-cases` · data API · City of Cincinnati Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-cincinnati-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cincinnati-oh%2Fsearch-code-cases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Violations, vacant building orders or open complaints at a Cincinnati address before or after a permit search; new or changed cases since a date in a neighborhood.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cincinnati-oh%2Fsearch-code-cases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cincinnati-oh%2Fsearch-code-cases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cincinnati-oh/search-code-cases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cincinnati-oh/search-code-cases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cincinnati-oh/search-code-cases", {});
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
	result, err := c.Run(ctx, "data-cincinnati-oh/search-code-cases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cincinnati-oh/search-code-cases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order, newest first, missing values last. Defaults to entered_desc, or updated_desc when only updated_since is given.  |
| `limit` | number |  | Records per page.  |
| `agency` | string |  | Agency words, for example Buildings and Inspections, Public Services, Health, Forest Park.  |
| `cursor` | string |  | The next_cursor of the previous page. Pattern: ^[0-9]{1,7}$.  |
| `status` | string |  | Words matched against the status, its code and class, for example open, Closed, Orders Issued, Citation.  |
| `case_type` | string |  | Words matched against the complaint type, subtype and category, for example Tall Grass, Vacant, Zoning, Graffiti, Buildings with Residences.  |
| `neighborhood` | string |  | Neighborhood words, case-insensitive, for example Walnut Hills, Westwood.  |
| `address_param` | string |  | Site street address, case-insensitive, words matched in order: 609 Walnut St, 2421 May. Only the part before a comma is used; spelled-out directions and street types become the city's abbreviations (West -> W, Avenue…  |
| `entered_since` | string |  | First entry date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `entered_until` | string |  | Last entry date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `updated_since` | string |  | Cases whose last_updated date is on or after this day (YYYY-MM-DD; the city posts day precision). Without entry-date filters the default sort becomes updated_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API searches code enforcement records from Cincinnati's CAGIS system, covering building, zoning, property maintenance, vacant building, and sanitation complaints. It accepts optional filters including street address, neighborhood, agency, case type, status, and entry or update date ranges. Queries return a paginated list of distinct case records sorted newest first by default.

### Use cases

- Check for open code violations and vacant building orders on a property before submitting permit applications via [data-cincinnati-oh/search-permits](search-permits.md).
- Poll for newly logged or modified code enforcement cases across Hamilton County jurisdictions using update date filters.
- Monitor sanitation, tall grass, and trash dumping complaints within specific Cincinnati neighborhoods like CUF or West Price Hill.
- Audit property enforcement actions and open citation statuses handled by specific departments such as Cincinnati Public Services.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cincinnati-oh/search-code-cases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Site street address, case-insensitive, words matched in order: 609 Walnut St, 2421 May. Only the part before a comma is used; spelled-out directions and street types become the city's abbreviations (West -> W, Avenue -> AV) and a leading house number is matched exactly, so 609 does not match 1609. |
| `agency` | string | No | Agency words, for example Buildings and Inspections, Public Services, Health, Forest Park. |
| `case_type` | string | No | Words matched against the complaint type, subtype and category, for example Tall Grass, Vacant, Zoning, Graffiti, Buildings with Residences. |
| `cursor` | string | No | The next_cursor of the previous page. Pattern: ^[0-9]{1,7}$. |
| `entered_since` | string | No | First entry date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `entered_until` | string | No | Last entry date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Records per page. |
| `neighborhood` | string | No | Neighborhood words, case-insensitive, for example Walnut Hills, Westwood. |
| `sort` | string | No | Order, newest first, missing values last. Defaults to entered_desc, or updated_desc when only updated_since is given. |
| `status` | string | No | Words matched against the status, its code and class, for example open, Closed, Orders Issued, Citation. |
| `updated_since` | string | No | Cases whose last_updated date is on or after this day (YYYY-MM-DD; the city posts day precision). Without entry-date filters the default sort becomes updated_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "cncm-znd6",
    "name": "Code Enforcement",
    "portal": "data.cincinnati-oh.gov",
    "updated_at": "2026-12-28T13:16:46Z",
    "url": "https://data.cincinnati-oh.gov/d/cncm-znd6"
  },
  "jurisdiction": {
    "county": "Hamilton County",
    "name": "City of Cincinnati",
    "state": "OH"
  },
  "license": {
    "attribution": "City of Cincinnati: Code Enforcement (https://data.cincinnati-oh.gov/d/cncm-znd6)",
    "name": "Public Domain",
    "url": "https://data.cincinnati-oh.gov/d/cncm-znd6"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473624517,
  "records": [
    {
      "address": "16 SYCAMORE ST",
      "agency": "Cincinnati Public Services",
      "case_number": "PSC2613330",
      "case_subtype": "Trash, improper set out",
      "case_type": "Trash/Litter/Tall Grass Complaint",
      "category": "Property Enforcement",
      "entered_date": "2026-12-24",
      "latitude": 39.1117148084038,
      "license": {
        "attribution": "City of Cincinnati: Code Enforcement (https://data.cincinnati-oh.gov/d/cncm-znd6)",
        "name": "Public Domain",
        "url": "https://data.cincinnati-oh.gov/d/cncm-znd6"
      },
      "longitude": -84.5104334889981,
      "neighborhood": "PENDLETON",
      "source_url": "https://cagismaps.hamilton-co.org/PropertyActivity/CagisReport?APD=PSC2613330",
      "status": "Intake - New Case",
      "status_class": "OPEN",
      "status_code": "INTAKE",
      "updated_date": "2026-12-24"
    }
  ],
  "source_url": "https://data.cincinnati-oh.gov/resource/cncm-znd6.json?%24select=distinct+number_key%2C+work_type%2C+work_subtype%2C+display_agency%2C+comp_type%2C+comp_type..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of enforcement records returned in the current response page. |
| `next_cursor` | The numeric string cursor to pass into the next request to fetch the subsequent page of records. |
| `records[].case_number` | The unique public identifier for the enforcement case, such as PSC2613330. |
| `records[].case_type` | The primary classification of the complaint, such as Trash/Litter/Tall Grass Complaint. |
| `records[].case_subtype` | The specific violation or complaint subclass, such as Trash, improper set out or Litter, private property. |
| `records[].status` | The current workflow status description for the case, such as Intake - New Case. |
| `records[].status_class` | The high-level status group, such as OPEN or CLOSED. |
| `records[].entered_date` | The date the enforcement case was initially registered, in YYYY-MM-DD format. |
| `records[].updated_date` | The day-precision date when the record was last modified, formatted as YYYY-MM-DD. |
| `records[].source_url` | Direct link to the public CAGIS Property Activity report for the specific case number. |

### Notes

- Date parameters entered_since, entered_until, and updated_since must use the YYYY-MM-DD format.
- The address_param matches only the text before a comma, standardizes cardinal directions and suffixes (such as West to W), and requires exact house number matches.
- Pagination uses cursor and limit; when no records match, the API returns a 200 status with an empty records array and count equal to 0.
- To review building and construction permits associated with an address, use [data-cincinnati-oh/search-permits](search-permits.md).
- Data comes from City of Cincinnati Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cincinnati-oh/search-code-cases.json`](../../../catalog/models/data-cincinnati-oh/search-code-cases.json) · Store page: https://www.sandbase.ai/model/data-cincinnati-oh/search-code-cases
