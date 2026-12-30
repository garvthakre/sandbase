# Texas SmartBuy ESBD Search Solicitations API: pricing, parameters and code examples

`txsmartbuy/search-solicitations` · data API · Texas SmartBuy ESBD · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-smartbuy-esbd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=txsmartbuy%2Fsearch-solicitations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding Texas state procurement opportunities and their public ids before calling get_solicitation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fsearch-solicitations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fsearch-solicitations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "txsmartbuy/search-solicitations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('txsmartbuy/search-solicitations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("txsmartbuy/search-solicitations", {});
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
	result, err := c.Run(ctx, "txsmartbuy/search-solicitations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/txsmartbuy/search-solicitations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; 24 rows per page (fixed by the site). Use next_page from the previous call.  |
| `status` | string |  | Site status code: 1 Posted, 2 Awarded, 3 Posting Cancelled, 5 Closed, 6 Addendum Posted, 10 Expired (pre-solicitations), 11 No Award. Pattern: ^[0-9]{1,2}$.  |
| `keyword` | string |  | Free-text keyword. On the solicitation list a keyword with no other filter scans every notice and takes about 65 s upstream, more than a hosted call allows: such a search is refused with invalid_input (code too_broad)…  |
| `nigp_code` | string |  | NIGP class (3 digits) or class-item (5 digits) code, e.g. 925 or 92500 (see list_nigp_codes). Pattern: ^[0-9]{3}([0-9]{2})?$.  |
| `posted_to` | string |  | Posting-date upper bound, YYYY-MM-DD (Texas local). Requires posted_from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `notice_type` | string |  | Which ESBD list to search: solicitations (default) or pre-solicitation notices.  |
| `posted_from` | string |  | Posting-date lower bound, YYYY-MM-DD (Texas local). Requires posted_to. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `agency_number` | string |  | Texas agency / SmartBuy member number, e.g. 529 (see list_agencies; the suffix of agency_name). Pattern: ^[A-Za-z0-9]+$.  |
| `solicitation_id` | string |  | Exact public solicitation id, e.g. HHS0017399v3.  |
| `include_presolicitations` | boolean |  | Solicitation list only: also include pre-solicitation notices (the site's includePreSolicitation flag).  |

## Details

Searches procurement solicitations and pre-solicitation notices published on the Texas Electronic State Business Daily (ESBD). Results return in reverse chronological order at 24 records per page. Searches accept filters including keyword, posting date range, state agency ID, status code, and NIGP commodity code.

### Use cases

- Discover active Texas state government bidding opportunities matching specific NIGP commodity codes.
- Retrieve public solicitation IDs for an agency to fetch complete documentation using [txsmartbuy/get-solicitation](get-solicitation.md).
- Monitor newly posted advance notices by querying with notice_type set to presolicitation.
- Track status updates and addenda on specific solicitations within a defined posting date window.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/txsmartbuy/search-solicitations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_number` | string | No | Texas agency / SmartBuy member number, e.g. 529 (see list_agencies; the suffix of agency_name). Pattern: ^[A-Za-z0-9]+$. |
| `include_presolicitations` | boolean | No | Solicitation list only: also include pre-solicitation notices (the site's includePreSolicitation flag). |
| `keyword` | string | No | Free-text keyword. On the solicitation list a keyword with no other filter scans every notice and takes about 65 s upstream, more than a hosted call allows: such a search is refused with invalid_input (code too_broad) unless the call budget fits it. Combine it with status (1 = Posted answers in seconds), agency_number, nigp_code, solicitation_id or a posted_from/posted_to range (about 10 s per year covered). |
| `nigp_code` | string | No | NIGP class (3 digits) or class-item (5 digits) code, e.g. 925 or 92500 (see list_nigp_codes). Pattern: ^[0-9]{3}([0-9]{2})?$. |
| `notice_type` | string | No | Which ESBD list to search: solicitations (default) or pre-solicitation notices. |
| `page` | number | No | 1-based page; 24 rows per page (fixed by the site). Use next_page from the previous call. |
| `posted_from` | string | No | Posting-date lower bound, YYYY-MM-DD (Texas local). Requires posted_to. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `posted_to` | string | No | Posting-date upper bound, YYYY-MM-DD (Texas local). Requires posted_from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `solicitation_id` | string | No | Exact public solicitation id, e.g. HHS0017399v3. |
| `status` | string | No | Site status code: 1 Posted, 2 Awarded, 3 Posting Cancelled, 5 Closed, 6 Addendum Posted, 10 Expired (pre-solicitations), 11 No Award. Pattern: ^[0-9]{1,2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "items": [
    {
      "agency_name": "Dept Of State Health Services - 537",
      "agency_number": "537",
      "cancelled_date": null,
      "created": "12/10/2026 5:22 pm",
      "external_url": null,
      "internal_id": "581407",
      "last_modified": "12/27/2026 10:31 pm",
      "nigp_codes": [
        {
          "code": "26972",
          "description": "Miscellaneous Drugs And Pharmaceuticals (Not Otherwise Classified)"
        }
      ],
      "notice_type": "solicitation",
      "posting_date": "12/10/2026",
      "posting_date_iso": "2026-12-10",
      "repost_url": null,
      "response_due_date": "12/28/2026",
      "response_due_local": "2026-12-28T22:30:00",
      "response_due_time": "10:30 PM",
      "solicitation_id": "HHS0018226",
      "source_url": "https://www.txsmartbuy.gov/esbd/HHS0018226",
      "status": "Addendum Posted",
      "status_code": "6",
      "title": "Lentocilin® (benzathine benzylpenicillin tetrahydrate)"
    }
  ],
  "next_page": 2,
  "notice_type": "solicitation",
  "observed_at_ms": 1798441750324,
  "page": 1,
  "page_size": 24,
  "query": {
    "agency_number": null,
    "include_presolicitations": false,
    "keyword": null,
    "nigp_code": null,
    "notice_type": "solicitation",
    "posted_from": null,
    "posted_to": null,
    "solicitation_id": null,
    "status": null
  },
  "source_url": "https://www.txsmartbuy.gov/esbd",
  "time_zone": "America/Chicago",
  "total": 61272
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].solicitation_id` | The unique public identifier for the solicitation, such as HHS0018226. |
| `items[].agency_number` | The state agency or SmartBuy member number, formatted as a numeric string. |
| `items[].status_code` | Numeric code indicating the posting status, such as '1' for Posted or '6' for Addendum Posted. |
| `items[].posting_date_iso` | The date the notice was published, formatted as YYYY-MM-DD. |
| `items[].response_due_local` | The submission deadline expressed in Texas local time as an ISO 8601 timestamp (YYYY-MM-DDTHH:MM:SS). |
| `items[].nigp_codes[].code` | The 3-digit class or 5-digit class-item National Institute of Governmental Purchasing commodity code. |
| `items[].source_url` | The canonical public URL for viewing the notice on the TxSmartBuy ESBD portal. |
| `next_page` | The 1-based index of the subsequent page of results, or null if no further pages exist. |
| `total` | Total count of matching solicitations across all pages. |

### Notes

- Pagination is fixed at 24 items per page; advance through records by passing the returned `next_page` value into the `page` parameter.
- When filtering by date, both `posted_from` and `posted_to` are required and must be provided in YYYY-MM-DD format.
- Unfiltered `keyword` searches scan the entire notice database and may trigger an invalid_input error; pair keywords with a `status`, `agency_number`, or date range.
- Use [txsmartbuy/list-agencies](list-agencies.md) to find valid agency numbers and [txsmartbuy/list-nigp-codes](list-nigp-codes.md) for commodity codes.
- Data comes from Texas SmartBuy ESBD and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/txsmartbuy/search-solicitations.json`](../../../catalog/models/txsmartbuy/search-solicitations.json) · Store page: https://www.sandbase.ai/model/txsmartbuy/search-solicitations
