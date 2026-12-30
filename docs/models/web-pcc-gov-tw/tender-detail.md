# Taiwan Government e-Procurement Tender Detail API: pricing, parameters and code examples

`web-pcc-gov-tw/tender-detail` · data API · Taiwan Government e-Procurement · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-government-e-procurement.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-pcc-gov-tw%2Ftender-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_tenders, to read one tender notice by its base64 pk (or a pasted searchTenderDetail / urlSelector tpam URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Ftender-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Ftender-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-pcc-gov-tw/tender-detail", "pk": "NzE0MjcxNTg="}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-pcc-gov-tw/tender-detail', {'pk': 'NzE0MjcxNTg='})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-pcc-gov-tw/tender-detail", {
  "pk": "NzE0MjcxNTg="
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
	result, err := c.Run(ctx, "web-pcc-gov-tw/tender-detail", sandbase.Params{
		"pk": "NzE0MjcxNTg=",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-pcc-gov-tw/tender-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pk` | string | yes | pkPmsMain as base64 (NzEzNDMxMjY=), the raw integer (71343126), a web.pcc.gov.tw URL carrying pkPmsMain= or pk=, or the pk of a search_tenders row unchanged (mirror rows read key\|org_id\|case_no).  |
| `org_id` | string |  | Agency code (機關代碼) of the notice, e.g. 04129719, from the search result; needed with case_no when the mirror serves and pk is a bare key.  |
| `case_no` | string |  | Agency case number (標案案號) of the notice, e.g. CGH115032, from the search result; used with org_id for the mirror fallback.  |

## Details

This API retrieves full tender notice (招標公告) details from Taiwan's government procurement system, parsing out key metadata alongside comprehensive raw sections. It accepts a tender identifier (`pk`) along with an optional agency code (`org_id`) and case number (`case_no`). It is designed to be called following a search query to obtain detailed bidding specifications and timelines.

### Use cases

- Retrieve opening locations, bid deadlines, and budget figures for a specific tender notice.
- Inspect structured notice blocks such as agency, procurement, and tendering details as label-value pairs.
- Verify award determination methods and procurement categories for compliance workflows.
- Follow up on results obtained from the [web-pcc-gov-tw/search-tenders](search-tenders.md) endpoint using the returned notice primary keys.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-pcc-gov-tw/tender-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"case_no": "D116-0101", "org_id": "3.82.14.1", "pk": "NzE0MjcxNTg="}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_no` | string | No | Agency case number (標案案號) of the notice, e.g. CGH115032, from the search result; used with org_id for the mirror fallback. |
| `org_id` | string | No | Agency code (機關代碼) of the notice, e.g. 04129719, from the search result; needed with case_no when the mirror serves and pk is a bare key. |
| `pk` | string | Yes | pkPmsMain as base64 (NzEzNDMxMjY=), the raw integer (71343126), a web.pcc.gov.tw URL carrying pkPmsMain= or pk=, or the pk of a search_tenders row unchanged (mirror rows read key/org_id/case_no). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "award_way": "最低標",
  "bid_deadline": "2027-01-04T17:00:00+08:00",
  "bid_deadline_roc": "116/01/04 17:00",
  "budget_twd": 19089000,
  "case_no": "D116-0101",
  "category": "財物類352-醫藥產品",
  "notice_date": "2026-12-28",
  "notice_date_roc": "115/12/28",
  "notice_document_url": null,
  "observed_at_ms": 1798442875781,
  "opening_location": "241新北市三重區新北大道一段3號6樓開標室",
  "opening_time": "2027-01-05T10:00:00+08:00",
  "opening_time_roc": "116/01/05 10:00",
  "org_id": "3.82.14.1",
  "org_name": "新北市立聯合醫院",
  "performance_location": "新北市(非原住民地區)",
  "performance_period": "通知履約日起3年",
  "pk": "NzE0MjcxNTg=",
  "pk_numeric": 71427158,
  "sections": [
    {
      "fields": [
        {
          "label": "機關代碼",
          "value": "3.82.14.1"
        }
      ],
      "title": "機關資料"
    }
  ],
  "source": {
    "data_through": "2026-12-28",
    "kind": "mirror",
    "name": "pcc-api.openfun.app, g0v mirror of 政府電子採購網",
    "terms": "Mirror of web.pcc.gov.tw; reuse follows the site's 著作權聲明 (cite 政府電子採購網 as the source)",
    "url": "https://pcc-api.openfun.app/api/tender?unit_id=3.82.14.1&job_number=D116-0101"
  },
  "source_url": "https://web.pcc.gov.tw/tps/QueryTender/query/searchTenderDetail?pkPmsMain=NzE0MjcxNTg%3D",
  "tender_name": "藥品FETROJA for Injection 1g 開口契約",
  "tender_status": "第二次及以後公開招標",
  "tender_way": "公開招標",
  "unit_name": "新北市立聯合醫院"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_no` | The official procurement case number (標案案號) assigned by the contracting agency. |
| `budget_twd` | The total estimated procurement budget expressed as an integer in New Taiwan Dollars (TWD). |
| `bid_deadline` | The submission deadline for bids formatted as an ISO 8601 timestamp with UTC offset. |
| `bid_deadline_roc` | The bid submission deadline expressed in the Republic of China (ROC) calendar format (YYY/MM/DD HH:mm). |
| `opening_time` | The scheduled date and time for bid opening formatted as an ISO 8601 timestamp with UTC offset. |
| `award_way` | The criteria or method used to award the tender, such as lowest bid (最低標). |
| `sections[]` | A categorized list of notice sections containing grouped raw form fields. |
| `sections[].fields[]` | Individual label-value pairs representing specific procurement attributes within a section. |
| `notice_document_url` | A direct URL link to download the public tender notice document, or null if unavailable or served via mirror fallback. |

### Notes

- The `pk` parameter supports multiple formats, including a base64-encoded string, raw integer, a full `web.pcc.gov.tw` URL containing query parameters, or a composite key formatted as `key|org_id|case_no` from [web-pcc-gov-tw/search-tenders](search-tenders.md).
- When requests fall back to mirror data, `org_id` and `case_no` are required alongside `pk`, and `notice_document_url` will resolve to `null`.
- Dates and times are provided in both international ISO 8601 format and local ROC calendar strings.
- Data comes from Taiwan Government e-Procurement and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-pcc-gov-tw/tender-detail.json`](../../../catalog/models/web-pcc-gov-tw/tender-detail.json) · Store page: https://www.sandbase.ai/model/web-pcc-gov-tw/tender-detail
