# San José Open Data Building Permits Contractor Activity API: pricing, parameters and code examples

`data-sanjoseca/building-permits-contractor-activity` · data API · San José Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/san-jos-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sanjoseca%2Fbuilding-permits-contractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to find the most active contractors in San José, a ZIP or a trade (Solar, ReRoof, New Construction) for a period, or to size one contractor's work; then search_permits with contractor for the permits themselves.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sanjoseca%2Fbuilding-permits-contractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sanjoseca%2Fbuilding-permits-contractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sanjoseca/building-permits-contractor-activity", "issued_since": "2017-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sanjoseca/building-permits-contractor-activity', {'issued_since': '2017-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sanjoseca/building-permits-contractor-activity", {
  "issued_since": "2017-01-01"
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
	result, err := c.Run(ctx, "data-sanjoseca/building-permits-contractor-activity", sandbase.Params{
		"issued_since": "2017-01-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-sanjoseca/building-permits-contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit ZIP code (95131). Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | permits_desc: most permits first; valuation_desc: largest total declared valuation first.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `status` | string |  | Which published list to read. any (default): Active, Expired and permits issued in the last 30 days, each permit once. active: issued and not finaled or expired (includes under inspection); under_inspection: active…  |
| `contractor` | string |  | Contractor as published, to size one firm (Devcon, Sunrun). Case-insensitive; pass whole words: every plain word must appear as a whole word in the permit (Devcon matches, Devc does not), and the text must be a…  |
| `permit_type` | string |  | Folder type, occupancy subtype or work type (Solar, ReRoof, New Construction, Data Center). Case-insensitive; pass whole words: every plain word must appear as a whole word in the permit, and the text must be a…  |
| `issued_since` | string | yes | Count permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Count permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns aggregated performance metrics and permit volume rankings for building contractors operating in San José, California. It accepts optional filters including issue date ranges, contractor names, permit or occupancy types, ZIP codes, and permit statuses. Results can be sorted by permit count or total declared valuation.

### Use cases

- Rank the top-producing solar or roofing contractors across San José over the past year.
- Measure the aggregate declared project valuation and permit volume for a specific contractor.
- Identify active residential builders adding the highest net dwelling units in a specific ZIP code.
- Find contractor names with high permit volume to inspect individual project records using [data-sanjoseca/building-permits-search-permits](building-permits-search-permits.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sanjoseca/building-permits-contractor-activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issued_since": "2017-01-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contractor` | string | No | Contractor as published, to size one firm (Devcon, Sunrun). Case-insensitive; pass whole words: every plain word must appear as a whole word in the permit (Devcon matches, Devc does not), and the text must be a substring of the contractor. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | Yes | Count permits issued on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Count permits issued on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `permit_type` | string | No | Folder type, occupancy subtype or work type (Solar, ReRoof, New Construction, Data Center). Case-insensitive; pass whole words: every plain word must appear as a whole word in the permit, and the text must be a substring of one of those fields. |
| `sort` | string | No | permits_desc: most permits first; valuation_desc: largest total declared valuation first. |
| `status` | string | No | Which published list to read. any (default): Active, Expired and permits issued in the last 30 days, each permit once. active: issued and not finaled or expired (includes under inspection); under_inspection: active permits with inspections under way; expired; issued_last_30_days: every permit issued in the last 30 days whatever its state, the list to poll for new permits. Finaled permits older than 30 days are not published. |
| `zip` | string | No | 5-digit ZIP code (95131). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "761b7ae8-3be1-4ad6-923d-c7af6404a904,df4b8461-0c7a-4d16-b85d-ff7f71c5fed5,045b3678-e923-4002-b696-300955bc6d06",
    "name": "Active Building Permits + Expired Building Permits + Last 30 days building permits",
    "portal": "data.sanjoseca.gov",
    "updated_at": "2026-12-28T10:00:26Z",
    "url": "https://data.sanjoseca.gov/organization/planning-building-code-enforcement"
  },
  "issued_since": "2017-01-01",
  "issued_until": null,
  "jurisdiction": {
    "county": "Santa Clara",
    "name": "San Jose",
    "state": "CA"
  },
  "license": {
    "attribution": "City of San José Planning, Building and Code Enforcement, via San José Open Data (data.sanjoseca.gov)",
    "name": "Creative Commons CCZero",
    "url": "https://creativecommons.org/publicdomain/zero/1.0/"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473471486,
  "records": [
    {
      "first_issued_date": "2017-01-03",
      "housing_units": 181,
      "last_issued_date": "2026-12-23",
      "license": {
        "attribution": "City of San José Planning, Building and Code Enforcement, via San José Open Data (data.sanjoseca.gov)",
        "name": "Creative Commons CCZero",
        "url": "https://creativecommons.org/publicdomain/zero/1.0/"
      },
      "name": "TESLA ENERGY OPERATIONS",
      "parcels": 231,
      "permits": 1774,
      "source_url": "https://data.sanjoseca.gov/api/3/action/datastore_search?resource_id=761b7ae8-3be1-4ad6-923d-c7af6404a904&q=TESLA+ENERGY+OPERATIONS",
      "total_valuation_usd": 2083743
    }
  ],
  "source_url": "https://data.sanjoseca.gov/api/3/action/datastore_search?resource_id=761b7ae8-3be1-4ad6-923d-c7af6404a904&fields=CONTRACTOR%2CISSUEDATE%2CPERMITVALUATION%2CD..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of contractor summary records returned in the current page. |
| `next_cursor` | Cursor value to supply in the subsequent request to fetch the next page of results. |
| `records[].name` | Contractor or business entity name as recorded on the issued building permits. |
| `records[].permits` | Total count of building permits issued to the contractor within the selected parameters. |
| `records[].total_valuation_usd` | Cumulative declared project valuation across all matched permits, in USD. |
| `records[].housing_units` | Net total of housing or dwelling units created across the matched permits. |
| `records[].parcels` | Count of unique land parcels where the contractor pulled permits during the period. |
| `records[].first_issued_date` | Earliest permit issue date recorded for this contractor in the query window, formatted as YYYY-MM-DD. |
| `records[].last_issued_date` | Most recent permit issue date recorded for this contractor in the query window, formatted as YYYY-MM-DD. |
| `records[].source_url` | Direct URL querying the underlying open data portal for the contractor's records. |

### Notes

- Date parameters `issued_since` and `issued_until` must use the `YYYY-MM-DD` format, and `zip` requires a 5-digit string.
- Text filters like `contractor` and `permit_type` are case-insensitive substring checks, but every word entered must appear as a full whole word.
- Finaled permits older than 30 days are excluded from the dataset, so historical date windows only reflect permits that remain active or expired.
- Paginate through results by passing the integer string from `next_cursor` into the `cursor` parameter while maintaining identical filters.
- Data comes from San José Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sanjoseca/building-permits-contractor-activity.json`](../../../catalog/models/data-sanjoseca/building-permits-contractor-activity.json) · Store page: https://www.sandbase.ai/model/data-sanjoseca/building-permits-contractor-activity
