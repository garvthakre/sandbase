# Taiwan Government e-Procurement Award Detail API: pricing, parameters and code examples

`web-pcc-gov-tw/award-detail` · data API · Taiwan Government e-Procurement · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-government-e-procurement.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-pcc-gov-tw%2Faward-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_awards, to read one award or failed-to-award notice by its base64 pk and kind (or a pasted QueryAtmAwardDetail / urlSelector atm or nonAtm URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Faward-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Faward-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-pcc-gov-tw/award-detail", "pk": "NzEyOTE3MjM="}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-pcc-gov-tw/award-detail', {'pk': 'NzEyOTE3MjM='})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-pcc-gov-tw/award-detail", {
  "pk": "NzEyOTE3MjM="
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
	result, err := c.Run(ctx, "web-pcc-gov-tw/award-detail", sandbase.Params{
		"pk": "NzEyOTE3MjM=",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-pcc-gov-tw/award-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pk` | string | yes | pkAtmMain as base64 (NzEyOTE3MjM=), the raw integer, a web.pcc.gov.tw URL carrying pkAtmMain= or pk= (the URL path also fixes kind), or the pk of a search_awards row unchanged (mirror rows read key\|org_id\|case_no).  |
| `kind` | string |  | award (QueryAtmAwardDetail, default) or non_award (QueryAtmNonAwardDetail), as reported by search_awards.  |
| `org_id` | string |  | Agency code (機關代碼) of the notice, e.g. 04129719, from the search result; needed with case_no when the mirror serves and pk is a bare key.  |
| `case_no` | string |  | Agency case number (標案案號) of the notice, e.g. CGH115032, from the search result; used with org_id for the mirror fallback.  |

## Details

This API retrieves detailed notice records for Taiwanese government procurement awards and non-award determinations. It accepts an award primary key (pk) along with optional agency and case identifiers, returning structured metadata, bidder details, item breakdowns, and original form sections. The evaluation committee section is excluded from the extracted response.

### Use cases

- Verify winning vendors, contract amounts, and unified business numbers for specific public tenders.
- Monitor competitor bids and award history on procurement opportunities by agency or case number.
- Extract itemized line items and total contract awards in New Taiwan Dollars (TWD).
- Audit tender outcomes and unsuccessful bidding attempts across Taiwanese government organizations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-pcc-gov-tw/award-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"case_no": "115116001074", "org_id": "A.17.1", "pk": "NzEyOTE3MjM="}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_no` | string | No | Agency case number (標案案號) of the notice, e.g. CGH115032, from the search result; used with org_id for the mirror fallback. |
| `kind` | string | No | award (QueryAtmAwardDetail, default) or non_award (QueryAtmNonAwardDetail), as reported by search_awards. |
| `org_id` | string | No | Agency code (機關代碼) of the notice, e.g. 04129719, from the search result; needed with case_no when the mirror serves and pk is a bare key. |
| `pk` | string | Yes | pkAtmMain as base64 (NzEyOTE3MjM=), the raw integer, a web.pcc.gov.tw URL carrying pkAtmMain= or pk= (the URL path also fixes kind), or the pk of a search_awards row unchanged (mirror rows read key/org_id/case_no). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "award_date": "2026-09-11",
  "award_date_roc": "115/09/11",
  "award_way": "準用最有利標",
  "bidder_count": 1,
  "bidders": [
    {
      "award_amount_twd": 124092000,
      "awarded": true,
      "country": "中華民國(Republic of China (Taiwan))",
      "fields": [
        {
          "label": "廠商代碼",
          "value": "55765649"
        }
      ],
      "index": 1,
      "vendor_id": "55765649",
      "vendor_name": "中華資安國際股份有限公司 (CHT Security Co., Ltd.)"
    }
  ],
  "case_no": "115116001074",
  "items": [
    {
      "fields": [
        {
          "label": "品項名稱",
          "value": "勞動部勞工保險局115年資訊安全防護作業委外服務案"
        }
      ],
      "index": 1,
      "name": "勞動部勞工保險局115年資訊安全防護作業委外服務案"
    }
  ],
  "kind": "award",
  "notice_date": "2026-09-29",
  "notice_date_roc": "115/09/29",
  "observed_at_ms": 1798442850682,
  "org_id": "A.17.1",
  "org_name": "勞動部勞工保險局",
  "pk": "NzEyOTE3MjM=",
  "pk_numeric": 71291723,
  "sections": [
    {
      "fields": [
        {
          "label": "機關代碼",
          "value": "A.17.1"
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
    "url": "https://pcc-api.openfun.app/api/tender?unit_id=A.17.1&job_number=115116001074"
  },
  "source_url": "https://web.pcc.gov.tw/tps/atm/AtmAwardWithoutSso/QueryAtmAwardDetail?pkAtmMain=NzEyOTE3MjM%3D",
  "tender_name": "勞動部勞工保險局115年資訊安全防護作業委外服務案",
  "tender_way": "經公開評選或公開徵求之限制性招標",
  "total_award_amount_twd": 124092000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_no` | The procuring agency's case number for the tender. |
| `award_date` | The date the contract was awarded, formatted as YYYY-MM-DD. |
| `total_award_amount_twd` | Total value of the contract award expressed as an integer in New Taiwan Dollars (TWD). |
| `bidders[].vendor_id` | Tax identification number or business registration code of the bidder. |
| `bidders[].awarded` | Boolean flag indicating whether this specific vendor won the contract. |
| `bidders[].award_amount_twd` | Final awarded amount for this vendor in New Taiwan Dollars (TWD). |
| `items[].name` | Name or title of the awarded procurement item or service. |
| `sections[].fields[].label` | The original field label extracted from the government notice page. |
| `sections[].fields[].value` | The corresponding text value for the specific label on the notice form. |

### Notes

- Use after searching tenders with [web-pcc-gov-tw/search-awards](search-awards.md) to inspect the complete notice details.
- The `pk` parameter accepts a base64 string, an integer ID, or a full procurement portal URL containing the notice identifier.
- When using mirror fallback data, both `org_id` and `case_no` must be supplied alongside `pk`.
- Set `kind` to `award` for standard award notices or `non_award` for notices where no award was made.
- Data comes from Taiwan Government e-Procurement and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-pcc-gov-tw/award-detail.json`](../../../catalog/models/web-pcc-gov-tw/award-detail.json) · Store page: https://www.sandbase.ai/model/web-pcc-gov-tw/award-detail
