# City of New Orleans Building Permits Contractor Activity API: pricing, parameters and code examples

`data-nola/building-permits-contractor-activity` · data API · City of New Orleans · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-new-orleans.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-nola%2Fbuilding-permits-contractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who builds the most in New Orleans (overall, for new construction, demolition, solar or a land use), how active a named contractor was in a period, or a shortlist of contractors to look up with search_permits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fbuilding-permits-contractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fbuilding-permits-contractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-nola/building-permits-contractor-activity", "issued_since": "2025-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-nola/building-permits-contractor-activity', {'issued_since': '2025-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-nola/building-permits-contractor-activity", {
  "issued_since": "2025-01-01"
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
	result, err := c.Run(ctx, "data-nola/building-permits-contractor-activity", sandbase.Params{
		"issued_since": "2025-01-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-nola/building-permits-contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | permits_desc (permit count) or valuation_desc (total construction value).  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `contractor` | string |  | Contractor name words, case-insensitive, in order.  |
| `permit_type` | string |  | Words of the permit type or land use, or a type code, as in search_permits.  |
| `issued_since` | string | yes | Window start, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Window end, YYYY-MM-DD (inclusive); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns ranked lists of building contractors active in the City of New Orleans, aggregate permit totals, and cumulative construction valuations. Results can be ordered by total permits or valuation and filtered by issue date ranges, permit or land use types, and contractor names. Permits lacking an assigned contractor are omitted, and spelling variations are ranked as distinct entities.

### Use cases

- Identify the highest-volume residential or commercial builders in New Orleans within a specific calendar year.
- Rank contractors handling specialized work like solar installations or demolitions using the permit type filter.
- Assess the recent activity level and total construction value of a named contractor over a set time window.
- Generate a candidate list of active contractors to cross-reference against [data-nola/building-permits-search-permits](building-permits-search-permits.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-nola/building-permits-contractor-activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issued_since": "2025-01-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contractor` | string | No | Contractor name words, case-insensitive, in order. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `issued_since` | string | Yes | Window start, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Window end, YYYY-MM-DD (inclusive); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page. |
| `permit_type` | string | No | Words of the permit type or land use, or a type code, as in search_permits. |
| `sort` | string | No | permits_desc (permit count) or valuation_desc (total construction value). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contractors": [
    {
      "contractor": "Keefe John Ditta",
      "contractors": [
        {
          "company": null,
          "license_number": null,
          "name": "Keefe John Ditta",
          "phone": null,
          "role": "contractor"
        }
      ],
      "first_issued": "2025-01-08",
      "last_issued": "2026-12-23",
      "license": {
        "attribution": "City of New Orleans, Department of Safety and Permits",
        "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
        "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
      },
      "permits": 1237,
      "rank": 1,
      "source_url": "https://data.nola.gov/resource/rcm3-fn58.json?%24where=contractors+%3D+%27Keefe+John+Ditta%27+AND+issuedate+%3E%3D+%272025-01-01T00%3A00%3A00%27&%24order=iss...",
      "total_valuation_usd": 19535029,
      "valued_permits": 1234
    }
  ],
  "count": 25,
  "dataset": {
    "id": "rcm3-fn58",
    "name": "Permits",
    "portal": "data.nola.gov",
    "updated_at": "2026-12-28T05:52:55Z",
    "url": "https://data.nola.gov/d/rcm3-fn58"
  },
  "jurisdiction": {
    "county": "Orleans Parish",
    "name": "City of New Orleans",
    "state": "LA"
  },
  "license": {
    "attribution": "City of New Orleans, Department of Safety and Permits",
    "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
    "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473895816,
  "source_url": "https://data.nola.gov/resource/rcm3-fn58.json?%24select=contractors%2Ccount%28*%29+AS+permits%2Csum%28case%28constrval+%3E+0%2C+1%2C+true%2C+0%29%29+AS+value...",
  "window": {
    "issued_since": "2025-01-01",
    "issued_until": null
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contractors[].rank` | The integer rank of the contractor based on the requested sort order within the filter criteria. |
| `contractors[].contractor` | The exact raw contractor name string recorded on the issued permits. |
| `contractors[].contractors[].name` | The parsed individual or entity name derived from the raw contractor record. |
| `contractors[].permits` | The total number of building permits issued to this contractor during the specified date window. |
| `contractors[].valued_permits` | The count of permits issued to this contractor that reported a positive construction valuation. |
| `contractors[].total_valuation_usd` | The total reported construction value of all permits issued to the contractor, denominated in whole US dollars. |
| `contractors[].first_issued` | The earliest permit issuance date recorded for this contractor in the query window, in YYYY-MM-DD format. |
| `contractors[].last_issued` | The most recent permit issuance date recorded for this contractor in the query window, in YYYY-MM-DD format. |
| `next_cursor` | An opaque numeric string passed to the cursor parameter to retrieve the next page of results. |
| `dataset.updated_at` | The ISO 8601 UTC timestamp showing when the underlying New Orleans permits dataset was last updated. |

### Notes

- Date filter parameters `issued_since` and `issued_until` require dates formatted as YYYY-MM-DD.
- Pagination is handled using the `cursor` parameter populated with the `next_cursor` value from the preceding response alongside the original filter parameters.
- Results can be ordered by volume using `permits_desc` or by cumulative project value using `valuation_desc`.
- To view individual permit records associated with a contractor, query [data-nola/building-permits-search-permits](building-permits-search-permits.md) or retrieve specific filings via [data-nola/building-permits-get-permit](building-permits-get-permit.md).
- Data comes from City of New Orleans and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-nola/building-permits-contractor-activity.json`](../../../catalog/models/data-nola/building-permits-contractor-activity.json) · Store page: https://www.sandbase.ai/model/data-nola/building-permits-contractor-activity
