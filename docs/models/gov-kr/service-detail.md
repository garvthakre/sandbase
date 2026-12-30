# gov.kr benefit catalogue and Service Detail API: pricing, parameters and code examples

`gov-kr/service-detail` · data API · gov.kr benefit catalogue and · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-kr-benefit-catalogue-and.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-kr%2Fservice-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After service_search returned srvc_id/type_sn, or when given a plus.gov.kr searchdtl URL or a www.gov.kr AA020InfoCappView.do URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fservice-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fservice-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-kr/service-detail", "srvc_id": "17410000001", "type_sn": "01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-kr/service-detail', {'srvc_id': '17410000001', 'type_sn': '01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-kr/service-detail", {
  "srvc_id": "17410000001",
  "type_sn": "01"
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
	result, err := c.Run(ctx, "gov-kr/service-detail", sandbase.Params{
		"srvc_id": "17410000001",
		"type_sn": "01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-kr/service-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A plus.gov.kr searchdtl URL (?srvcId=…&typeSn=…) or www.gov.kr AA020InfoCappView.do URL (?CappBizCD=…&tp_seq=…) instead of srvc_id.  |
| `srvc_id` | string |  | Civil-service id from service_search items[].srvc_id, e.g. 13100000026. Pattern: ^[A-Za-z0-9]{1,20}$.  |
| `type_sn` | string |  | Service type sequence, default 01. Pattern: ^[0-9]{2}$.  |

## Details

This API retrieves consolidated guide details for a specific South Korean civil service (민원), combining outline information, verification dates, and administrative metadata. It accepts either a service identifier (`srvc_id`) with a service type sequence (`type_sn`), or a direct portal URL from gov.kr or plus.gov.kr. The endpoint returns detailed eligibility criteria, required submission documents, associated legal bases, and online application availability.

### Use cases

- Displaying comprehensive requirements and application documents for a civil service found via [gov-kr/service-search](service-search.md).
- Resolving direct gov.kr or plus.gov.kr service URLs into structured JSON metadata.
- Checking whether a specific government benefit or administrative procedure supports online application.
- Extracting statutory references and managing department codes for Korean administrative procedures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-kr/service-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"srvc_id": "17410000001", "type_sn": "01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `srvc_id` | string | No | Civil-service id from service_search items[].srvc_id, e.g. 13100000026. Pattern: ^[A-Za-z0-9]{1,20}$. |
| `type_sn` | string | No | Service type sequence, default 01. Pattern: ^[0-9]{2}$. |
| `url` | string | No | A plus.gov.kr searchdtl URL (?srvcId=…&typeSn=…) or www.gov.kr AA020InfoCappView.do URL (?CappBizCD=…&tp_seq=…) instead of srvc_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "application_documents": [
    {
      "article": "2",
      "law": "임신·출산관련 서비스 통합처리에 관한 규정",
      "name": "출산서비스 통합처리 신청서"
    }
  ],
  "application_methods": [
    "방문"
  ],
  "apply_button_label": "신청하기",
  "apply_url": null,
  "approved_at": "2024-05-02",
  "country": "KR",
  "description": "출생신고와 함께 각종 출산지원 서비스를 읍면동 또는 정부24에서 한 번에 통합신청하는 서비스입니다.",
  "eligibility": "본인 또는 대리인(온라인은 대리인 신청 불가)",
  "faqs": [],
  "fee": "수수료 없음</br> ※ 구비서류 제출을 위한 수수료는 별도",
  "jurisdiction": {
    "department": "행정정보공유과",
    "department_code": "1741937",
    "institution_code": "1741000",
    "organization": "행정안전부 인공지능정부실 인공지능정부서비스국 행정정보공유과",
    "phone": null
  },
  "language": "ko",
  "legal_basis": [
    {
      "article": "제14조",
      "moleg_id": "1359",
      "name": "민원 처리에 관한 법률",
      "statute_id": "11308"
    }
  ],
  "mobile_url": null,
  "name": "출산 관련 서비스 통합처리 신청(행복출산)",
  "observed_at_ms": 1798476681235,
  "online_apply": true,
  "srvc_id": "17410000001",
  "suspended": false,
  "suspension_notice": null,
  "topics": [
    {
      "name": "임신 및 출산 지원",
      "parent_name": "출산 및 육아 지원",
      "parent_sn": 17,
      "sn": 86
    }
  ],
  "type_sn": "01",
  "url": "https://plus.gov.kr/search/searchdtl?srvcId=17410000001&typeSn=01",
  "verified_at": "2024-07-03"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `srvc_id` | The unique civil-service identifier string matching pattern `^[A-Za-z0-9]{1,20}$`. |
| `type_sn` | The two-digit sequence number identifying the specific service variation. |
| `name` | The official Korean title of the civil service or benefit. |
| `online_apply` | A boolean indicating whether the service can be submitted directly online. |
| `application_documents[].name` | The name of a document required for filing the application. |
| `application_methods[]` | Channels through which an application can be submitted, such as visit or internet. |
| `jurisdiction.department` | The name of the government department responsible for processing or administering the service. |
| `legal_basis[].name` | The statutory law, enforcement decree, or regulation governing the service. |
| `verified_at` | The date when the service details were last officially verified, formatted as YYYY-MM-DD. |
| `observed_at_ms` | The timestamp when this record was captured, represented as epoch milliseconds. |

### Notes

- Requests can supply either `srvc_id` (paired optionally with `type_sn`, which defaults to "01") or a complete `url` query parameter pointing to a valid searchdtl or AA020InfoCappView page.
- If an unrecognized identifier or URL is provided, the API returns a `not_found` error status.
- Obtain service identifiers and type sequences by first querying [gov-kr/service-search](service-search.md).
- Data comes from gov.kr benefit catalogue and and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-kr/service-detail.json`](../../../catalog/models/gov-kr/service-detail.json) · Store page: https://www.sandbase.ai/model/gov-kr/service-detail
