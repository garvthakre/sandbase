# U.S. National Science Foundation Awards List API: pricing, parameters and code examples

`nsf/awards-list` · data API · U.S. National Science Foundation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-national-science-foundation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nsf%2Fawards-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect every award with an award date in a given month.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fawards-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fawards-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nsf/awards-list", "month": "2026-08"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nsf/awards-list', {'month': '2026-08'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nsf/awards-list", {
  "month": "2026-08"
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
	result, err := c.Run(ctx, "nsf/awards-list", sandbase.Params{
		"month": "2026-08",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nsf/awards-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `month` | string |  | Award-date month segment, YYYY-MM (the API's dateStart/dateEnd span that month). Pattern: ^[0-9]{4}-(0[1-9]\|1[0-2])$.  |
| `cursor` | string |  | next_cursor from the previous page; pins the segment totalCount and the position (award date, last award id). publication_changed when the source moved on.  |
| `page_size` | number |  | Records per call. Default 25. A call reads whole award dates (and up to 12 upstream requests), so it can return fewer records with a next_cursor.  |
| `include_abstract` | boolean |  | Include abstractText (2-6 KB per award). Default true.  |

## Details

This API lists all U.S. National Science Foundation (NSF) awards issued within a specified calendar month. It requires a target month in YYYY-MM format and supports cursor-based pagination to retrieve records day by day in order of award ID. It is designed for exhaustive monthly ingestion rather than ad-hoc filtered queries.

### Use cases

- Ingest an entire calendar month of newly granted NSF awards into an internal research funding database.
- Audit federal grant distribution to specific universities and institutions across a given month.
- Monitor monthly funding amounts allocated across various NSF divisions and directorates.
- Extract research award abstracts for monthly topic modeling and academic trend analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nsf/awards-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"month": "2026-08"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page; pins the segment totalCount and the position (award date, last award id). publication_changed when the source moved on. |
| `include_abstract` | boolean | No | Include abstractText (2-6 KB per award). Default true. |
| `month` | string | No | Award-date month segment, YYYY-MM (the API's dateStart/dateEnd span that month). Pattern: ^[0-9]{4}-(0[1-9]/1[0-2])$. |
| `page_size` | number | No | Records per call. Default 25. A call reads whole award dates (and up to 12 upstream requests), so it can return fewer records with a next_cursor. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "next_cursor": "v2:2026-08:2089:2:2548685:25",
  "offset": 0,
  "publication_id": "awards/2026-08@2089",
  "records": [
    {
      "abstract": "This grant provides three years of continued funding for the Theoretical Advanced Study Institute (TASI) at the University of Colorado in Boulder, CO, under ...",
      "active": true,
      "award_date": "2026-08-01",
      "award_url": "https://www.nsf.gov/awardsearch/showAward?AWD_ID=2515054",
      "awardee_city": "BOULDER",
      "awardee_country_code": "US",
      "awardee_name": "University of Colorado at Boulder",
      "awardee_state_code": "CO",
      "cfda_number": "47.049",
      "co_pd_pis": [
        "Oliver M DeWolfe dewolfe@colorado.edu"
      ],
      "dir_abbr": "MPS",
      "div_abbr": "PHY",
      "estimated_total_amount": 420000,
      "expiration_date": "2029-07-31",
      "fund_program_name": "Particle Phy & Cosmology-Theor",
      "funds_obligated_amount": 420000,
      "id": "2515054",
      "latest_amendment_date": "2026-08-01",
      "managing_pec": "128600",
      "pd_pi_name": "Ethan T Neil",
      "pi_email": "ethan.neil@colorado.edu",
      "pi_id": "269942958",
      "po_name": "Keith Dienes",
      "prog_ele_code": "128600",
      "prog_ref_code": "075Z, 079Z, 7203, 7556",
      "publication_id": "awards/2026-08@2089",
      "retrieved_at": "2026-12-28T16:52:41Z",
      "source_record_id": "2515054",
      "source_url": "https://api.nsf.gov/services/v1/awards/2515054.json",
      "start_date": "2026-08-01",
      "title": "Theoretical Advanced Study Institute",
      "trans_type": "Standard Grant",
      "uei_number": "SPVKK1RC2MZ3"
    }
  ],
  "retrieved_at": "2026-12-28T16:52:41Z",
  "segment": {
    "date_end": "08/31/2026",
    "date_start": "08/01/2026",
    "month": "2026-08"
  },
  "total_count": 2089,
  "upstream_requests": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].id` | Unique numeric identifier assigned to the grant award by the NSF. |
| `records[].award_date` | Date the award was finalized, in YYYY-MM-DD format. |
| `records[].estimated_total_amount` | Anticipated total financial funding for the full life of the grant, in whole USD. |
| `records[].funds_obligated_amount` | Total financial amount committed and obligated to date for the award, in whole USD. |
| `records[].awardee_name` | Legal name of the institution or organization receiving the award. |
| `records[].pd_pi_name` | Full name of the primary project director or principal investigator. |
| `records[].co_pd_pis[]` | List of co-principal investigators on the project, formatted with their name and email address. |
| `records[].abstract` | Full project description and abstract text, which can be excluded using the include_abstract parameter. |
| `next_cursor` | Opaque pagination token required to request the subsequent set of records in the selected month. |
| `total_count` | Total number of awards issued across the entire monthly segment. |

### Notes

- The 'month' parameter must match the 'YYYY-MM' pattern (e.g., '2026-08'); calls cannot span multiple months.
- Pagination uses the 'cursor' returned in 'next_cursor'; if the underlying data updates mid-pagination, the endpoint returns a 'publication_changed' error.
- Individual responses may return fewer records than 'page_size' because pagination reads entire award dates in batches.
- To look up a single grant by ID, use [nsf/awards-get](awards-get.md), or use [nsf/awards-search](awards-search.md) to query with field filters.
- Data comes from U.S. National Science Foundation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nsf/awards-list.json`](../../../catalog/models/nsf/awards-list.json) · Store page: https://www.sandbase.ai/model/nsf/awards-list
