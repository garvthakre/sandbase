# HUD FHA Approved Condominiums search Condos API: pricing, parameters and code examples

`entp-hud/search-condos` · data API · HUD FHA Approved Condominiums search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hud-fha-approved-condominiums-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=entp-hud%2Fsearch-condos#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need to find FHA-approved (or expired/rejected/withdrawn) condominium projects by location, name or id, or to enumerate a state's or county's projects page by page before reading a project's detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=entp-hud%2Fsearch-condos#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=entp-hud%2Fsearch-condos#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "entp-hud/search-condos", "condo_id": "A014977"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('entp-hud/search-condos', {'condo_id': 'A014977'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("entp-hud/search-condos", {
  "condo_id": "A014977"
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
	result, err := c.Run(ctx, "entp-hud/search-condos", sandbase.Params{
		"condo_id": "A014977",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/entp-hud/search-condos` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit zip code, or its leading digits. Pattern: ^[0-9]{1,5}$.  |
| `city` | string |  | City name, full or partial (the site's field takes up to 17 characters).  |
| `page` | number |  | 1-based page of 25 rows (the site's fixed window). Fails with not_found past the last page.  |
| `sort` | string |  | The site's Sorted By option.  |
| `state` | string |  | Two-letter USPS code of the 50 states, DC, GU, PR or VI, as offered by the site's State list. Omit for all states.  |
| `county` | string |  | County name, full or partial (e.g. MIAMI-DADE). The site matches it as a prefix, case-insensitively.  |
| `status` | string |  | Approval status filter (the site's Status list: All, Approved, Expired, Rejected, Withdrawn).  |
| `condo_id` | string |  | FHA condo project id, full (a letter and six digits, e.g. A014977) or a leading part of it.  |
| `condo_name` | string |  | Condo name, full or partial (up to 30 characters).  |
| `search_type` | string |  | The site's Search Type: `project` returns the initial submission (phase 001) of each project, `submission` the later phases (002 and up), `both` everything.  |
| `status_date_to` | string |  | Latest status date, YYYY-MM-DD (sent as the site's End Date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `status_date_from` | string |  | Earliest status date, YYYY-MM-DD (sent as the site's Begin Date mm/dd/yyyy). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API searches the HUD FHA Condominiums List for approved, expired, rejected, or withdrawn condo projects. It filters by location (state, county, city, zip), condo ID, condo name, status, submission phase, and status date range. Requests require at least one specific search filter beyond status, search type, and sort.

### Use cases

- Verify whether a specific condominium development currently holds active FHA financing approval.
- List all FHA-approved condominium projects located within a specific city, county, or zip code.
- Monitor condo projects with approvals expiring within a specified date range.
- Look up initial project IDs and phase numbers prior to fetching detailed records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/entp-hud/search-condos" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"condo_id": "A014977"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City name, full or partial (the site's field takes up to 17 characters). |
| `condo_id` | string | No | FHA condo project id, full (a letter and six digits, e.g. A014977) or a leading part of it. |
| `condo_name` | string | No | Condo name, full or partial (up to 30 characters). |
| `county` | string | No | County name, full or partial (e.g. MIAMI-DADE). The site matches it as a prefix, case-insensitively. |
| `page` | number | No | 1-based page of 25 rows (the site's fixed window). Fails with not_found past the last page. |
| `search_type` | string | No | The site's Search Type: `project` returns the initial submission (phase 001) of each project, `submission` the later phases (002 and up), `both` everything. |
| `sort` | string | No | The site's Sorted By option. |
| `state` | string | No | Two-letter USPS code of the 50 states, DC, GU, PR or VI, as offered by the site's State list. Omit for all states. |
| `status` | string | No | Approval status filter (the site's Status list: All, Approved, Expired, Rejected, Withdrawn). |
| `status_date_from` | string | No | Earliest status date, YYYY-MM-DD (sent as the site's Begin Date mm/dd/yyyy). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `status_date_to` | string | No | Latest status date, YYYY-MM-DD (sent as the site's End Date). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `zip` | string | No | 5-digit zip code, or its leading digits. Pattern: ^[0-9]{1,5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "as_of": "12/28/2026",
  "as_of_iso": "2026-12-28",
  "count": 1,
  "from": 1,
  "observed_at_ms": 1798476580217,
  "page": 1,
  "page_count": 1,
  "page_size": 25,
  "query": {
    "city": null,
    "condo_id": "A014977",
    "condo_name": null,
    "county": null,
    "search_type": "both",
    "sort": "condo_name",
    "state": null,
    "status": "all",
    "status_date_from": null,
    "status_date_to": null,
    "zip": null
  },
  "results": [
    {
      "address": "55 SE 6TH ST, MIAMI, FL 33131",
      "approval_method": "HRAP",
      "city": "MIAMI",
      "comments_url": "https://entp.hud.gov/idapp/html/condoshare.cfm?condo_id=A014977&condo_phase=001&condo_name=500%20BRICKELL%20WEST",
      "composition": "313 Units . BMH",
      "condo_id": "A014977",
      "condo_name": "500 BRICKELL WEST",
      "county": "MIAMI-DADE COUNTY",
      "detail_url": "https://entp.hud.gov/idapp/html/f17condo-maint.cfm?key=A014977&phase=001&mode=Q&came_from=oth",
      "document_status": "Recorded/Uploaded",
      "expiration_date": "03/31/2028",
      "expiration_date_iso": "2028-03-31",
      "expired": false,
      "fha_concentration_pct": 0,
      "has_comments": true,
      "manufactured_housing": false,
      "state": "FL",
      "status": "Approved",
      "status_date": "03/31/2025",
      "status_date_iso": "2025-03-31",
      "street": "55 SE 6TH ST",
      "submission": "001",
      "zip": "33131"
    }
  ],
  "source_url": "https://entp.hud.gov/idapp/html/condo1.cfm",
  "to": 1,
  "total_records": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_records` | Total number of condominium records matching the query criteria across all pages. |
| `page` | Current 1-based page number returned. |
| `page_count` | Total number of available pages based on the fixed page size of 25 records. |
| `results[].condo_id` | HUD-assigned identifier for the condominium project, typically formatted as a letter followed by six digits. |
| `results[].submission` | Project submission or phase number, such as '001' for initial submissions or higher values for subsequent phases. |
| `results[].status` | FHA approval status for the condominium, such as 'Approved', 'Expired', 'Rejected', or 'Withdrawn'. |
| `results[].expiration_date_iso` | Date when the FHA approval expires, formatted as YYYY-MM-DD. |
| `results[].fha_concentration_pct` | Current percentage of units in the condominium project backed by FHA loans. |
| `results[].has_comments` | Boolean flag indicating whether shareable comments or conditions exist for this project. |
| `results[].approval_method` | Method used to approve the condo, such as HRAP (HUD Review and Approval Process) or DELRAP (Direct Endorsement Lender Review and Approval Process). |

### Notes

- Results are paginated in fixed windows of 25 items per page; requesting a `page` number beyond `page_count` returns a not_found error.
- At least one filter criterion other than `status`, `search_type`, and `sort` is required for a valid search.
- Queries with no matches return an empty `results` array with `total_records` set to 0.
- Use the returned `condo_id` and `submission` values to query [entp-hud/get-condo-project](get-condo-project.md) for full project details or [entp-hud/get-condo-comments](get-condo-comments.md) when `has_comments` is true.
- Data comes from HUD FHA Approved Condominiums search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/entp-hud/search-condos.json`](../../../catalog/models/entp-hud/search-condos.json) · Store page: https://www.sandbase.ai/model/entp-hud/search-condos
