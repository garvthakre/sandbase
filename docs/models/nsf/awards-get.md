# U.S. National Science Foundation Awards Get API: pricing, parameters and code examples

`nsf/awards-get` · data API · U.S. National Science Foundation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-national-science-foundation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nsf%2Fawards-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull NSF award details by award ID or URL, including project abstracts, obligated funding amounts, investigator profiles, and project outcomes reports.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fawards-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fawards-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nsf/awards-get", "id": "2624343"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nsf/awards-get', {'id': '2624343'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nsf/awards-get", {
  "id": "2624343"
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
	result, err := c.Run(ctx, "nsf/awards-get", sandbase.Params{
		"id": "2624343",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nsf/awards-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | NSF award id (e.g. 2624343), an Award API URL or an awardsearch showAward URL.  |
| `include_outcomes` | boolean |  | Also fetch the Project Outcomes Report. Default false.  |

## Details

Retrieves detailed information for a single U.S. National Science Foundation (NSF) award, including project metadata, funding amounts, principal investigator details, and the project abstract. It requires an award identifier or supported NSF URL, with an optional flag to include the Project Outcomes Report.

### Use cases

- Fetching full award details and abstract text for a specific grant ID.
- Checking obligated funding amounts and active status for grant compliance tracking.
- Retrieving the Project Outcomes Report for closed research awards.
- Identifying lead investigators and recipient institutions for academic research analytics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nsf/awards-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "2624343"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | NSF award id (e.g. 2624343), an Award API URL or an awardsearch showAward URL. |
| `include_outcomes` | boolean | No | Also fetch the Project Outcomes Report. Default false. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "This Research Infrastructure Improvement (RII) EPSCoR Research Fellows project provides a fellowship to an Assistant professor and training for a graduate st...",
  "active": true,
  "award_date": "2026-08-13",
  "award_url": "https://www.nsf.gov/awardsearch/showAward?AWD_ID=2624343",
  "awardee_city": "BOZEMAN",
  "awardee_country_code": "US",
  "awardee_name": "Montana State University",
  "awardee_state_code": "MT",
  "cfda_number": "47.083",
  "co_pd_pis": [],
  "dir_abbr": "OD",
  "div_abbr": "OIA",
  "estimated_total_amount": 235639,
  "expiration_date": "2029-08-31",
  "fund_program_name": "EPSCoR RII: EPSCoR Research Fe",
  "funds_obligated_amount": 235639,
  "id": "2624343",
  "latest_amendment_date": "2026-08-13",
  "managing_pec": "196Y00",
  "pd_pi_name": "Andrew Felton",
  "pi_email": "andrew.felton2@montana.edu",
  "pi_id": "269984766",
  "po_name": "Chinonye Nnakwe",
  "prog_ele_code": "196Y00",
  "prog_ref_code": "9150",
  "publication_id": "awards/2624343@2026-08-13",
  "retrieved_at": "2026-12-28T15:58:23Z",
  "source_record_id": "2624343",
  "source_url": "https://api.nsf.gov/services/v1/awards/2624343.json",
  "start_date": "2027-09-01",
  "title": "EPSCoR Research Fellows: NSF: The role of vegetation phenology in grassland sensitivity to extreme drought",
  "trans_type": "Standard Grant",
  "uei_number": "EJ3UF7TK8RT5",
  "upstream_requests": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique identifier for the NSF award. |
| `title` | Title of the funded project or grant. |
| `abstract` | Full text description outlining the project goals, methodology, and scope. |
| `active` | Boolean flag indicating whether the award is currently active. |
| `awardee_name` | Name of the institution or organization receiving the grant. |
| `estimated_total_amount` | Estimated total award amount across the project lifetime, in US dollars. |
| `funds_obligated_amount` | Actual funds obligated to the project to date, in US dollars. |
| `start_date` | Official project start date, formatted as YYYY-MM-DD. |
| `expiration_date` | Scheduled project end date, formatted as YYYY-MM-DD. |
| `pd_pi_name` | Name of the primary project director or principal investigator. |

### Notes

- The `id` parameter accepts a standard numeric award ID (such as `2624343`), an NSF Award API URL, or an NSF award search URL.
- Setting `include_outcomes` to `true` retrieves the Project Outcomes Report, which returns null if the grant is still open.
- To discover award IDs across specific programs, dates, or organizations, use [nsf/awards-search](awards-search.md) or [nsf/awards-list](awards-list.md).
- Data comes from U.S. National Science Foundation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nsf/awards-get.json`](../../../catalog/models/nsf/awards-get.json) · Store page: https://www.sandbase.ai/model/nsf/awards-get
