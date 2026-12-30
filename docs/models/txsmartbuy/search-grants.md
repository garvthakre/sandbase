# Texas SmartBuy ESBD Search Grants API: pricing, parameters and code examples

`txsmartbuy/search-grants` · data API · Texas SmartBuy ESBD · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-smartbuy-esbd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=txsmartbuy%2Fsearch-grants#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding Texas state grant opportunities and their grant numbers before calling get_grant; the facets in the output give the ids the filters take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fsearch-grants#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fsearch-grants#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "txsmartbuy/search-grants"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('txsmartbuy/search-grants', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("txsmartbuy/search-grants", {});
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
	result, err := c.Run(ctx, "txsmartbuy/search-grants", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/txsmartbuy/search-grants` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; 24 rows per page (fixed by the site). Use next_page from the previous call.  |
| `keyword` | string |  | Free-text keyword. Bare keyword searches over the whole ESBD can take a minute upstream; combine with status, agency_number or dates when possible.  |
| `agency_id` | string |  | Posting agency id from facets.agencies (e.g. 8542 Texas Workforce Commission). Pattern: ^[0-9]{1,12}$.  |
| `include_expired` | boolean |  | Also return postings whose deadline has passed (the site's expired=yes).  |
| `activity_category_id` | string |  | Id from facets.activity_categories. Pattern: ^[0-9]{1,12}$.  |
| `eligibility_activity_id` | string |  | Id from facets.eligibility_activities. Pattern: ^[0-9]{1,12}$.  |

## Details

This API searches Texas state grant opportunities published on the Electronic State Business Daily (ESBD). It accepts optional filters including keywords, posting agency IDs, activity category IDs, eligibility activity IDs, and a flag to include expired postings. Results return matching grant listings alongside facet metadata used for filtering.

### Use cases

- Discover open Texas state grant postings by subject keyword or funding agency.
- Retrieve valid grant numbers to fetch detailed records using the grant detail endpoint.
- Filter funding opportunities based on specific applicant eligibility categories.
- Track newly posted grant announcements across state agencies using pagination.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/txsmartbuy/search-grants" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `activity_category_id` | string | No | Id from facets.activity_categories. Pattern: ^[0-9]{1,12}$. |
| `agency_id` | string | No | Posting agency id from facets.agencies (e.g. 8542 Texas Workforce Commission). Pattern: ^[0-9]{1,12}$. |
| `eligibility_activity_id` | string | No | Id from facets.eligibility_activities. Pattern: ^[0-9]{1,12}$. |
| `include_expired` | boolean | No | Also return postings whose deadline has passed (the site's expired=yes). |
| `keyword` | string | No | Free-text keyword. Bare keyword searches over the whole ESBD can take a minute upstream; combine with status, agency_number or dates when possible. |
| `page` | number | No | 1-based page; 24 rows per page (fixed by the site). Use next_page from the previous call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "facets": {
    "activity_categories": [
      {
        "id": "1",
        "name": "Agriculture"
      }
    ],
    "agencies": [
      {
        "id": "8251",
        "name": "Cancer Prevention And Research Institute - 542"
      }
    ],
    "agreement_types": [
      {
        "id": "1",
        "name": "Competitive"
      }
    ],
    "eligibility_activities": [
      {
        "id": "28",
        "name": "Business - For Profit Business Other Than Small Businesses"
      }
    ],
    "instrument_types": [
      {
        "id": "4",
        "name": "Acquisition"
      }
    ]
  },
  "items": [
    {
      "agency_id": "8542",
      "agency_name": "Texas Workforce Commission - 320",
      "agency_url": "https://www.twc.texas.gov/agency/funding-opportunities",
      "application_deadline_date": "2/2/2027",
      "application_deadline_local": "2027-02-02T10:00:00",
      "application_deadline_time": "10:00 AM",
      "approved": true,
      "contact": {
        "email": "rfagrants@twc.texas.gov",
        "name": null,
        "phone": "(512) 936-4292"
      },
      "created": "12/10/2026 11:26 am",
      "deadline_notes": null,
      "grant_number": "320-32027-00074",
      "internal_id": "175",
      "last_modified": "12/23/2026 4:31 pm",
      "post_date": "12/23/2026",
      "post_date_local": "2026-12-23T16:30:00",
      "post_date_time": "4:30 PM",
      "source_url": "https://www.txsmartbuy.gov/esbd-grants/320-32027-00074",
      "status": "Posted",
      "status_code": "1",
      "title": "Youth Science, Technology, Engineering, and Mathematics (STEM)"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798441746974,
  "page": 1,
  "page_size": 24,
  "query": {
    "activity_category_id": null,
    "agency_id": null,
    "eligibility_activity_id": null,
    "include_expired": false,
    "keyword": null
  },
  "source_url": "https://www.txsmartbuy.gov/esbd-grants",
  "time_zone": "America/Chicago",
  "total": 163
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of grant opportunities returned in the current response page. |
| `total` | The total number of grant postings that match the query filters across all pages. |
| `page` | The current 1-based page number returned. |
| `next_page` | The page number for the subsequent batch of results, or null if on the last page. |
| `facets.agencies[].id` | The numeric identifier for a posting agency, usable in the agency_id request filter. |
| `items[].grant_number` | The state identifier for the grant opportunity, formatted as a string. |
| `items[].title` | The official title or program name of the grant opportunity. |
| `items[].application_deadline_local` | The submission deadline formatted as an ISO 8601 timestamp in local Central time. |
| `items[].contact.email` | The email address for the agency contact handling the grant posting. |
| `items[].source_url` | The canonical web URL for the grant posting on the Texas SmartBuy website. |

### Notes

- Results are fixed at 24 items per page; advance through results by supplying the next_page value to the page parameter.
- Filter IDs for activity_category_id, agency_id, and eligibility_activity_id can be obtained directly from the corresponding arrays in the facets object.
- You can pass the returned items[].grant_number into [txsmartbuy/get-grant](get-grant.md) to retrieve the complete solicitation details and documentation.
- Data comes from Texas SmartBuy ESBD and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/txsmartbuy/search-grants.json`](../../../catalog/models/txsmartbuy/search-grants.json) · Store page: https://www.sandbase.ai/model/txsmartbuy/search-grants
