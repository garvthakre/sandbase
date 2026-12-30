# Analyze Boston Zoning Appeals Search Zoning Appeals API: pricing, parameters and code examples

`data-boston/zoning-appeals-search-zoning-appeals` · data API · Analyze Boston · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/analyze-boston.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-boston%2Fzoning-appeals-search-zoning-appeals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for land-use decisions in Boston: upcoming hearings (hearing_since today, sort hearing_asc), decisions since a day (decided_since, sort decided_desc), new appeals (received_since), or the appeal behind a permit…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fzoning-appeals-search-zoning-appeals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fzoning-appeals-search-zoning-appeals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-boston/zoning-appeals-search-zoning-appeals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-boston/zoning-appeals-search-zoning-appeals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-boston/zoning-appeals-search-zoning-appeals", {});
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
	result, err := c.Run(ctx, "data-boston/zoning-appeals-search-zoning-appeals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-boston/zoning-appeals-search-zoning-appeals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit ZIP code (02127). Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | received_desc: newest received first; hearing_desc or hearing_asc by hearing day; decided_desc: newest decision first. Rows without the sort day come last.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `status` | string |  | Case-insensitive substring of the status: scheduled, concluded, finalized, closed, community process, submitted.  |
| `contact` | string |  | Case-insensitive substring of the contact name (often the attorney or architect).  |
| `decision` | string |  | Case-insensitive substring of the decision code: approved, appprov, denied, deniedprej, withdraw. app matches both approvals and denied both denials.  |
| `appeal_type` | string |  | Zoning or building code appeal.  |
| `neighborhood` | string |  | Case-insensitive substring of the neighborhood or mailing city (Dorchester, Jamaica Plain).  |
| `address_param` | string |  | Street line, case-insensitive substring (50 Cromwell Road, 840 Columbus Ave). Text after a comma is ignored; a trailing Street, Avenue, Road, Boulevard, Place and similar becomes ISD's abbreviation (ST, AV, RD, BL,…  |
| `appeal_number` | string |  | ZBA appeal number, exact (BOA1686634). Pattern: ^[A-Za-z0-9]+$.  |
| `decided_since` | string |  | Only appeals with a final decision on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `decided_until` | string |  | Only appeals with a final decision on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `hearing_since` | string |  | Only appeals with a hearing on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `hearing_until` | string |  | Only appeals with a hearing on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `permit_number` | string |  | Parent permit application number, exact (ERT1651415). Pattern: ^[A-Za-z0-9]+$.  |
| `received_since` | string |  | Only appeals received on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `received_until` | string |  | Only appeals received on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `zoning_district` | string |  | Case-insensitive substring of the BPDA zoning district (North End, Roxbury Neighborhood).  |

## Details

This API searches Boston Zoning Board of Appeal (ZBA) cases filed when a permit application is refused under the building or zoning code. It returns appeal identifiers, linked permit application numbers, project descriptions, hearing dates, and final decisions. Queries can be filtered by address, location attributes, appeal status, decision codes, or relevant date ranges.

### Use cases

- Track upcoming ZBA public hearings by filtering with `hearing_since` and sorting by `hearing_asc`.
- Monitor newly submitted zoning appeals using `received_since` to detect community development filings.
- Inspect the zoning appeal history or decision status associated with a specific permit number.
- Audit recent board decisions across a specific neighborhood using `decided_since` and `neighborhood`.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-boston/zoning-appeals-search-zoning-appeals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Street line, case-insensitive substring (50 Cromwell Road, 840 Columbus Ave). Text after a comma is ignored; a trailing Street, Avenue, Road, Boulevard, Place and similar becomes ISD's abbreviation (ST, AV, RD, BL, PL). Ranges are written 140-148 Brookline AV, so a number inside a range does not match. |
| `appeal_number` | string | No | ZBA appeal number, exact (BOA1686634). Pattern: ^[A-Za-z0-9]+$. |
| `appeal_type` | string | No | Zoning or building code appeal. |
| `contact` | string | No | Case-insensitive substring of the contact name (often the attorney or architect). |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `decided_since` | string | No | Only appeals with a final decision on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `decided_until` | string | No | Only appeals with a final decision on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `decision` | string | No | Case-insensitive substring of the decision code: approved, appprov, denied, deniedprej, withdraw. app matches both approvals and denied both denials. |
| `hearing_since` | string | No | Only appeals with a hearing on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `hearing_until` | string | No | Only appeals with a hearing on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `neighborhood` | string | No | Case-insensitive substring of the neighborhood or mailing city (Dorchester, Jamaica Plain). |
| `permit_number` | string | No | Parent permit application number, exact (ERT1651415). Pattern: ^[A-Za-z0-9]+$. |
| `received_since` | string | No | Only appeals received on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `received_until` | string | No | Only appeals received on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `sort` | string | No | received_desc: newest received first; hearing_desc or hearing_asc by hearing day; decided_desc: newest decision first. Rows without the sort day come last. |
| `status` | string | No | Case-insensitive substring of the status: scheduled, concluded, finalized, closed, community process, submitted. |
| `zip` | string | No | 5-digit ZIP code (02127). Pattern: ^[0-9]{5}$. |
| `zoning_district` | string | No | Case-insensitive substring of the BPDA zoning district (North End, Roxbury Neighborhood). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "appeals": [
    {
      "address": "342R Temple ST West Roxbury 02132",
      "appeal_number": "BOA1930480",
      "appeal_type": "Zoning",
      "city": "West Roxbury",
      "closed_date": null,
      "contact": "John Barry",
      "decision": null,
      "deferrals": null,
      "ever_deferred": null,
      "final_decision_date": null,
      "hearing_date": null,
      "license": {
        "attribution": "City of Boston Inspectional Services Department, via Analyze Boston (data.boston.gov)",
        "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
        "url": "https://opendatacommons.org/licenses/pddl/1-0/"
      },
      "permit_number": "ERT1928031",
      "project_description": "Erect pool house on lot with existing single family home.  Pool house to include full bath, wet bar, and loft above, as per plans.  Pool house to include 5 f...",
      "received_date": "2026-12-24",
      "source_url": "https://data.boston.gov/api/3/action/datastore_search?resource_id=0f0fa8c2-87ba-45d6-a876-0d177dd02512&filters=%7B%22boa_apno%22%3A%22BOA1930480%22%2C%22pare...",
      "status": "Community Process",
      "submitted_date": "2026-12-22",
      "ward": "20",
      "zip": "02132",
      "zoning_district": "West Roxbury Neighborhood"
    }
  ],
  "count": 25,
  "dataset": {
    "id": "0f0fa8c2-87ba-45d6-a876-0d177dd02512",
    "name": "Zoning Board of Appeal Tracker",
    "portal": "data.boston.gov",
    "updated_at": "2026-12-28T15:00:03Z",
    "url": "https://data.boston.gov/dataset/zoning-board-of-appeal-tracker"
  },
  "jurisdiction": {
    "county": "Suffolk",
    "name": "Boston",
    "state": "MA"
  },
  "license": {
    "attribution": "City of Boston Inspectional Services Department, via Analyze Boston (data.boston.gov)",
    "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
    "url": "https://opendatacommons.org/licenses/pddl/1-0/"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473927745,
  "source_url": "https://data.boston.gov/api/3/action/datastore_search_sql?sql=SELECT+address%2C+status%2C+parent_apno%2C+boa_apno%2C+appeal_type%2C+contact%2C+submitted_date..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `appeals[].appeal_number` | Unique ZBA appeal identifier, formatted as an alphanumeric string beginning with BOA. |
| `appeals[].permit_number` | Identifier of the parent permit application refused by ISD. |
| `appeals[].address` | Full street address for the parcel under appeal, including neighborhood and ZIP code. |
| `appeals[].status` | Current processing stage of the appeal, such as Community Process, Scheduled, or Concluded. |
| `appeals[].project_description` | Summary text of the proposed construction or land-use change triggering the appeal. |
| `appeals[].received_date` | Date when the appeal was officially received by the department, formatted as YYYY-MM-DD. |
| `appeals[].decision` | Final ruling issued by the board, such as approved, denied, or withdrawn. |
| `appeals[].zoning_district` | Designated Boston Planning & Development Agency zoning district for the property. |
| `next_cursor` | Opaque string token passed to the cursor parameter to fetch the next page of results. |

### Notes

- Results return one row per appeal and parent permit application; appeals associated with multiple applications will appear across multiple rows.
- To paginate, pass the string value from `next_cursor` into the `cursor` query parameter along with the original request filters.
- An empty `appeals` array is a valid response indicating no records matched the given criteria.
- You can look up the underlying application details using the `permit_number` with [data-boston/building-permits-get-permit](building-permits-get-permit.md).
- Data comes from Analyze Boston and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-boston/zoning-appeals-search-zoning-appeals.json`](../../../catalog/models/data-boston/zoning-appeals-search-zoning-appeals.json) · Store page: https://www.sandbase.ai/model/data-boston/zoning-appeals-search-zoning-appeals
