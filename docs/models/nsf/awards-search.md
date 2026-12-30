# U.S. National Science Foundation Awards Search API: pricing, parameters and code examples

`nsf/awards-search` · data API · U.S. National Science Foundation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-national-science-foundation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nsf%2Fawards-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search US NSF grant records by keyword, investigator, state, or CFDA number. Get funding amounts, abstracts, and institutional recipient details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fawards-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fawards-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nsf/awards-search", "awardee_state_code": "MT", "cfda_number": "47.083"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nsf/awards-search', {'awardee_state_code': 'MT', 'cfda_number': '47.083'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nsf/awards-search", {
  "awardee_state_code": "MT",
  "cfda_number": "47.083"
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
	result, err := c.Run(ctx, "nsf/awards-search", sandbase.Params{
		"awardee_state_code": "MT",
		"cfda_number": "47.083",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nsf/awards-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | next_cursor from the previous page; return it alone.  |
| `keyword` | string |  | Keyword.  |
| `date_end` | string |  | Award date to, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_size` | number |  | Default 25.  |
| `date_start` | string |  | Award date from, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `pd_pi_name` | string |  | Pd pi name.  |
| `cfda_number` | string |  | Assistance Listing Number, e.g. 47.083.  |
| `awardee_name` | string |  | Awardee name.  |
| `active_awards` | boolean |  | Only active awards (ActiveAwards=true).  |
| `prog_ele_code` | string |  | Program element code, e.g. 362Y00 (from an opportunity record).  |
| `expired_awards` | boolean |  | Only expired awards (ExpiredAwards=true).  |
| `include_abstract` | boolean |  | Default true.  |
| `awardee_state_code` | string |  | Two-letter US state code.  |

## Details

This API searches U.S. National Science Foundation (NSF) award records and returns structured details including funding amounts, investigator contacts, abstracts, and institutional affiliations. Queries can be filtered using criteria such as keywords, awardee state, CFDA/Assistance Listing Number, program element codes, and award status. Results are served in ascending award ID order with cursor-based pagination.

### Use cases

- Find active quantum computing grants awarded to institutions in Montana under Assistance Listing Number 47.083.
- Look up all historical NSF grants managed by a specific principal investigator across award cycles.
- Track NSF funding allocations and obligated dollar amounts for specific university recipients within a given date window.
- Search project abstracts for specific research terms to monitor emerging technological topics supported by NSF programs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nsf/awards-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"awardee_state_code": "MT", "cfda_number": "47.083"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_awards` | boolean | No | Only active awards (ActiveAwards=true). |
| `awardee_name` | string | No | Awardee name. |
| `awardee_state_code` | string | No | Two-letter US state code. |
| `cfda_number` | string | No | Assistance Listing Number, e.g. 47.083. |
| `cursor` | string | No | next_cursor from the previous page; return it alone. |
| `date_end` | string | No | Award date to, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_start` | string | No | Award date from, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `expired_awards` | boolean | No | Only expired awards (ExpiredAwards=true). |
| `include_abstract` | boolean | No | Default true. |
| `keyword` | string | No | Keyword. |
| `page_size` | number | No | Default 25. |
| `pd_pi_name` | string | No | Pd pi name. |
| `prog_ele_code` | string | No | Program element code, e.g. 362Y00 (from an opportunity record). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "next_cursor": "{\"v\":2,\"q\":{\"awardee_state_code\":\"MT\",\"cfda_number\":\"47.083\"},\"after\":2119689,\"served\":25}",
  "offset": 0,
  "records": [
    {
      "abstract": "Physical and intellectual infrastructures in computational sciences will be developed as part of a long-term effort to stimulate new collaborations and resea...",
      "active": false,
      "award_date": "2000-07-27",
      "award_url": "https://www.nsf.gov/awardsearch/showAward?AWD_ID=0082852",
      "awardee_city": "MISSOULA",
      "awardee_country_code": "US",
      "awardee_name": "University of Montana",
      "awardee_state_code": "MT",
      "cfda_number": "47.083",
      "co_pd_pis": [
        "Raymond F Ford ray.ford@umontana.edu"
      ],
      "dir_abbr": "OD",
      "div_abbr": "EPS",
      "estimated_total_amount": 499464,
      "expiration_date": "2003-07-31",
      "fund_program_name": "EPSCoR Co-Funding",
      "funds_obligated_amount": 499464,
      "id": "0082852",
      "latest_amendment_date": "2000-07-27",
      "managing_pec": "915000",
      "pd_pi_name": "Donald J Morton",
      "pi_email": "Don.Morton@BorealSciComp.com",
      "pi_id": "269931634",
      "po_name": "B. Jane Harrington",
      "prog_ele_code": "915000",
      "prog_ref_code": "0000, OTHR",
      "publication_id": "awards/search@2026-12-28T16:52:41Z",
      "retrieved_at": "2026-12-28T16:52:41Z",
      "source_record_id": "0082852",
      "source_url": "https://api.nsf.gov/services/v1/awards/0082852.json",
      "start_date": "2000-08-15",
      "title": "Northern Rockies Center for Applied Computational Science",
      "trans_type": "Standard Grant",
      "uei_number": "DAY7Z8ZD48Q3"
    }
  ],
  "retrieved_at": "2026-12-28T16:52:41Z",
  "total_count": 76,
  "upstream_requests": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].id` | The unique NSF award identification number as a string. |
| `records[].title` | The official project title assigned to the award. |
| `records[].abstract` | The project summary describing the research scope, objectives, and methodologies. |
| `records[].funds_obligated_amount` | The total amount of funds obligated to date for the award, in USD. |
| `records[].award_date` | The date the grant was awarded, formatted as YYYY-MM-DD. |
| `records[].awardee_name` | The legal name of the organization or university receiving the grant. |
| `records[].pd_pi_name` | The primary project director or principal investigator responsible for the grant. |
| `records[].co_pd_pis[]` | List of co-principal investigators and their associated email addresses. |
| `next_cursor` | An opaque string representing the pagination state; pass this alone to fetch the subsequent page of results. |
| `total_count` | The total number of awards matching the search criteria across all pages. |

### Notes

- To paginate, provide only the string returned in `next_cursor` on the subsequent request; it encodes the active filters and current offset.
- If a query matches more than 500 awards, the response returns a single partial page without a `next_cursor`; narrow filter criteria such as date ranges or codes to paginate.
- Date parameters `date_start` and `date_end` require the `YYYY-MM-DD` format.
- For direct lookups of known award identifiers without query filtering, use [nsf/awards-get](awards-get.md).
- Data comes from U.S. National Science Foundation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nsf/awards-search.json`](../../../catalog/models/nsf/awards-search.json) · Store page: https://www.sandbase.ai/model/nsf/awards-search
