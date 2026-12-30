# City of Cincinnati Open Data Search Permits API: pricing, parameters and code examples

`data-cincinnati-oh/search-permits` · data API · City of Cincinnati Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-cincinnati-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cincinnati-oh%2Fsearch-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Permit history at a Cincinnati address or parcel, a contractor's jobs, new applications or issued permits since a date, large projects above a value.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cincinnati-oh%2Fsearch-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cincinnati-oh%2Fsearch-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cincinnati-oh/search-permits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cincinnati-oh/search-permits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cincinnati-oh/search-permits", {});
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
	result, err := c.Run(ctx, "data-cincinnati-oh/search-permits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cincinnati-oh/search-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit site ZIP code, for example 45202. Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | Order, newest or largest first, missing values last. Defaults to issued_desc, or applied_desc when only application dates are filtered.  |
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | The next_cursor of the previous page. Pattern: ^[0-9]{1,7}$.  |
| `status` | string |  | Words matched against the status and its code, for example Issued, In Review, Finaled, Withdrawn, Expired.  |
| `parcel_id` | string |  | Hamilton County parcel number as CAGIS posts it, 12 digits (006800020317); dashes and spaces are ignored.  |
| `contractor` | string |  | Contractor company words, case-insensitive, matched in order against the permit's companyname, for example Apollo Heating. Contacts-only names (2012-2019) are not searched.  |
| `permit_type` | string |  | Words matched against the work type, permit type, code book and new/existing class, for example New Building, HVAC, Wrecking, Signs, RCO, OBC. Commercial means the OBC code book (Ohio Building Code: commercial and 4+…  |
| `issued_since` | string |  | First issue date, inclusive (YYYY-MM-DD). Poll for newly issued permits with this. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Last issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `neighborhood` | string |  | Cincinnati neighborhood words, case-insensitive, for example Over-the-Rhine, Hyde Park, Westwood.  |
| `address_param` | string |  | Site street address, case-insensitive, words matched in order: 609 Walnut St, 2421 May. Only the part before a comma is used; spelled-out directions and street types become the city's abbreviations (West -> W, Avenue…  |
| `applied_since` | string |  | First application date, inclusive (YYYY-MM-DD). Poll for new applications with this; without issue-date filters the default sort becomes applied_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `applied_until` | string |  | Last application date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `min_valuation` | number |  | Only permit rows whose estimated project cost is at least this many US dollars.  |

## Details

Searches City of Cincinnati building permits ordered by default by newest issue date. All query parameters are optional, allowing filtering by street address, parcel identifier, neighborhood, contractor name, permit category, status, project valuation, and application or issue date ranges. Combination permits are represented as separate records for each work item.

### Use cases

- Look up historical building permits and inspections associated with a specific street address or parcel number.
- Monitor newly issued permits across Cincinnati by polling with an issue date threshold.
- Identify active or historical construction projects handled by a specific contractor company.
- Track high-value commercial or residential construction activity within a designated neighborhood or ZIP code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cincinnati-oh/search-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Site street address, case-insensitive, words matched in order: 609 Walnut St, 2421 May. Only the part before a comma is used; spelled-out directions and street types become the city's abbreviations (West -> W, Avenue -> AV) and a leading house number is matched exactly, so 609 does not match 1609. |
| `applied_since` | string | No | First application date, inclusive (YYYY-MM-DD). Poll for new applications with this; without issue-date filters the default sort becomes applied_desc. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `applied_until` | string | No | Last application date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `contractor` | string | No | Contractor company words, case-insensitive, matched in order against the permit's companyname, for example Apollo Heating. Contacts-only names (2012-2019) are not searched. |
| `cursor` | string | No | The next_cursor of the previous page. Pattern: ^[0-9]{1,7}$. |
| `issued_since` | string | No | First issue date, inclusive (YYYY-MM-DD). Poll for newly issued permits with this. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Last issue date, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Records per page. |
| `min_valuation` | number | No | Only permit rows whose estimated project cost is at least this many US dollars. |
| `neighborhood` | string | No | Cincinnati neighborhood words, case-insensitive, for example Over-the-Rhine, Hyde Park, Westwood. |
| `parcel_id` | string | No | Hamilton County parcel number as CAGIS posts it, 12 digits (006800020317); dashes and spaces are ignored. |
| `permit_type` | string | No | Words matched against the work type, permit type, code book and new/existing class, for example New Building, HVAC, Wrecking, Signs, RCO, OBC. Commercial means the OBC code book (Ohio Building Code: commercial and 4+ unit buildings) and Residential the RCO code book (1-3 family homes), the only commercial/residential split the city posts; other words in the same value still match the type columns (Commercial New Building). |
| `sort` | string | No | Order, newest or largest first, missing values last. Defaults to issued_desc, or applied_desc when only application dates are filtered. |
| `status` | string | No | Words matched against the status and its code, for example Issued, In Review, Finaled, Withdrawn, Expired. |
| `zip` | string | No | Five-digit site ZIP code, for example 45202. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "uhjb-xac9",
    "name": "Cincinnati Building Permits",
    "portal": "data.cincinnati-oh.gov",
    "updated_at": "2026-12-28T13:02:20Z",
    "url": "https://data.cincinnati-oh.gov/d/uhjb-xac9"
  },
  "jurisdiction": {
    "county": "Hamilton County",
    "name": "City of Cincinnati",
    "state": "OH"
  },
  "license": {
    "attribution": "City of Cincinnati: Cincinnati Building Permits (https://data.cincinnati-oh.gov/d/uhjb-xac9)",
    "name": "Public Domain",
    "url": "https://data.cincinnati-oh.gov/d/uhjb-xac9"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473619685,
  "records": [
    {
      "address": "1255 IDA ST",
      "applied_date": "2026-12-24",
      "city": "CINCINNATI",
      "completed_date": null,
      "contractors": [
        {
          "company": "WILLIS ONE HOUR HEATING & AIR",
          "license_number": null,
          "name": null,
          "phone": null,
          "role": "contractor"
        }
      ],
      "description": "HVAC",
      "expires_date": "2027-12-24",
      "housing_units": 1,
      "issued_date": "2026-12-24",
      "latitude": null,
      "license": {
        "attribution": "City of Cincinnati: Cincinnati Building Permits (https://data.cincinnati-oh.gov/d/uhjb-xac9)",
        "name": "Public Domain",
        "url": "https://data.cincinnati-oh.gov/d/uhjb-xac9"
      },
      "longitude": null,
      "neighborhood": null,
      "parcel_id": "007300030228",
      "permit_class": "RCO",
      "permit_number": "2026P11342",
      "permit_type": "HVAC",
      "source_url": "http://cagis.hamilton-co.org/opal/apd.aspx?QSPerm=2026P11342",
      "square_feet": null,
      "state": "OH",
      "status": "Permit Issued",
      "valuation_usd": 24000,
      "work_class": "Existing",
      "zip": "45202"
    }
  ],
  "source_url": "https://data.cincinnati-oh.gov/resource/uhjb-xac9.json?%24order=issueddate+DESC+NULL+LAST%2C+permitnum+DESC%2C+%3Aid&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of permit records returned in the current response page. |
| `next_cursor` | The pagination token to provide in subsequent requests to retrieve the next page of records. |
| `dataset.updated_at` | The ISO 8601 timestamp indicating when the underlying municipal dataset was last refreshed. |
| `records[].permit_number` | The identifier assigned to the permit, which may recur across multiple rows for combination permits. |
| `records[].permit_class` | The applicable building code classification, such as OBC for commercial/multi-family or RCO for 1-3 family residential. |
| `records[].permit_type` | The category of work authorized by this specific permit row, such as HVAC or Plumbing Permits. |
| `records[].status` | The current processing or lifecycle status of the permit item, such as Permit Issued or In Review. |
| `records[].valuation_usd` | The estimated project cost associated with this work item, expressed in US dollars. |
| `records[].parcel_id` | The 12-digit Hamilton County parcel number where the permitted work takes place. |
| `records[].contractors[].company` | The registered business name of the contractor tied to the permit. |

### Notes

- Pagination is handled using `limit` and `cursor`, with an empty page returning a `count` of 0.
- Date parameters `applied_since`, `applied_until`, `issued_since`, and `issued_until` must follow the `YYYY-MM-DD` format.
- Addresses match the portion before a comma and standardize common street suffixes and directional words to municipal abbreviations.
- To view all work items and contact records combined under a single permit identifier, use [data-cincinnati-oh/get-permit](get-permit.md), or analyze company volumes with [data-cincinnati-oh/contractor-activity](contractor-activity.md).
- Data comes from City of Cincinnati Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cincinnati-oh/search-permits.json`](../../../catalog/models/data-cincinnati-oh/search-permits.json) · Store page: https://www.sandbase.ai/model/data-cincinnati-oh/search-permits
