# OregonBuys Search Bids API: pricing, parameters and code examples

`oregonbuys/search-bids` · data API · OregonBuys · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oregonbuys.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oregonbuys%2Fsearch-bids#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find solicitations by keyword (description, item description, bid number, alternate id), organization, buyer, type code, status, category or opening-date window; pass a row's `bid_number` to get_bid.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oregonbuys%2Fsearch-bids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oregonbuys%2Fsearch-bids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oregonbuys/search-bids", "bid_number": "S-44000-00017920"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oregonbuys/search-bids', {'bid_number': 'S-44000-00017920'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oregonbuys/search-bids", {
  "bid_number": "S-44000-00017920"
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
	result, err := c.Run(ctx, "oregonbuys/search-bids", sandbase.Params{
		"bid_number": "S-44000-00017920",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oregonbuys/search-bids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `buyer` | string |  | Buyer name, e.g. `Heather Swanson` or `Swanson, Heather`. The form's Buyer menu lists buyers as `Last, First` by code; the name is resolved against it (exact name, or a unique match of all its words; the menu's code is…  |
| `match` | string |  | `all` (default): every filled criterion must match (the form's default). `any`: the site's Any/OR switch; the keyword is copied into the description, item description, bid number and alternate id fields, and a row…  |
| `cursor` | string |  | Row offset of the page to return (a multiple of 25), as given by the previous answer's `next_cursor`. Omit for the first page. The same criteria must be passed again; the site's session is re-established on every call.…  |
| `status` | string |  | Status code: 2BA Approved, 2BCL Closed, 2BE Evaluated, 2BIA Intent To Award, 2BO Opened, 2BPO Bid to PO, 2BS Sent (open for responses).  |
| `keyword` | string |  | Free text matched against the solicitation description (the form's Description field). With `match: any` it is also applied to the item description, bid number and alternate id, as the site's quick search does.  |
| `type_code` | string |  | Solicitation type: NN Other Public Notice, SS Sole Source Notice, RI Request for Information, IB Invitation to Bid, EP Emergency Procurement, GS GSA Notice, SP Special Procurement Notice, 3Q Three Quote Process…  |
| `bid_number` | string |  | Bid solicitation number or prefix, e.g. `S-44000-00017920` (the form's Bid # field).  |
| `organization` | string |  | Organization name, e.g. `Department of Transportation`. The form's Organization menu lists about a thousand public bodies by code; the name is resolved against it (exact name, or a unique partial match such as `State…  |
| `category_code` | string |  | Two-digit OregonBuys category, e.g. `08` Computers, Software, Supplies, and Services; `22` Public Works, Park Equipment, and Construction Services. Pattern: ^(0[1-9]\|[12][0-9]\|3[0-2])$.  |
| `opening_date_to` | string |  | Bid opening date upper bound, MM/DD/YYYY (inclusive). A window with only this bound is completed upstream with 01/01/1900 as the lower bound. Pattern: ^(0[1-9]\|1[0-2])/(0[1-9]\|[12][0-9]\|3[01])/[0-9]{4}$.  |
| `opening_date_from` | string |  | Bid opening date lower bound as the form takes it, MM/DD/YYYY. The site's form needs both bounds, so a window with only this bound is completed upstream with 12/31/2099 as the upper bound (`opening_date_to` stays null…  |

## Details

The OregonBuys Search Bids API searches state procurement solicitations using the OregonBuys advanced search system and returns matching records 25 per page. It requires at least one search criterion, such as a bid number, organization name, buyer, keyword, solicitation status, or opening date range. Each result includes basic solicitation metadata, current status, opening dates, and direct detail links.

### Use cases

- Locate a specific bid solicitation and its metadata using its known bid number prefix.
- Monitor upcoming procurement solicitations released by a specific state organization or agency.
- Filter historical and active solicitations scheduled to open within a specific date window.
- Identify contract opportunities assigned to specific state purchasing agents or buyers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oregonbuys/search-bids" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bid_number": "S-44000-00017920"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bid_number` | string | No | Bid solicitation number or prefix, e.g. `S-44000-00017920` (the form's Bid # field). |
| `buyer` | string | No | Buyer name, e.g. `Heather Swanson` or `Swanson, Heather`. The form's Buyer menu lists buyers as `Last, First` by code; the name is resolved against it (exact name, or a unique match of all its words; the menu's code is accepted too). No match or several matches is `invalid_input` at `/buyer`. |
| `category_code` | string | No | Two-digit OregonBuys category, e.g. `08` Computers, Software, Supplies, and Services; `22` Public Works, Park Equipment, and Construction Services. Pattern: ^(0[1-9]/[12][0-9]/3[0-2])$. |
| `cursor` | string | No | Row offset of the page to return (a multiple of 25), as given by the previous answer's `next_cursor`. Omit for the first page. The same criteria must be passed again; the site's session is re-established on every call. Pattern: ^[0-9]{1,6}$. |
| `keyword` | string | No | Free text matched against the solicitation description (the form's Description field). With `match: any` it is also applied to the item description, bid number and alternate id, as the site's quick search does. |
| `match` | string | No | `all` (default): every filled criterion must match (the form's default). `any`: the site's Any/OR switch; the keyword is copied into the description, item description, bid number and alternate id fields, and a row matches when ANY filled criterion matches - so combining `any` with `status` or `type_code` returns every bid with that status or type, not the intersection. Use `any` for keyword-only quick searches and `all` when combining filters. |
| `opening_date_from` | string | No | Bid opening date lower bound as the form takes it, MM/DD/YYYY. The site's form needs both bounds, so a window with only this bound is completed upstream with 12/31/2099 as the upper bound (`opening_date_to` stays null in `query`). Pattern: ^(0[1-9]/1[0-2])/(0[1-9]/[12][0-9]/3[01])/[0-9]{4}$. |
| `opening_date_to` | string | No | Bid opening date upper bound, MM/DD/YYYY (inclusive). A window with only this bound is completed upstream with 01/01/1900 as the lower bound. Pattern: ^(0[1-9]/1[0-2])/(0[1-9]/[12][0-9]/3[01])/[0-9]{4}$. |
| `organization` | string | No | Organization name, e.g. `Department of Transportation`. The form's Organization menu lists about a thousand public bodies by code; the name is resolved against it (exact name, or a unique partial match such as `State Police`; the menu's code such as `25700` is accepted too). No match or several matches is `invalid_input` at `/organization` naming the candidates. |
| `status` | string | No | Status code: 2BA Approved, 2BCL Closed, 2BE Evaluated, 2BIA Intent To Award, 2BO Opened, 2BPO Bid to PO, 2BS Sent (open for responses). |
| `type_code` | string | No | Solicitation type: NN Other Public Notice, SS Sole Source Notice, RI Request for Information, IB Invitation to Bid, EP Emergency Procurement, GS GSA Notice, SP Special Procurement Notice, 3Q Three Quote Process (Closed), RP Request for Proposal, RQ Request for Quote. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "next_cursor": null,
  "observed_at_ms": 1798476928154,
  "offset": 0,
  "page_size": 25,
  "query": {
    "bid_number": "S-44000-00017920",
    "buyer": null,
    "category_code": null,
    "keyword": null,
    "match": "all",
    "opening_date_from": null,
    "opening_date_to": null,
    "organization": null,
    "status": null,
    "type_code": null
  },
  "records": [
    {
      "alternate_id": null,
      "awarded_vendors": "Award in Process",
      "bid_number": "S-44000-00017920",
      "bid_opening_date_local": "2026-09-11T13:30:00",
      "bid_opening_date_text": "09/11/2026 1:30 PM",
      "blanket_number": null,
      "buyer": "Nick (Nicholas) Brooks",
      "description": "Notice of Special Procurement for Creditron Software",
      "detail_url": "https://oregonbuys.gov/bso/external/bidDetail.sda?docId=S-44000-00017920&external=true&parentUrl=close",
      "organization_name": "Department of Consumer and Business Services",
      "status": "Opened"
    }
  ],
  "source_url": "https://oregonbuys.gov/bso/view/search/external/advancedSearchBid.xhtml",
  "time_zone": "America/Los_Angeles",
  "total_count": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of solicitations matching the search criteria across all pages. |
| `next_cursor` | Opaque row offset identifier needed to retrieve the subsequent page of results, or null when on the last page. |
| `records[].bid_number` | The unique OregonBuys solicitation identifier, such as S-44000-00017920. |
| `records[].organization_name` | The public department or agency issuing the procurement solicitation. |
| `records[].description` | Summary text or title describing the goods or services being solicited. |
| `records[].status` | Current state of the solicitation, such as Opened, Closed, or Approved. |
| `records[].bid_opening_date_local` | Bid opening date and time converted to an ISO 8601 wall-clock timestamp without timezone offset. |
| `records[].bid_opening_date_text` | Bid opening date and time string as originally displayed in Pacific time (MM/DD/YYYY H:MM AM/PM). |
| `records[].awarded_vendors` | Names of awarded vendors or the current award status text. |
| `records[].detail_url` | Direct URL to the external OregonBuys public portal page for the bid solicitation. |

### Notes

- At least one filter field is required; when a query matches no records, total_count returns 0.
- Pagination advances by 25 rows per call; repeat all initial query parameters alongside the cursor value received in next_cursor.
- Date parameters opening_date_from and opening_date_to require MM/DD/YYYY formatting.
- Pass a record's bid_number to [oregonbuys/get-bid](get-bid.md) to retrieve full bid details, or use [oregonbuys/list-open-bids](list-open-bids.md) to browse currently open solicitations without search filters.
- Data comes from OregonBuys and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oregonbuys/search-bids.json`](../../../catalog/models/oregonbuys/search-bids.json) · Store page: https://www.sandbase.ai/model/oregonbuys/search-bids
