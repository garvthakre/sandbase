# gov.kr benefit catalogue and Benefit Search API: pricing, parameters and code examples

`gov-kr/benefit-search` · data API · gov.kr benefit catalogue and · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-kr-benefit-catalogue-and.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-kr%2Fbenefit-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search South Korean public benefit programs by keyword, province, district, or category code to retrieve service IDs and basic application details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fbenefit-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fbenefit-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-kr/benefit-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-kr/benefit-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-kr/benefit-search", {});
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
	result, err := c.Run(ctx, "gov-kr/benefit-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-kr/benefit-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page index; pass the previous result's `next_page` to continue.  |
| `sort` | string |  | KO: Korean name order (default). RE: most recently registered first.  |
| `query` | string |  | Keyword matched against service names and summaries (Korean), e.g. 출산. Optional.  |
| `district` | string |  | District display name under `province`, e.g. 구로구. Requires `province`.  |
| `province` | string |  | Province/metropolitan city display name exactly as benefit_filters returns it, e.g. 서울특별시. Optional; omit for nationwide.  |
| `field_code` | string |  | Benefit field code from benefit_filters.fields (NB0301 생활안정 .. NB0310 농림축산어업; NB0307 임신·출산, NB0303 보육·교육, NB0308 보호·돌봄). ALL or omitted = every field. Pattern: ^(ALL\|NB03[0-9]{2})$.  |
| `situation_code` | string |  | Life-situation code from benefit_filters.situations, e.g. SC120002 임신 중이에요, SC120004 아기가 태어났어요. ALL or omitted = any. Pattern: ^(ALL\|SC1[0-9]{5})$.  |

## Details

This API searches and lists South Korean public benefit programs from the gov.kr catalogue. It supports filtering by Korean keyword, province, district, field category code, and life-situation code. Results include basic application details and service identifiers that can be used to retrieve full benefit records.

### Use cases

- Search for pregnancy and childbirth cash support programs available in a specific district.
- Filter local government benefits aimed at senior citizens using life-situation codes.
- Look up public benefits by keyword to locate their service sequence ID for full detail lookups.
- Browse catalogued social welfare benefits sorted by registration recency or Korean alphabetical order.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-kr/benefit-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `district` | string | No | District display name under `province`, e.g. 구로구. Requires `province`. |
| `field_code` | string | No | Benefit field code from benefit_filters.fields (NB0301 생활안정 .. NB0310 농림축산어업; NB0307 임신·출산, NB0303 보육·교육, NB0308 보호·돌봄). ALL or omitted = every field. Pattern: ^(ALL/NB03[0-9]{2})$. |
| `page` | number | No | 1-based page index; pass the previous result's `next_page` to continue. |
| `province` | string | No | Province/metropolitan city display name exactly as benefit_filters returns it, e.g. 서울특별시. Optional; omit for nationwide. |
| `query` | string | No | Keyword matched against service names and summaries (Korean), e.g. 출산. Optional. |
| `situation_code` | string | No | Life-situation code from benefit_filters.situations, e.g. SC120002 임신 중이에요, SC120004 아기가 태어났어요. ALL or omitted = any. Pattern: ^(ALL/SC1[0-9]{5})$. |
| `sort` | string | No | KO: Korean name order (default). RE: most recently registered first. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "KR",
  "field_code": null,
  "items": [
    {
      "application_method": "gov24_online",
      "application_method_code": "01",
      "application_period": "병원 진료 후 2개월 이내 신청",
      "external_site_url": null,
      "name": "0세아 의료비 지원",
      "summary": "0세아를 위해 의료비 본인부담금 지원(원외약제비 지원불가)",
      "svc_id": "316000000102",
      "svc_seq": "1000040",
      "url": "https://plus.gov.kr/portal/benefitV2/benefitTotalSrvcList/benefitSrvcDtl?svcSeq=1000040&bnefType=all&svcId=316000000102"
    }
  ],
  "language": "ko",
  "next_page": 2,
  "observed_at_ms": 1798473343453,
  "page": 1,
  "page_size": 10,
  "query": null,
  "region": null,
  "situation_code": null,
  "sort": "KO",
  "total_count": 11342,
  "total_pages": 1135
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].svc_seq` | Unique service sequence identifier used to retrieve full details for the benefit. |
| `items[].svc_id` | Administrative service identifier assigned to the benefit program. |
| `items[].name` | Official Korean name of the public benefit program. |
| `items[].summary` | Short Korean description of the benefit coverage and eligibility terms. |
| `items[].application_method` | Submission channel for the application, such as online via gov24 or offline. |
| `items[].application_period` | Text describing when eligible applicants must submit their application. |
| `items[].url` | Direct link to the benefit's official informational web page on plus.gov.kr. |
| `next_page` | Page index for the subsequent set of records, or null if no further results exist. |
| `total_count` | Total number of benefit programs matching the specified filter criteria. |

### Notes

- Valid values for `province`, `district`, `field_code`, and `situation_code` can be retrieved from [gov-kr/benefit-filters](benefit-filters.md).
- The page size is fixed by the server at 10 items per page; advance through results by passing the `next_page` value to the `page` parameter.
- Use the `svc_seq` field from any returned item with [gov-kr/benefit-detail](benefit-detail.md) to retrieve the complete program requirements and application instructions.
- The `district` parameter requires a matching `province` name to be provided in the request.
- Data comes from gov.kr benefit catalogue and and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-kr/benefit-search.json`](../../../catalog/models/gov-kr/benefit-search.json) · Store page: https://www.sandbase.ai/model/gov-kr/benefit-search
