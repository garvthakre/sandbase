# gov.kr benefit catalogue and Service Search API: pricing, parameters and code examples

`gov-kr/service-search` · data API · gov.kr benefit catalogue and · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-kr-benefit-catalogue-and.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-kr%2Fservice-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find an administrative service (certificate, registration, application) by keyword; then call service_detail with srvc_id and type_sn.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fservice-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fservice-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-kr/service-search", "query": "출산"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-kr/service-search', {'query': '출산'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-kr/service-search", {
  "query": "출산"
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
	result, err := c.Run(ctx, "gov-kr/service-search", sandbase.Params{
		"query": "출산",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-kr/service-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `count` | number |  | Items per page (default 10).  |
| `query` | string | yes | Korean search terms, e.g. 출산, 토지대장.  |
| `start` | number |  | 0-based offset; pass the previous result's `next_start`.  |

## Details

Searches the South Korean civil-service guide (민원) for administrative procedures, applications, and official certificates matching a Korean text query. It returns service titles, managing departments, summaries, topic facets, and portal links. The primary input is a Korean keyword string with optional offset pagination parameters.

### Use cases

- Find administrative service IDs and type numbers required to fetch full application guides from [gov-kr/service-detail](service-detail.md).
- Locate direct Gov24 application URLs for specific civil complaints such as parental leave pay or birth registration.
- Check whether an administrative service supports mobile submission or is currently undergoing maintenance.
- Aggregate service counts by topic and subtopic facets for a given search term.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-kr/service-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "출산"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | number | No | Items per page (default 10). |
| `query` | string | Yes | Korean search terms, e.g. 출산, 토지대장. |
| `start` | number | No | 0-based offset; pass the previous result's `next_start`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "KR",
  "items": [
    {
      "demand_code": "SVCSD003",
      "department": "행정안전부",
      "doc_id": "1741000000101",
      "gov24_url": "https://www.gov.kr/mw/AA020InfoCappView.do?&CappBizCD=17410000001&tp_seq=01",
      "mobile_apply": true,
      "service_class_code": "SVCSC001",
      "srvc_id": "17410000001",
      "subtopic_code": "0086",
      "subtopic_name": "임신 및 출산 지원",
      "summary": "출생신고와 함께 각종 출산지원 서비스를 읍면동 또는 정부24에서 한 번에 통합신청하는 서비스입니다.",
      "suspended": false,
      "suspension_notice": "주민등록정보시스템 재해복구 모의훈련으로 인해 서비스를 일시 중단합니다.\n이용에 참고해주세요.\n\n중단일시 : 2026.12.15.(화) 22:30 ~ 12.16.(수) 00:30 (2시간)",
      "title": "출산 관련 서비스 통합처리 신청(행복출산)",
      "topic_code": "0017",
      "topic_name": "출산 및 육아 지원",
      "type_code": "01",
      "type_sn": "01",
      "updated_at": "2024-04-30T00:00:00",
      "url": "https://plus.gov.kr/search/searchdtl?srvcId=17410000001&typeSn=01"
    }
  ],
  "language": "ko",
  "next_start": 10,
  "observed_at_ms": 1798473345579,
  "query": "출산",
  "start": 0,
  "subtopics": [
    {
      "code": "0086",
      "count": 2,
      "name": "임신 및 출산 지원",
      "parent_code": "0017"
    }
  ],
  "topics": [
    {
      "code": "0017",
      "count": 3,
      "name": "출산 및 육아 지원"
    }
  ],
  "total_count": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of administrative services matching the query across all pages. |
| `next_start` | Zero-based offset value to pass into the `start` parameter for the next page of results. |
| `items[].srvc_id` | Unique identifier for the administrative service, required when calling [gov-kr/service-detail](service-detail.md). |
| `items[].type_sn` | Service type serial number associated with the service ID. |
| `items[].title` | Official title of the civil service or application. |
| `items[].department` | Government ministry or department responsible for administering the service. |
| `items[].summary` | Text description of the service eligibility, purpose, and submission requirements. |
| `items[].mobile_apply` | Boolean flag indicating whether the application can be submitted via a mobile device. |
| `items[].suspended` | Boolean flag indicating if the service is temporarily offline, or null if no outage status is reported. |
| `items[].gov24_url` | Direct link to the service information and application page on Gov.kr. |

### Notes

- Search terms must be provided in Korean (e.g., 출산, 토지대장).
- Pagination uses zero-based offset `start` and page size `count` (default 10); use `next_start` from the response to fetch consecutive pages.
- Queries with no matching services return an empty `items` array with `total_count` set to 0.
- To retrieve comprehensive requirements, forms, and processing steps, pass `items[].srvc_id` and `items[].type_sn` into [gov-kr/service-detail](service-detail.md).
- Data comes from gov.kr benefit catalogue and and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-kr/service-search.json`](../../../catalog/models/gov-kr/service-search.json) · Store page: https://www.sandbase.ai/model/gov-kr/service-search
