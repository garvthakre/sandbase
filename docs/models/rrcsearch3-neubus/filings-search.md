# Railroad Commission of Texas Filings Search API: pricing, parameters and code examples

`rrcsearch3-neubus/filings-search` · data API · Railroad Commission of Texas · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railroad-commission-of-texas.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rrcsearch3-neubus%2Ffilings-search#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Finding a Texas Railroad Commission filing by company, such as a gas utility's annual report (profile 13) or an operator's P-5 organization report (profile 77).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rrcsearch3-neubus%2Ffilings-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rrcsearch3-neubus%2Ffilings-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rrcsearch3-neubus/filings-search", "company_name": "ATMOS ENERGY CORP., MID-TEX DIV.", "profile_id": 3}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rrcsearch3-neubus/filings-search', {'company_name': 'ATMOS ENERGY CORP., MID-TEX DIV.', 'profile_id': 3})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rrcsearch3-neubus/filings-search", {
  "company_name": "ATMOS ENERGY CORP., MID-TEX DIV.",
  "profile_id": 3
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
	result, err := c.Run(ctx, "rrcsearch3-neubus/filings-search", sandbase.Params{
		"company_name": "ATMOS ENERGY CORP., MID-TEX DIV.",
		"profile_id": 3,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rrcsearch3-neubus/filings-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Results page, from 1 (default 1).  |
| `match` | string |  | exact (default): records whose field equals company_name, case and punctuation included. contains: what the portal's own search returns for the text.  |
| `page_size` | number |  | Records per page (default 25).  |
| `profile_id` | number | yes | The portal's search profile: 3 Surface Commingling Permits (P-17); 5 Disposal Permits (W-14); 7 Injection-Storage Test Reports; 9 Dry Holes; 11 Oil & Gas Hearings; 12 Pipeline Permits (T-4); 13 Gas Utility Annual…  |
| `company_name` | string | yes | The company name as the portal files it, such as ATMOS ENERGY CORP., MID-TEX DIV. No * or %.  |
| `company_field` | string |  | The profile's field to match; required only on profiles 45 (applicant_name or operator_name) and 83 (first_operator or second_operator).  |
| `include_files` | boolean |  | List each record's files (default true); false returns index fields only and is faster.  |

## Details

This API searches imaged regulatory filings submitted to the Railroad Commission of Texas (RRC) for a specified company. It requires a target company name and a numeric profile ID corresponding to the specific filing category, such as gas utility annual reports or pipeline permits. The response returns the indexed metadata fields for each matching record and optionally includes file details such as file IDs, names, and sizes.

### Use cases

- Retrieve annual financial and operational reports for a gas utility using profile ID 13.
- Look up operator P-5 Organization Report filings using profile ID 77 to confirm active organizational status.
- Search for historical surface commingling permits (Form P-17) associated with an oil and gas operator.
- Locate environmental site remediation records filed under an applicant or operator name in profile 45.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rrcsearch3-neubus/filings-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_name": "ATMOS ENERGY CORP., MID-TEX DIV.", "profile_id": 3}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_field` | string | No | The profile's field to match; required only on profiles 45 (applicant_name or operator_name) and 83 (first_operator or second_operator). |
| `company_name` | string | Yes | The company name as the portal files it, such as ATMOS ENERGY CORP., MID-TEX DIV. No * or %. |
| `include_files` | boolean | No | List each record's files (default true); false returns index fields only and is faster. |
| `match` | string | No | exact (default): records whose field equals company_name, case and punctuation included. contains: what the portal's own search returns for the text. |
| `page` | number | No | Results page, from 1 (default 1). |
| `page_size` | number | No | Records per page (default 25). |
| `profile_id` | number | Yes | The portal's search profile: 3 Surface Commingling Permits (P-17); 5 Disposal Permits (W-14); 7 Injection-Storage Test Reports; 9 Dry Holes; 11 Oil & Gas Hearings; 12 Pipeline Permits (T-4); 13 Gas Utility Annual Report; 14 Gas Services Dockets; 15 Well Log (WL); 17 Oil and Gas Well Records; 20 Injection/Disposal & Reservoir Gas Storage Permits (H-1); 23 Groundwater Protection Determination Letters; 27 District Office; 28 Skim Oil Reports (P-18); 29 Transportation/Storage Reports (T-1); 45 RRC Site Remediation; 53 Hydrogen Sulfide (H-9); 77 P5 Organization Report; 79 EPS Permits & Facilities (R9/STF/PITS/LF/LT/LA/WHP) LOA/Minor Permits; 81 Special Injection Permits - Class III and V; 82 Hydrocarbon Storage Cavern Permits (H-4); 83 Historical Single Signature P-4; 96 Brine Mining & Cavern Storage Report (H-10H); 97 Enhanced Oil Recovery Projects: H-12, H-13, H-14 Records; 2570 Special Injection Permits - Class VI. Profiles 18, 19 and 84 have no company field. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company_field": "operator_name",
  "company_name": "ATMOS ENERGY CORP., MID-TEX DIV.",
  "has_more": false,
  "match": "exact",
  "page": 1,
  "page_size": 25,
  "profile_id": 3,
  "profile_name": "Surface Commingling Permits (P-17)",
  "records": [],
  "source_url": "https://rrcsearch3.neubus.com/search-profile?profileId=3",
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company_field` | The specific metadata field in the selected profile matched against the company query, such as operator_name. |
| `company_name` | The query string used to match the company name in the RRC portal. |
| `has_more` | A boolean indicating whether additional records exist beyond the current page. |
| `match` | The matching strategy applied during the query, typically exact or contains. |
| `page` | The current page number of the returned result set, starting at 1. |
| `page_size` | The maximum number of records requested per response page. |
| `profile_id` | The numeric identifier of the RRC imaged-records search profile queried. |
| `profile_name` | The human-readable title of the search profile, such as Surface Commingling Permits (P-17). |
| `records` | An array of filing records matching the search criteria, containing index fields and attached file lists. |
| `total` | The total count of filing records matching the search parameters across all pages. |

### Notes

- Wildcard characters such as * or % are not supported in company_name; use match: "contains" for substring queries.
- Profiles 45 and 83 require specifying company_field (such as applicant_name or operator_name), whereas profiles 18, 19, and 84 have no company field and cannot be searched with this endpoint.
- Setting include_files to false excludes attached document metadata to decrease response times.
- To download or inspect the actual documents identified in the records list, pass their file IDs to [rrcsearch3-neubus/filings-file](filings-file.md).
- Data comes from Railroad Commission of Texas and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rrcsearch3-neubus/filings-search.json`](../../../catalog/models/rrcsearch3-neubus/filings-search.json) · Store page: https://www.sandbase.ai/model/rrcsearch3-neubus/filings-search
