# Taiwan Government e-Procurement Search Awards API: pricing, parameters and code examples

`web-pcc-gov-tw/search-awards` · data API · Taiwan Government e-Procurement · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-government-e-procurement.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-pcc-gov-tw%2Fsearch-awards#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding who won Taiwan public contracts, by keyword, agency, vendor tax id or date window; then call award_detail with a result's pk and kind.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Fsearch-awards#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Fsearch-awards#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-pcc-gov-tw/search-awards", "end_date": "2026-10-04", "start_date": "2026-09-01", "winner_name": "中華資安國際", "winner_tax_id": "55765649"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-pcc-gov-tw/search-awards', {'end_date': '2026-10-04', 'start_date': '2026-09-01', 'winner_name': '中華資安國際', 'winner_tax_id': '55765649'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-pcc-gov-tw/search-awards", {
  "end_date": "2026-10-04",
  "start_date": "2026-09-01",
  "winner_name": "中華資安國際",
  "winner_tax_id": "55765649"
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
	result, err := c.Run(ctx, "web-pcc-gov-tw/search-awards", sandbase.Params{
		"end_date": "2026-10-04",
		"start_date": "2026-09-01",
		"winner_name": "中華資安國際",
		"winner_tax_id": "55765649",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-pcc-gov-tw/search-awards` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `org_id` | string |  | Agency code from lookup_agency.  |
| `status` | string |  | awarded=決標公告 (default), not_awarded=無法決標, cancelled=撤銷公告.  |
| `case_no` | string |  | Case no.  |
| `category` | string |  | Category.  |
| `end_date` | string |  | Award-notice date window end, YYYY-MM-DD. Default: today in Asia/Taipei. Pattern: ^\d{4}[-/]\d{2}[-/]\d{2}$.  |
| `org_name` | string |  | Org name.  |
| `page_size` | number |  | Page size.  |
| `start_date` | string |  | Award-notice date window start, YYYY-MM-DD. The site requires a window: when omitted, defaults to 7 days before end_date (a date_window_defaulted warning says which window was searched; the site's own form pre-fills…  |
| `tender_way` | string |  | Tender way.  |
| `bidder_name` | string |  | 投標廠商名稱 keyword.  |
| `tender_name` | string |  | Tender name.  |
| `winner_name` | string |  | 得標廠商名稱 keyword.  |
| `amount_range` | string |  | 採購級距: below_notice=未達公告金額, notice_to_audit=公告金額以上未達查核金額, audit_to_huge=查核金額以上未達巨額, huge=巨額.  |
| `bidder_tax_id` | string |  | Pattern: ^[0-9A-Za-z]{1,20}$.  |
| `winner_tax_id` | string |  | 得標廠商代碼: 8-digit Taiwan unified business number, e.g. 55765649. Pattern: ^[0-9A-Za-z]{1,20}$.  |
| `max_amount_twd` | number |  | Max amount twd.  |
| `min_amount_twd` | number |  | 決標金額 lower bound in TWD.  |

## Details

This API searches Taiwan public procurement award notices, failed-to-award notices, and cancellation notices. Queries can be filtered by tender name, procuring agency, vendor name or tax ID, procurement amount range, status, and notice date windows. It returns paginated summary listings with identifiers required to retrieve complete notice details.

### Use cases

- Track public contracts awarded to a specific vendor using their 8-digit Taiwan Unified Business Number.
- Monitor newly published contract awards within a specific government agency or date range.
- Identify awarded tenders within defined monetary thresholds or category classifications.
- Extract record keys (`pk`) and notice types (`kind`) to look up full contract award terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-pcc-gov-tw/search-awards" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"end_date": "2026-10-04", "start_date": "2026-09-01", "winner_name": "中華資安國際", "winner_tax_id": "55765649"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `amount_range` | string | No | 採購級距: below_notice=未達公告金額, notice_to_audit=公告金額以上未達查核金額, audit_to_huge=查核金額以上未達巨額, huge=巨額. |
| `bidder_name` | string | No | 投標廠商名稱 keyword. |
| `bidder_tax_id` | string | No | Pattern: ^[0-9A-Za-z]{1,20}$. |
| `case_no` | string | No | Case no. |
| `category` | string | No | Category. |
| `end_date` | string | No | Award-notice date window end, YYYY-MM-DD. Default: today in Asia/Taipei. Pattern: ^\d{4}[-/]\d{2}[-/]\d{2}$. |
| `max_amount_twd` | number | No | Max amount twd. |
| `min_amount_twd` | number | No | 決標金額 lower bound in TWD. |
| `org_id` | string | No | Agency code from lookup_agency. |
| `org_name` | string | No | Org name. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `start_date` | string | No | Award-notice date window start, YYYY-MM-DD. The site requires a window: when omitted, defaults to 7 days before end_date (a date_window_defaulted warning says which window was searched; the site's own form pre-fills today for both dates). Multi-year windows are accepted, e.g. 2024-01-01..2025-12-31. Pattern: ^\d{4}[-/]\d{2}[-/]\d{2}$. |
| `status` | string | No | awarded=決標公告 (default), not_awarded=無法決標, cancelled=撤銷公告. |
| `tender_name` | string | No | Tender name. |
| `tender_way` | string | No | Tender way. |
| `winner_name` | string | No | 得標廠商名稱 keyword. |
| `winner_tax_id` | string | No | 得標廠商代碼: 8-digit Taiwan unified business number, e.g. 55765649. Pattern: ^[0-9A-Za-z]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": false,
  "next_page": null,
  "observed_at_ms": 1798442869881,
  "page": 1,
  "page_size": 50,
  "query": {
    "amount_range": "all",
    "bidder_name": null,
    "bidder_tax_id": null,
    "case_no": null,
    "category": "all",
    "end_date": "2026-10-04",
    "max_amount_twd": null,
    "min_amount_twd": null,
    "org_id": null,
    "org_name": null,
    "start_date": "2026-09-01",
    "status": "awarded",
    "tender_name": null,
    "tender_way": "all",
    "winner_name": "中華資安國際",
    "winner_tax_id": "55765649"
  },
  "results": [
    {
      "announcement_seq": null,
      "award_amount_twd": 124092000,
      "case_no": "115116001074",
      "category": null,
      "detail_url": "https://web.pcc.gov.tw/prkms/urlSelector/common/atm?pk=NzEyOTE3MjM=",
      "kind": "award",
      "notice_date": "2026-09-29",
      "notice_date_roc": "115/09/29",
      "org_id": "A.17.1",
      "org_name": "勞動部勞工保險局",
      "pk": "NzEyOTE3MjM=|A.17.1|115116001074",
      "row": 1,
      "tender_name": "勞動部勞工保險局115年資訊安全防護作業委外服務案",
      "tender_way": null
    }
  ],
  "source": {
    "data_through": "2026-12-28",
    "kind": "mirror",
    "name": "pcc-api.openfun.app, g0v mirror of 政府電子採購網",
    "terms": "Mirror of web.pcc.gov.tw; reuse follows the site's 著作權聲明 (cite 政府電子採購網 as the source)",
    "url": "https://pcc-api.openfun.app/api/searchbycompanyname?query=%E4%B8%AD%E8%8F%AF%E8%B3%87%E5%AE%89%E5%9C%8B%E9%9A%9B&page=1"
  },
  "source_url": "https://pcc-api.openfun.app/api/searchbycompanyname?query=%E4%B8%AD%E8%8F%AF%E8%B3%87%E5%AE%89%E5%9C%8B%E9%9A%9B&page=1",
  "total_count": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | The total number of award notice records matching the search query. |
| `has_next` | Boolean indicating whether further pages of results are available. |
| `results[].case_no` | The agency-assigned procurement case or tender reference number. |
| `results[].tender_name` | The title or subject line of the procurement tender. |
| `results[].award_amount_twd` | The final contract award amount in New Taiwan Dollars (TWD). |
| `results[].notice_date` | The publication date of the award notice in YYYY-MM-DD format. |
| `results[].org_id` | The standardized agency code of the procuring organization. |
| `results[].org_name` | The legal name of the procuring government department or agency. |
| `results[].kind` | The notice classification type, such as 'award'. |
| `results[].pk` | The compound record key composed of the base64 notice identifier, agency ID, and case number. |

### Notes

- Date parameters accept YYYY-MM-DD strings; if `start_date` is omitted, it defaults to seven days prior to `end_date`.
- Vendor tax IDs in `winner_tax_id` and `bidder_tax_id` must follow the 8-digit Taiwan Unified Business Number format.
- Agency codes for the `org_id` parameter can be verified via [lookup-agency](lookup-agency.md).
- Pass `pk` and `kind` from the results list into [award-detail](award-detail.md) to retrieve the complete notice content.
- Data comes from Taiwan Government e-Procurement and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-pcc-gov-tw/search-awards.json`](../../../catalog/models/web-pcc-gov-tw/search-awards.json) · Store page: https://www.sandbase.ai/model/web-pcc-gov-tw/search-awards
