# COMMBUYS Search Bids API: pricing, parameters and code examples

`commbuys/search-bids` · data API · COMMBUYS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/commbuys.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=commbuys%2Fsearch-bids#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find solicitations by keyword (description; with `match: any` also item description, bid number and alternate id), organization (agency), buyer, NIGP class, type code, status, UNSPSC category or opening-date window;…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=commbuys%2Fsearch-bids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=commbuys%2Fsearch-bids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "commbuys/search-bids", "bid_number": "BD-27-1060-ITD00-ITD00-133949"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('commbuys/search-bids', {'bid_number': 'BD-27-1060-ITD00-ITD00-133949'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("commbuys/search-bids", {
  "bid_number": "BD-27-1060-ITD00-ITD00-133949"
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
	result, err := c.Run(ctx, "commbuys/search-bids", sandbase.Params{
		"bid_number": "BD-27-1060-ITD00-ITD00-133949",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/commbuys/search-bids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `buyer` | string |  | Buyer id as the site uses it (e.g. `AUDREY.BANKS`) or the buyer's name as listed (`Last, First`); a unique fragment is accepted.  |
| `match` | string |  | `all` (default): every filled criterion must match (the form's default). `any`: the site's Any/OR switch; the keyword is copied into the description, item description, bid number and alternate id fields, and a row…  |
| `cursor` | string |  | Row offset of the page to return (a multiple of 25), as given by the previous answer's `next_cursor`. Omit for the first page. The same criteria must be passed again; the site's session is re-established on every call.…  |
| `status` | string |  | Status code: 2BA Approved, 2BCL Closed, 2BE Evaluated, 2BIA Intent To Award, 2BO Opened, 2BPO Bid to PO, 2BS Sent (open for responses).  |
| `keyword` | string |  | Free text matched against the solicitation description (the form's Description field). With `match: any` it is also applied to the item description, bid number and alternate id, as the site's quick search does.  |
| `type_code` | string |  | Solicitation type: NS Non-Statewide Solicitation, SH Historical Solicitation, SS Statewide Solicitation.  |
| `bid_number` | string |  | Bid solicitation number or prefix, e.g. `BD-27-1060-ITD00-ITD00-133949` or `BD-27-1060` (the form's Bid # field).  |
| `nigp_class` | string |  | NIGP class code of the form's NIGP Class dropdown, e.g. `43-23`. Pattern: ^[0-9]{2}-[0-9]{2}$.  |
| `organization` | string |  | Organization (agency) code as the site uses it, e.g. `1060`, or its name as listed, e.g. `Executive Office of Technology Services and Security`; a unique case-insensitive fragment of the name is accepted, an ambiguous…  |
| `category_code` | string |  | UNSPSC segment of the form's Category dropdown: the two-digit code, e.g. `43` (Information Technology Broadcasting and Telecommunications) or `00` (Grants), or a unique fragment of its name.  |
| `opening_date_to` | string |  | Bid opening date upper bound, MM/DD/YYYY. Pattern: ^(0[1-9]\|1[0-2])/(0[1-9]\|[12][0-9]\|3[01])/[0-9]{4}$.  |
| `opening_date_from` | string |  | Bid opening date lower bound as the form takes it, MM/DD/YYYY. Pattern: ^(0[1-9]\|1[0-2])/(0[1-9]\|[12][0-9]\|3[01])/[0-9]{4}$.  |

## Details

Searches Massachusetts COMMBUYS bid solicitations using the state's public Advanced Search criteria. It returns paginated rows containing bid identifiers, buyer details, associated organizations, dates, and current statuses. Requests require at least one search filter, such as a keyword, bid number, agency code, buyer, or date range.

### Use cases

- Find open or historic bid solicitations issued by a specific state organization code or name.
- Monitor solicitations opening within a specified date window using UNSPSC category codes.
- Locate specific bids by keyword or partial bid solicitation numbers.
- Retrieve solicitation metadata and obtain bid numbers to fetch full documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/commbuys/search-bids" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bid_number": "BD-27-1060-ITD00-ITD00-133949"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bid_number` | string | No | Bid solicitation number or prefix, e.g. `BD-27-1060-ITD00-ITD00-133949` or `BD-27-1060` (the form's Bid # field). |
| `buyer` | string | No | Buyer id as the site uses it (e.g. `AUDREY.BANKS`) or the buyer's name as listed (`Last, First`); a unique fragment is accepted. |
| `category_code` | string | No | UNSPSC segment of the form's Category dropdown: the two-digit code, e.g. `43` (Information Technology Broadcasting and Telecommunications) or `00` (Grants), or a unique fragment of its name. |
| `cursor` | string | No | Row offset of the page to return (a multiple of 25), as given by the previous answer's `next_cursor`. Omit for the first page. The same criteria must be passed again; the site's session is re-established on every call. Pattern: ^[0-9]{1,6}$. |
| `keyword` | string | No | Free text matched against the solicitation description (the form's Description field). With `match: any` it is also applied to the item description, bid number and alternate id, as the site's quick search does. |
| `match` | string | No | `all` (default): every filled criterion must match (the form's default). `any`: the site's Any/OR switch; the keyword is copied into the description, item description, bid number and alternate id fields, and a row matches when ANY filled criterion matches - so combining `any` with `status` or `type_code` returns every bid with that status or type, not the intersection. Use `any` for keyword-only quick searches and `all` when combining filters. |
| `nigp_class` | string | No | NIGP class code of the form's NIGP Class dropdown, e.g. `43-23`. Pattern: ^[0-9]{2}-[0-9]{2}$. |
| `opening_date_from` | string | No | Bid opening date lower bound as the form takes it, MM/DD/YYYY. Pattern: ^(0[1-9]/1[0-2])/(0[1-9]/[12][0-9]/3[01])/[0-9]{4}$. |
| `opening_date_to` | string | No | Bid opening date upper bound, MM/DD/YYYY. Pattern: ^(0[1-9]/1[0-2])/(0[1-9]/[12][0-9]/3[01])/[0-9]{4}$. |
| `organization` | string | No | Organization (agency) code as the site uses it, e.g. `1060`, or its name as listed, e.g. `Executive Office of Technology Services and Security`; a unique case-insensitive fragment of the name is accepted, an ambiguous one is rejected with candidates. |
| `status` | string | No | Status code: 2BA Approved, 2BCL Closed, 2BE Evaluated, 2BIA Intent To Award, 2BO Opened, 2BPO Bid to PO, 2BS Sent (open for responses). |
| `type_code` | string | No | Solicitation type: NS Non-Statewide Solicitation, SH Historical Solicitation, SS Statewide Solicitation. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "next_cursor": null,
  "observed_at_ms": 1798476625831,
  "offset": 0,
  "page_size": 25,
  "query": {
    "bid_number": "BD-27-1060-ITD00-ITD00-133949",
    "buyer_id": null,
    "buyer_name": null,
    "category_code": null,
    "category_name": null,
    "keyword": null,
    "match": "all",
    "nigp_class": null,
    "nigp_class_name": null,
    "opening_date_from": null,
    "opening_date_to": null,
    "organization_code": null,
    "organization_name": null,
    "status": null,
    "type_code": null
  },
  "records": [
    {
      "alternate_id": "PCR-27-05699",
      "awarded_vendors": "Award in Process",
      "bid_number": "BD-27-1060-ITD00-ITD00-133949",
      "bid_opening_date_local": "2026-10-20T15:00:00",
      "bid_opening_date_text": "10/20/2026 3:00 PM",
      "blanket_number": null,
      "buyer": "Nelson Wong",
      "description": "RFQ-27-05699 Accela Software Solution and Support",
      "detail_url": "https://www.commbuys.com/bso/external/bidDetail.sda?docId=BD-27-1060-ITD00-ITD00-133949&external=true&parentUrl=close",
      "organization_name": "Executive Office of Technology Services and Security",
      "status": "Opened"
    }
  ],
  "source_url": "https://www.commbuys.com/bso/view/search/external/advancedSearchBid.xhtml",
  "time_zone": "America/New_York",
  "total_count": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of solicitation records returned in the current page. |
| `total_count` | The total number of solicitation records matching the search criteria across all pages. |
| `next_cursor` | The offset value to pass as the cursor parameter for the next page of results, or null if on the last page. |
| `records[].bid_number` | The unique solicitation identifier assigned by COMMBUYS, such as BD-27-1060-ITD00-ITD00-133949. |
| `records[].alternate_id` | The agency-specific internal tracking identifier or secondary reference code. |
| `records[].description` | The text summary describing the scope or subject of the solicitation. |
| `records[].bid_opening_date_local` | The bid opening deadline converted to ISO 8601 wall-clock format (YYYY-MM-DDTHH:MM:SS) in local Massachusetts time. |
| `records[].organization_name` | The full name of the government department or agency issuing the solicitation. |
| `records[].status` | The lifecycle status of the solicitation, such as Opened, Closed, or Approved. |
| `records[].detail_url` | The direct public web link to the solicitation view on the COMMBUYS portal. |

### Notes

- Results return in fixed page increments of 25 rows; pass the `next_cursor` offset along with the original search parameters to fetch subsequent pages.
- Date filter parameters `opening_date_from` and `opening_date_to` require the MM/DD/YYYY format.
- To retrieve full details for a found record, pass `records[].bid_number` to [commbuys/get-bid](get-bid.md) or `records[].blanket_number` to [commbuys/get-blanket](get-blanket.md).
- To view only currently active solicitations without defining specific search filters, use [commbuys/list-open-bids](list-open-bids.md).
- Data comes from COMMBUYS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/commbuys/search-bids.json`](../../../catalog/models/commbuys/search-bids.json) · Store page: https://www.sandbase.ai/model/commbuys/search-bids
