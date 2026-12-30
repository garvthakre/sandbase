# Los Angeles Certificates of Occupancy Search Certificates API: pricing, parameters and code examples

`data-lacity/search-certificates` · data API · Los Angeles Certificates of Occupancy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/los-angeles-certificates-of-occupancy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-lacity%2Fsearch-certificates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Certificate history at a Los Angeles address or parcel, a contractor's completed jobs, newly completed buildings (new construction, ADUs, pools) since a date, large projects.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-lacity%2Fsearch-certificates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-lacity%2Fsearch-certificates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-lacity/search-certificates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-lacity/search-certificates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-lacity/search-certificates", {});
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
	result, err := c.Run(ctx, "data-lacity/search-certificates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-lacity/search-certificates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit site ZIP code, e.g. 91343. Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | issued_desc: newest certificate first; valuation_desc: largest permit valuation first.  |
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]{1,7}$.  |
| `status` | string |  | Words matched against the certificate status: issued, corrected, superseded, reactivated.  |
| `min_units` | number |  | Only certificates for buildings with at least this many residential dwelling units.  |
| `parcel_id` | string |  | Los Angeles County APN, 2656-008-013 or 2656008013: every certificate on that parcel. Pattern: ^[0-9]{4}[- ]?[0-9]{3}[- ]?[0-9]{3}$.  |
| `contractor` | string |  | Contractor business name words, case-insensitive, matched in order: Shapell Homes, Hillcrest Construction. owner-builder finds owner-builder permits.  |
| `description` | string |  | Words matched in order against the work description: ADU, garage conversion, SFD, solar.  |
| `permit_type` | string |  | Words matched against permit type, sub-type and occupancy group: Bldg-New, addition, pool, apartment, commercial, R3.  |
| `issued_since` | string |  | Only certificates issued on or after this day (cofo_issue_date), YYYY-MM-DD. Poll for new certificates with this and the default sort. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Only certificates issued on or before this day (cofo_issue_date), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Street address words, case-insensitive, matched in order: 15133 W Plummer St, 9503 Andora Pl. Text after a comma and unit numbers are ignored, a final Street/Avenue/Boulevard is abbreviated, and the direction after the…  |
| `min_valuation` | number |  | Only certificates whose permit valuation is at least this many US dollars.  |
| `license_number` | string |  | California contractor licence number (CSLB), exact: 1001034. Pattern: ^[0-9]{1,10}$.  |

## Details

This API searches City of Los Angeles certificates of occupancy from the LADBS dataset by address, parcel APN, contractor, permit type, work description, and issue date. Results can be sorted by newest issue date or largest valuation. Each match returns certificate numbers, closed permit numbers, location details, valuation, square footage, and contractor licensing info.

### Use cases

