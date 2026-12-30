# Taiwan Government e-Procurement Search Tenders API: pricing, parameters and code examples

`web-pcc-gov-tw/search-tenders` · data API · Taiwan Government e-Procurement · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-government-e-procurement.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-pcc-gov-tw%2Fsearch-tenders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding Taiwan public tenders by keyword, agency or case number, or listing notices published in a date window; then call tender_detail with a result's pk.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Fsearch-tenders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Fsearch-tenders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-pcc-gov-tw/search-tenders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-pcc-gov-tw/search-tenders', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-pcc-gov-tw/search-tenders", {});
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
	result, err := c.Run(ctx, "web-pcc-gov-tw/search-tenders", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-pcc-gov-tw/search-tenders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number; use the previous call's next_page.  |
| `org_id` | string |  | Agency code (機關代碼) from lookup_agency, e.g. 3.13.31.25 or A.17.1.  |
| `case_no` | string |  | Agency case number (標案案號), e.g. CGH115032. The site allows a case-number search without a date window.  |
| `category` | string |  | Procurement category (採購性質): works=工程類, goods=財物類, services=勞務類. Default all.  |
| `end_date` | string |  | Notice date window end, Gregorian YYYY-MM-DD (Asia/Taipei). Pattern: ^\d{4}[-/]\d{2}[-/]\d{2}$.  |
| `org_name` | string |  | Agency name keyword (機關名稱).  |
| `date_type` | string |  | Date filter: today (當日 notices), open_for_bidding (等標期內, deadline not yet passed), range (公告日期 between start_date and end_date). Default: range when start_date or end_date is given, otherwise today. A case_no search…  |
| `page_size` | number |  | Rows per page; the site offers 10, 20, 50 or 100. Default 50.  |
| `start_date` | string |  | Notice date window start, Gregorian YYYY-MM-DD (Asia/Taipei). Pattern: ^\d{4}[-/]\d{2}[-/]\d{2}$.  |
| `tender_way` | string |  | Tendering method (招標方式); default all. open=公開招標, e_quotation=公開取得電子報價單, quotation_or_proposal=公開取得報價單或企劃書, restricted_evaluated=經公開評選或公開徵求之限制性招標, selective_list=選擇性招標(建立合格廠商名單), selective_list_invite=選擇性招標(後續邀標),…  |
| `tender_name` | string |  | Keyword matched against the tender name (標案名稱), e.g. 資訊系統.  |
| `tender_type` | string |  | Notice type: tender (招標公告, default), appeal (公開徵求), public_read (公開閱覽), forecast (政府採購預告).  |

## Details

This API searches Taiwan government electronic procurement notices, including tender calls, appeals, public viewings, and procurement forecasts. It returns a paginated list of tender records containing agency details, tender names, procurement categories, budget amounts, and primary key identifiers. Users can query by keywords, agency ID or name, case number, tendering method, and notice publication dates.

### Use cases

- Search for active government procurement opportunities by keyword or agency name.
- Monitor newly posted public tenders published across Taiwan agencies on a specific date.
- Retrieve the unique base64 primary key (`pk`) required to fetch complete procurement specifications.
- Track historical tender notices associated with a specific agency case number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-pcc-gov-tw/search-tenders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_no` | string | No | Agency case number (標案案號), e.g. CGH115032. The site allows a case-number search without a date window. |
| `category` | string | No | Procurement category (採購性質): works=工程類, goods=財物類, services=勞務類. Default all. |
| `date_type` | string | No | Date filter: today (當日 notices), open_for_bidding (等標期內, deadline not yet passed), range (公告日期 between start_date and end_date). Default: range when start_date or end_date is given, otherwise today. A case_no search without dates defaults to an unbounded range (the site's form submits 日期區間 with both dates blank, matching every notice of that case); query.date_type then echoes range with null start_date/end_date. |
| `end_date` | string | No | Notice date window end, Gregorian YYYY-MM-DD (Asia/Taipei). Pattern: ^\d{4}[-/]\d{2}[-/]\d{2}$. |
| `org_id` | string | No | Agency code (機關代碼) from lookup_agency, e.g. 3.13.31.25 or A.17.1. |
| `org_name` | string | No | Agency name keyword (機關名稱). |
| `page` | number | No | 1-based page number; use the previous call's next_page. |
| `page_size` | number | No | Rows per page; the site offers 10, 20, 50 or 100. Default 50. |
| `start_date` | string | No | Notice date window start, Gregorian YYYY-MM-DD (Asia/Taipei). Pattern: ^\d{4}[-/]\d{2}[-/]\d{2}$. |
| `tender_name` | string | No | Keyword matched against the tender name (標案名稱), e.g. 資訊系統. |
| `tender_type` | string | No | Notice type: tender (招標公告, default), appeal (公開徵求), public_read (公開閱覽), forecast (政府採購預告). |
| `tender_way` | string | No | Tendering method (招標方式); default all. open=公開招標, e_quotation=公開取得電子報價單, quotation_or_proposal=公開取得報價單或企劃書, restricted_evaluated=經公開評選或公開徵求之限制性招標, selective_list=選擇性招標(建立合格廠商名單), selective_list_invite=選擇性招標(後續邀標), selective_case=選擇性招標(個案), e_bidding=電子競價, restricted=限制性招標(未經公開評選). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": true,
  "next_page": 2,
  "observed_at_ms": 1798441549058,
  "page": 1,
  "page_size": 50,
  "query": {
    "case_no": null,
    "category": "all",
    "date_type": "today",
    "end_date": null,
    "org_id": null,
    "org_name": null,
    "start_date": null,
    "tender_name": null,
    "tender_type": "tender",
    "tender_way": "all"
  },
  "results": [
    {
      "budget_twd": 19089000,
      "case_no": "D116-0101",
      "category": "財物類",
      "correction_note": null,
      "deadline": null,
      "deadline_roc": null,
      "detail_url": "https://web.pcc.gov.tw/prkms/urlSelector/common/tpam?pk=NzE0MjcxNTg=",
      "notice_date": "2026-12-28",
      "notice_date_roc": "115/12/28",
      "org_id": "3.82.14.1",
      "org_name": "新北市立聯合醫院",
      "pk": "NzE0MjcxNTg=|3.82.14.1|D116-0101",
      "row": 1,
      "tender_name": "藥品FETROJA for Injection 1g 開口契約",
      "tender_way": "公開招標",
      "transmission_seq": null
    }
  ],
  "source": {
    "data_through": "2026-12-28",
    "kind": "mirror",
    "name": "pcc-api.openfun.app, g0v mirror of 政府電子採購網",
    "terms": "Mirror of web.pcc.gov.tw; reuse follows the site's 著作權聲明 (cite 政府電子採購網 as the source)",
    "url": "https://pcc-api.openfun.app/api/listbydate?date=20261228"
  },
  "source_url": "https://pcc-api.openfun.app/api/listbydate?date=20261228",
  "total_count": 810
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next` | A boolean indicating whether there are additional pages of results available. |
| `next_page` | The 1-based page number to request in the subsequent query, or null if on the last page. |
| `total_count` | The total number of tender notices matching the given search criteria. |
| `results[].pk` | The composite primary key consisting of the base64 tender identifier, agency code, and case number separated by pipes. |
| `results[].case_no` | The procurement case number assigned by the publishing agency. |
| `results[].tender_name` | The official title or description of the procurement tender. |
| `results[].budget_twd` | The allocated tender budget expressed in New Taiwan Dollars (TWD). |
| `results[].org_id` | The hierarchical agency code of the issuing government entity. |
| `results[].notice_date` | The tender publication date formatted as Gregorian YYYY-MM-DD. |
| `results[].notice_date_roc` | The tender publication date in Republic of China format (YYY/MM/DD). |

### Notes

- Pass the base64 string from `results[].pk` to [web-pcc-gov-tw/tender-detail](tender-detail.md) to retrieve comprehensive tender specifications.
- Agency codes for the `org_id` parameter can be resolved using [web-pcc-gov-tw/lookup-agency](lookup-agency.md).
- Pagination is controlled via `page` (1-based) and `page_size` (supporting 10, 20, 50, or 100 items per page).
- Date filters `start_date` and `end_date` require Gregorian dates formatted as YYYY-MM-DD in the Asia/Taipei timezone.
- Data comes from Taiwan Government e-Procurement and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-pcc-gov-tw/search-tenders.json`](../../../catalog/models/web-pcc-gov-tw/search-tenders.json) · Store page: https://www.sandbase.ai/model/web-pcc-gov-tw/search-tenders
