# CMS data.cms.gov Clinician Procedure Volume Nursing Homes API: pricing, parameters and code examples

`data-cms/clinician-procedure-volume-nursing-homes` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fclinician-procedure-volume-nursing-homes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Medicare/Medicaid nursing homes and compare their CMS five-star ratings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-nursing-homes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-nursing-homes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/clinician-procedure-volume-nursing-homes", "city": "ROCHESTER", "state": "MN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/clinician-procedure-volume-nursing-homes', {'city': 'ROCHESTER', 'state': 'MN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/clinician-procedure-volume-nursing-homes", {
  "city": "ROCHESTER",
  "state": "MN"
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
	result, err := c.Run(ctx, "data-cms/clinician-procedure-volume-nursing-homes", sandbase.Params{
		"city": "ROCHESTER",
		"state": "MN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/clinician-procedure-volume-nursing-homes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name, exact match, case-insensitive.  |
| `name` | string |  | Case-insensitive substring of the nursing home name.  |
| `limit` | number |  | Results per page.  |
| `state` | string |  | Two-letter USPS state or territory code. Pattern: ^[A-Za-z]{2}$.  |
| `offset` | number |  | Results to skip; pass next_offset from the previous page.  |
| `zip_code` | string |  | Five-digit ZIP code, exact match. Pattern: ^[0-9]{5}$.  |
| `star_rating` | number |  | Only facilities with exactly this star rating.  |

## Details

This API searches CMS Nursing Home Care Compare provider records by location, facility name, or overall star rating. Each result includes the facility's CMS Certification Number (CCN), address, certified bed count, ratings across multiple care categories, Special Focus Facility status, and abuse flag indicators. Requests require at least one geographic or name filter: state, city, zip_code, or name.

### Use cases

- Filter nursing homes within a specific ZIP code or city by minimum overall star rating.
- Identify facilities designated as Special Focus Facility candidates or flagged with an abuse icon in a given state.
- Retrieve facility CCNs to look up detailed inspection and staffing history in companion endpoints.
- Audit bed capacities and ownership structures across non-profit and for-profit nursing homes in a region.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/clinician-procedure-volume-nursing-homes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city": "ROCHESTER", "state": "MN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City name, exact match, case-insensitive. |
| `limit` | number | No | Results per page. |
| `name` | string | No | Case-insensitive substring of the nursing home name. |
| `offset` | number | No | Results to skip; pass next_offset from the previous page. |
| `star_rating` | number | No | Only facilities with exactly this star rating. |
| `state` | string | No | Two-letter USPS state or territory code. Pattern: ^[A-Za-z]{2}$. |
| `zip_code` | string | No | Five-digit ZIP code, exact match. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 25,
  "next_offset": null,
  "offset": 0,
  "results": [
    {
      "abuse_icon": false,
      "address": "4001 19TH AVENUE NORTHWEST",
      "ccn": "245153",
      "certified_beds": 62,
      "city": "ROCHESTER",
      "county": "Olmsted",
      "health_inspection_rating": 3,
      "name": "MADONNA TOWERS OF ROCHESTER",
      "overall_rating": 3,
      "ownership_type": "Non profit - Corporation",
      "phone": "5072883911",
      "provider_type": "Medicare and Medicaid",
      "quality_measure_rating": 2,
      "special_focus_status": null,
      "staffing_rating": 4,
      "state": "MN",
      "zip_code": "55901"
    }
  ],
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/4pq5-n9py/0?conditions%5B0%5D%5Bproperty%5D=state&conditions%5B0%5D%5Bvalue%5D=MN&conditions%5B1%5D%...",
  "total": 7
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].ccn` | The six-digit CMS Certification Number uniquely identifying the nursing home provider. |
| `results[].name` | The legal or operating name of the nursing home facility. |
| `results[].certified_beds` | The total number of federally certified Medicare and Medicaid beds at the facility. |
| `results[].overall_rating` | The overall CMS star rating on a scale from 1 (lowest) to 5 (highest). |
| `results[].health_inspection_rating` | The CMS star rating evaluating state health inspection and survey findings, from 1 to 5. |
| `results[].staffing_rating` | The CMS star rating based on reported nurse staffing hours per resident day, from 1 to 5. |
| `results[].abuse_icon` | Boolean flag indicating whether the facility was cited for abuse violations on recent inspection cycles. |
| `results[].special_focus_status` | The Special Focus Facility designation status, such as 'SFF Candidate', or null if not applicable. |
| `total` | The total number of nursing homes matching the search criteria across all pages. |
| `next_offset` | The pagination offset value to pass into the next query, or null if there are no additional pages. |

### Notes

- Queries require at least one of `state` (two-letter code), `city`, `zip_code` (five digits), or `name`.
- Pagination is controlled using `limit` and `offset`, with `next_offset` pointing to the subsequent page.
- Use the returned CCN with [data-cms/clinician-procedure-volume-nursing-home](clinician-procedure-volume-nursing-home.md) to fetch detailed staffing, inspection penalties, and chain ownership.
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/clinician-procedure-volume-nursing-homes.json`](../../../catalog/models/data-cms/clinician-procedure-volume-nursing-homes.json) · Store page: https://www.sandbase.ai/model/data-cms/clinician-procedure-volume-nursing-homes
