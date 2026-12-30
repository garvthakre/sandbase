# East Baton Rouge Parish open data Building Permits Contractor Activity API: pricing, parameters and code examples

`data-brla/building-permits-contractor-activity` · data API · East Baton Rouge Parish open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/east-baton-rouge-parish-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-brla%2Fbuilding-permits-contractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who builds the most in Baton Rouge (overall, in a ZIP or for a permit type such as new building or re-roof), how active a named contractor was in a period, or a shortlist of contractors to look up with search_permits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-brla%2Fbuilding-permits-contractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-brla%2Fbuilding-permits-contractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-brla/building-permits-contractor-activity", "issued_since": "2026-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-brla/building-permits-contractor-activity', {'issued_since': '2026-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-brla/building-permits-contractor-activity", {
  "issued_since": "2026-01-01"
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
	result, err := c.Run(ctx, "data-brla/building-permits-contractor-activity", sandbase.Params{
		"issued_since": "2026-01-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-brla/building-permits-contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit ZIP of the site (70815). Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | permits_desc: most permits first; valuation_desc: largest total projectvalue first.  |
| `limit` | number |  | Rows per page (1-100).  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `contractor` | string |  | Contractor company or person name words, as in search_permits.  |
| `permit_type` | string |  | Words of permit type or designation, as in search_permits (new building, re-roof, solar).  |
| `issued_since` | string | yes | Window start, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Window end, YYYY-MM-DD (inclusive); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API ranks contracting companies active in East Baton Rouge Parish based on the number of building permits issued or total project valuation within a specified date window. Queries accept date range boundaries along with optional filters for contractor name, permit type, and five-digit postal code. Results aggregate permits per company while excluding generic placeholders like owner or self-filings.

### Use cases

- Identify the highest-volume residential or commercial builders across East Baton Rouge Parish over a specific fiscal quarter.
- Evaluate total construction dollar volume handled by specific roofing or solar contractors in a target ZIP code.
- Audit recent permit activity and project valuations for a named contractor before subcontracting or hiring.
- Generate a ranked shortlist of local contractors to inspect in detail using the permit search endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-brla/building-permits-contractor-activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issued_since": "2026-01-01", "issued_until": "2026-06-30", "limit": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contractor` | string | No | Contractor company or person name words, as in search_permits. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | Yes | Window start, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Window end, YYYY-MM-DD (inclusive); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page (1-100). |
| `permit_type` | string | No | Words of permit type or designation, as in search_permits (new building, re-roof, solar). |
| `sort` | string | No | permits_desc: most permits first; valuation_desc: largest total projectvalue first. |
| `zip` | string | No | Five-digit ZIP of the site (70815). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contractors": [
    {
      "company": "Premier South LLC",
      "first_issued": "2026-01-02",
      "last_issued": "2026-06-30",
      "license": {
        "attribution": "Permits and Inspections, City of Baton Rouge-Parish of East Baton Rouge",
        "name": "Public Domain",
        "url": "https://data.brla.gov/d/7fq7-8j7r"
      },
      "permits": 159,
      "rank": 1,
      "source_url": "https://data.brla.gov/resource/7fq7-8j7r.json?%24where=%28upper%28contractorname%29+%3D+%27PREMIER+SOUTH+LLC%27+OR+upper%28contractorname%29+like+%27PREMIER+...",
      "total_valuation_usd": 8836235.89,
      "valued_permits": 148
    }
  ],
  "count": 10,
  "dataset": {
    "id": "7fq7-8j7r",
    "name": "EBR Building Permits",
    "portal": "data.brla.gov",
    "updated_at": "2026-12-28T11:42:00Z",
    "url": "https://data.brla.gov/d/7fq7-8j7r"
  },
  "jurisdiction": {
    "county": "East Baton Rouge Parish",
    "name": "East Baton Rouge Parish",
    "state": "LA"
  },
  "license": {
    "attribution": "Permits and Inspections, City of Baton Rouge-Parish of East Baton Rouge",
    "name": "Public Domain",
    "url": "https://data.brla.gov/d/7fq7-8j7r"
  },
  "next_cursor": "10",
  "observed_at_ms": 1798476992400,
  "source_url": "https://data.brla.gov/resource/7fq7-8j7r.json?%24query=SELECT+permitnumber%2C+split_part%28contractorname%2C+%27+-+%27%2C+1%29+AS+company%2C+max%28projectval...",
  "window": {
    "issued_since": "2026-01-01",
    "issued_until": "2026-06-30"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contractors[].rank` | Position of the contractor in the ranked list based on the chosen sort criterion, starting at 1. |
| `contractors[].company` | Normalized name of the contractor company or person. |
| `contractors[].permits` | Total count of unique building permits issued to the contractor within the date window. |
| `contractors[].valued_permits` | Number of issued permits that reported a declared project valuation greater than zero. |
| `contractors[].total_valuation_usd` | Cumulative project value across all matching permits for the contractor, expressed in US dollars. |
| `contractors[].first_issued` | Earliest permit issue date recorded for this contractor in the query window, formatted as YYYY-MM-DD. |
| `contractors[].last_issued` | Most recent permit issue date recorded for this contractor in the query window, formatted as YYYY-MM-DD. |
| `contractors[].source_url` | Direct SODA endpoint URL to fetch the raw permit records associated with this contractor. |
| `count` | Total number of contractor summary records returned in the current response page. |
| `next_cursor` | Pagination token to provide in the cursor parameter to retrieve the next page of results. |

### Notes

- Dates must be provided in YYYY-MM-DD format, and ZIP codes must match five numeric digits.
- Results can be sorted by permit count (`permits_desc`) or cumulative valuation (`valuation_desc`), returning up to 100 rows per request.
- Pass the string value from `next_cursor` into the `cursor` request parameter alongside original filter values to advance through pages.
- To examine individual permit line items for any listed contractor, use [data-brla/building-permits-search-permits](building-permits-search-permits.md) or look up a specific filing with [data-brla/building-permits-get-permit](building-permits-get-permit.md).
- Data comes from East Baton Rouge Parish open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-brla/building-permits-contractor-activity.json`](../../../catalog/models/data-brla/building-permits-contractor-activity.json) · Store page: https://www.sandbase.ai/model/data-brla/building-permits-contractor-activity
