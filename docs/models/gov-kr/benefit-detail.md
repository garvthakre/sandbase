# gov.kr benefit catalogue and Benefit Detail API: pricing, parameters and code examples

`gov-kr/benefit-detail` · data API · gov.kr benefit catalogue and · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-kr-benefit-catalogue-and.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-kr%2Fbenefit-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After benefit_search or benefit_suggest returned a svc_seq, or when given a plus.gov.kr benefitSrvcDtl URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fbenefit-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fbenefit-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-kr/benefit-detail", "svc_seq": "1000040"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-kr/benefit-detail', {'svc_seq': '1000040'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-kr/benefit-detail", {
  "svc_seq": "1000040"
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
	result, err := c.Run(ctx, "gov-kr/benefit-detail", sandbase.Params{
		"svc_seq": "1000040",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-kr/benefit-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A plus.gov.kr benefit detail URL (…/benefitSrvcDtl?svcSeq=…&svcId=…) instead of svc_seq.  |
| `svc_id` | string |  | Public service id from the same item (optional; the site accepts svc_seq alone). Pattern: ^[A-Za-z0-9]{1,20}$.  |
| `svc_seq` | string |  | Benefit sequence from benefit_search items[].svc_seq, e.g. 1000040. Pattern: ^[0-9]{1,9}$.  |

## Details

This API retrieves full details for a single government benefit from South Korea's 혜택알리미 catalogue. It returns eligibility criteria, application instructions, legal foundations, support contents, and managing agency contacts. Requests require either a numeric benefit sequence identifier or a full plus.gov.kr benefit detail URL.

### Use cases

- Displaying comprehensive eligibility requirements and application steps for a benefit selected from search results.
- Extracting statutory references and local ordinance links associated with a municipal welfare policy.
- Resolving a shared plus.gov.kr benefit detail URL into structured data fields.
- Auditing required submission documents and application deadlines for public aid programs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-kr/benefit-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"svc_seq": "1000040"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `svc_id` | string | No | Public service id from the same item (optional; the site accepts svc_seq alone). Pattern: ^[A-Za-z0-9]{1,20}$. |
| `svc_seq` | string | No | Benefit sequence from benefit_search items[].svc_seq, e.g. 1000040. Pattern: ^[0-9]{1,9}$. |
| `url` | string | No | A plus.gov.kr benefit detail URL (…/benefitSrvcDtl?svcSeq=…&svcId=…) instead of svc_seq. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "application_method": "gov24_online",
  "application_method_code": "01",
  "application_period": "병원 진료 후 2개월 이내 신청",
  "application_process": "구로구 보건소 방문신청 및 정부24 온라인신청\r\n\r\n ★온라인신청시 처리완료 문자 발송 후 입금까지 약 1달 소요됨★\r\n- 접수 시 처리완료 문자가 바로 발송됩니다.\r\n- 실제 입금은 익월 중순쯤 처리되어 약 1달 정도 소요되니 참고 바랍니다.",
  "application_process_type": null,
  "contact": "건강증진과(02-860-3285)",
  "contact_phone": null,
  "country": "KR",
  "external_site_url": null,
  "jurisdiction": "서울특별시 구로구",
  "language": "ko",
  "last_modified": "2026-11-04",
  "legal_basis": [
    {
      "announcement_date": "20230921",
      "announcement_no": "1756",
      "article": null,
      "clause": null,
      "kind": "자치법규",
      "name": "서울특별시 구로구 출산장려 및 다자녀 가정 지원에 관한 조례",
      "paragraph": null,
      "seq": "1853083",
      "url": "https://www.law.go.kr/자치법규/서울특별시 구로구 출산장려 및 다자녀 가정 지원에 관한 조례/(1756,20230921)"
    }
  ],
  "name": "0세아 의료비 지원",
  "observed_at_ms": 1798476677517,
  "purpose": null,
  "receiving_organization": "보건소",
  "required_documents": "* 신청인제출서류\r\n     -진료비 영수증 , 진료비세부내역서 원본(진료비영수증은 요양급여,비급여,본인부담금,보험부담금 등이 기재된 상세 영수증)\r\n     \r\n  * 공무원 확인 가능 서류(신청인 미제출 서류)\r\n      -주민등록등본 1부\r\n      -건강보험카드 사본 또...",
  "required_documents_consent": null,
  "required_documents_official": null,
  "selection_criteria": null,
  "summary": "생후 0세 아동이 필요한 예방접종, 검진 등 의료서비스를 받을 수 있도록 비용을 지원하여 초기 건강 관리를 돕습니다.",
  "support_content": "출생 후 1년동안 발생되는 의료비 중 본인부담금 지원\r\n※원외약제비 지원 불가\r\n\r\n★처리완료 문자 발송 후 입금까지 약 2달 소요됨★\r\n- 접수 시 처리완료 문자가 바로 발송됩니다.\r\n- 실제 입금은 익월 중순쯤 처리되어 약 1달 정도 소요되니 참고 바랍니다.",
  "support_form": null,
  "svc_id": "316000000102",
  "svc_seq": "1000040",
  "target": "기준중위소득  80%이하 가구의 0세아",
  "url": "https://plus.gov.kr/portal/benefitV2/benefitTotalSrvcList/benefitSrvcDtl?svcSeq=1000040&bnefType=all&svcId=316000000102"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `svc_seq` | The unique numeric identifier for the benefit service as a string. |
| `name` | The official Korean title of the welfare or support benefit. |
| `target` | Text describing the demographic and income criteria of eligible recipients. |
| `support_content` | Details on the type, duration, and conditions of financial or service assistance provided. |
| `application_method` | Submission channel code indicating online or in-person application procedures. |
| `application_period` | The valid timeframe or deadline for filing an application. |
| `required_documents` | Unstructured list of documentation required from the applicant versus documents verified directly by public officials. |
| `legal_basis[].url` | Web link to the exact statutory text or local ordinance on law.go.kr. |
| `last_modified` | Date the benefit entry was last updated in the government registry, formatted as YYYY-MM-DD. |
| `observed_at_ms` | Unix millisecond timestamp recording when the record was captured. |

### Notes

- Obtain valid `svc_seq` identifiers using [gov-kr/benefit-search](benefit-search.md) or [gov-kr/benefit-suggest](benefit-suggest.md).
- Pass either `svc_seq` (1 to 9 digits) or a valid `url` parameter; including `svc_id` is optional.
- An unknown `svc_seq` returns a not_found error, while an identifier longer than 9 digits returns an invalid_input error.
- Unassigned properties such as `selection_criteria` or `purpose` return as null when not provided in the source record.
- Data comes from gov.kr benefit catalogue and and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-kr/benefit-detail.json`](../../../catalog/models/gov-kr/benefit-detail.json) · Store page: https://www.sandbase.ai/model/gov-kr/benefit-detail
