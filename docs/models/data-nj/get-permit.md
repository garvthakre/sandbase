# NJ Construction Permit Data Record Details API: pricing, parameters and code examples

`data-nj/get-permit` · data API · NJ Construction Permit Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nj-construction-permit-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-nj%2Fget-permit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_permits, to see every published column of one record, or when you have a NJ permit number and the town.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-nj%2Fget-permit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-nj%2Fget-permit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-nj/get-permit", "record_key": "090540013684"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-nj/get-permit', {'record_key': '090540013684'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-nj/get-permit", {
  "record_key": "090540013684"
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
	result, err := c.Run(ctx, "data-nj/get-permit", sandbase.Params{
		"record_key": "090540013684",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-nj/get-permit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `comu` | string |  | DCA municipality code narrowing permit_number (0905 is Hoboken). Pattern: ^[0-9]{4}$.  |
| `record_key` | string |  | record_key from search_permits (12 digits: DCA municipality code, then record id), e.g. 090540013684. Pattern: ^[0-9]{12}$.  |
| `permit_number` | string |  | Municipal permit number as reported (20250128); case-insensitive exact match.  |

## Details

Returns a single New Jersey construction permit record containing standardized project details and the complete, unedited dataset posted by the Department of Community Affairs (DCA). Requests require either a 12-digit primary key (`record_key`) or a municipal `permit_number`. Supplying a 4-digit municipality code (`comu`) is recommended when querying by permit number to prevent duplicate match errors.

### Use cases

- Retrieve the full fee breakdown and construction volume for a permit discovered through search queries.
- Verify the issuance of a Temporary Certificate of Occupancy or final certificate for a specific Hoboken parcel.
- Access state-reported Census codes and building use classifications for detailed commercial or multi-family project audits.
- Look up complete DCA filing histories using a known municipal permit number and municipal code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-nj/get-permit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"record_key": "090540013684"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `comu` | string | No | DCA municipality code narrowing permit_number (0905 is Hoboken). Pattern: ^[0-9]{4}$. |
| `permit_number` | string | No | Municipal permit number as reported (20250128); case-insensitive exact match. |
| `record_key` | string | No | record_key from search_permits (12 digits: DCA municipality code, then record id), e.g. 090540013684. Pattern: ^[0-9]{12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": null,
  "applied_date": null,
  "city": "HOBOKEN",
  "completed_date": "2026-06-25",
  "contractors": [],
  "description": null,
  "expires_date": null,
  "housing_units": 0,
  "issued_date": "2025-02-20",
  "jurisdiction": {
    "comu": "0905",
    "county": "HUDSON",
    "name": "HOBOKEN",
    "state": "NJ",
    "treasury_code": "0905",
    "type": "CITY"
  },
  "latitude": null,
  "license": {
    "attribution": "New Jersey Department of Community Affairs - Division of Codes & Standards",
    "name": "Public Domain",
    "url": "https://data.nj.gov/d/w9se-dmra"
  },
  "longitude": null,
  "observed_at_ms": 1798476936477,
  "parcel_id": "0905_123_16.01",
  "permit_class": "R-2 Multiple family dwellings, dormitories, etc.",
  "permit_number": "20250128",
  "permit_type": "New",
  "raw": {
    "block": "123",
    "buildfee": "27227",
    "censusdesc": "Out of Scope OTHER",
    "censusnumber": "999",
    "certcount": "4",
    "certdate": "2026-06-25T00:00:00.000",
    "certfee": "0",
    "certtype": "TCO",
    "certtypedesc": "Temporary Certificate of Occupancy",
    "comu": "0905",
    "constcost": "13900000",
    "county": "HUDSON",
    "cubic": "800789",
    "dcafee": "2971",
    "electfee": "20977",
    "elevfee": "0",
    "firefee": "284",
    "lot": "16.01",
    "muniname": "HOBOKEN",
    "munitype": "CITY",
    "otherfee": "0",
    "permitdate": "2025-02-20T00:00:00.000",
    "permitno": "20250128",
    "permitstatusdesc": "Certificate",
    "permittype": "04",
    "permittypedesc": "New",
    "pk": "090540013684",
    "plumbfee": "12095",
    "processdate": "2026-12-07T00:00:00.000",
    "recordid": "40013684",
    "rentgained": "0",
    "salegained": "0",
    "source": "SDL",
    "sourcedesc": "Spatial Data Logic",
    "squarefeet": "68338",
    "status": "C",
    "totalfee": "63554",
    "treasurycode": "0905",
    "usegroup": "R-2",
    "usegroupdesc": "Multiple family dwellings, dormitories, etc."
  },
  "record_key": "090540013684",
  "source_url": "https://data.nj.gov/resource/w9se-dmra.json?pk=090540013684",
  "square_feet": 68338,
  "state": "NJ",
  "status": "Temporary Certificate of Occupancy",
  "valuation_usd": 13900000,
  "work_class": "Out of Scope OTHER",
  "zip": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `record_key` | The unique 12-digit identifier for the permit, consisting of the 4-digit municipality code followed by the record ID. |
| `jurisdiction.comu` | The 4-digit New Jersey Department of Community Affairs municipality code identifying the local jurisdiction. |
| `valuation_usd` | The estimated construction cost declared for the permit, denominated in whole US dollars. |
| `square_feet` | The total floor area covered by the construction permit, measured in square feet. |
| `raw.block` | The municipal tax block designation for the subject property as reported by the municipality. |
| `raw.lot` | The municipal tax lot designation for the subject property as reported by the municipality. |
| `raw.certtype` | The short code indicating the certificate status, such as 'TCO' for a Temporary Certificate of Occupancy. |
| `raw.totalfee` | The total permit and inspection fees assessed across building, electrical, plumbing, fire, and state DCA charges, in whole dollars. |
| `raw.cubic` | The total enclosed volume of the building or addition, reported in cubic feet. |

### Notes

- Prefer passing `record_key` obtained from [data-nj/search-permits](search-permits.md) rather than `permit_number`, as municipal permit numbers repeat across different towns and can trigger `invalid_input` errors if ambiguous.
- When querying by `permit_number`, narrow the search by supplying the 4-digit DCA municipality code in `comu` (refer to [data-nj/municipalities](municipalities.md) for valid codes).
- Unmatched records return a `not_found` error, while non-unique `permit_number` queries return an `invalid_input` response that lists the conflicting `record_key` values.
- Data comes from NJ Construction Permit Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-nj/get-permit.json`](../../../catalog/models/data-nj/get-permit.json) · Store page: https://www.sandbase.ai/model/data-nj/get-permit