- Verify the completed certificate of occupancy history for a specific Los Angeles parcel or street address.
- Track newly completed ADUs, pools, or new residential buildings issued since a specific date.
- Audit completed construction projects and building permits closed by a specific contractor license number.
- Identify large-scale commercial or multi-family construction completions by filtering on minimum valuation or residential dwelling units.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-lacity/search-certificates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Street address words, case-insensitive, matched in order: 15133 W Plummer St, 9503 Andora Pl. Text after a comma and unit numbers are ignored, a final Street/Avenue/Boulevard is abbreviated, and the direction after the house number is optional. Put the ZIP in zip. |
| `contractor` | string | No | Contractor business name words, case-insensitive, matched in order: Shapell Homes, Hillcrest Construction. owner-builder finds owner-builder permits. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]{1,7}$. |
| `description` | string | No | Words matched in order against the work description: ADU, garage conversion, SFD, solar. |
| `issued_since` | string | No | Only certificates issued on or after this day (cofo_issue_date), YYYY-MM-DD. Poll for new certificates with this and the default sort. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Only certificates issued on or before this day (cofo_issue_date), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `license_number` | string | No | California contractor licence number (CSLB), exact: 1001034. Pattern: ^[0-9]{1,10}$. |
| `limit` | number | No | Records per page. |
| `min_units` | number | No | Only certificates for buildings with at least this many residential dwelling units. |
| `min_valuation` | number | No | Only certificates whose permit valuation is at least this many US dollars. |
| `parcel_id` | string | No | Los Angeles County APN, 2656-008-013 or 2656008013: every certificate on that parcel. Pattern: ^[0-9]{4}[- ]?[0-9]{3}[- ]?[0-9]{3}$. |
| `permit_type` | string | No | Words matched against permit type, sub-type and occupancy group: Bldg-New, addition, pool, apartment, commercial, R3. |
| `sort` | string | No | issued_desc: newest certificate first; valuation_desc: largest permit valuation first. |
| `status` | string | No | Words matched against the certificate status: issued, corrected, superseded, reactivated. |
| `zip` | string | No | Five-digit site ZIP code, e.g. 91343. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "3f9m-afei",
    "name": "Building and Safety Certificate of Occupancy",
    "portal": "data.lacity.org",
    "updated_at": "2026-12-28T14:08:35Z",
    "url": "https://data.lacity.org/d/3f9m-afei"
  },
  "jurisdiction": {
    "county": "Los Angeles County",
    "name": "City of Los Angeles",
    "state": "CA"
  },
  "license": {
    "attribution": "Los Angeles Department of Building and Safety (LADBS): Building and Safety Certificate of Occupancy (https://data.lacity.org/d/3f9m-afei)",
    "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
    "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473264848,
  "records": [
    {
      "address": "15744 W TUBA ST",
      "applied_date": null,
      "city": "Los Angeles",
      "cofo_number": "296474",
      "completed_date": "2026-12-24",
      "contractors": [],
      "description": "ePlan: CONVERT EXISTING GARAGE WITH ADDITION INTO A 2-STORY (32' X 20'",
      "expires_date": null,
      "housing_units": null,
      "issued_date": "2026-12-24",
      "latitude": null,
      "license": {
        "attribution": "Los Angeles Department of Building and Safety (LADBS): Building and Safety Certificate of Occupancy (https://data.lacity.org/d/3f9m-afei)",
        "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
        "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
      },
      "longitude": null,
      "parcel_id": "2661-017-003",
      "permit_class": "1 or 2 Family Dwelling",
      "permit_number": "25014-20000-03576",
      "permit_type": "Bldg-Addition",
      "source_url": "https://data.lacity.org/resource/3f9m-afei.json?cofo_number=296474",
      "square_feet": 694,
      "state": "CA",
      "status": "CofO Issued",
      "valuation_usd": 144000,
      "work_class": null,
      "zip": "91343"
    }
  ],
  "source_url": "https://data.lacity.org/resource/3f9m-afei.json?%24order=cofo_issue_date+DESC%2C+cofo_number+DESC%2C+%3Aid&%24limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of certificate records returned in the current response page. |
| `next_cursor` | The pagination cursor string to pass in the subsequent request to retrieve the next page of results. |
| `records[].cofo_number` | The certificate of occupancy number assigned to the completed project. |
| `records[].permit_number` | The PCIS building permit number that this certificate of occupancy officially closes. |
| `records[].parcel_id` | The Los Angeles County Assessor Parcel Number (APN) associated with the property. |
| `records[].issued_date` | The date the certificate of occupancy was issued, formatted as YYYY-MM-DD. |
| `records[].valuation_usd` | The total project valuation stated on the permit, in US dollars. |
| `records[].square_feet` | The total floor area of the permitted work, measured in square feet. |
| `records[].contractors[].license_number` | The California State License Board (CSLB) contractor license number. |
| `records[].status` | The current status of the certificate, such as 'CofO Issued'. |

### Notes

- LADBS updates this data weekly on Mondays; poll for newly finalized work using `issued_since` with the default sort `issued_desc`.
- Paginate using the `next_cursor` value returned in the response alongside the same filter parameters; empty query matches return a standard 200 response with `count` set to 0.
- To retrieve every available column for an individual record, use [data-lacity/get-certificate](get-certificate.md); to aggregate volume and performance metrics by builder, use [data-lacity/contractor-activity](contractor-activity.md).
- Data comes from Los Angeles Certificates of Occupancy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-lacity/search-certificates.json`](../../../catalog/models/data-lacity/search-certificates.json) · Store page: https://www.sandbase.ai/model/data-lacity/search-certificates
