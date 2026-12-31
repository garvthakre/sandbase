# JobMedley Japan Job Details API: pricing, parameters and code examples

`job-medley/get-job` · data API · JobMedley Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jobmedley-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=job-medley%2Fget-job#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading complete compensation, schedule, requirements, facility link, and description for a specific JobMedley job posting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=job-medley%2Fget-job#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=job-medley%2Fget-job#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "job-medley/get-job", "job_id": "546729", "occupation": "ans"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('job-medley/get-job', {'job_id': '546729', 'occupation': 'ans'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("job-medley/get-job", {
  "job_id": "546729",
  "occupation": "ans"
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
	result, err := c.Run(ctx, "job-medley/get-job", sandbase.Params{
		"job_id": "546729",
		"occupation": "ans",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/job-medley/get-job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full JobMedley job URL (e.g. 'https://job-medley.com/ans/634181/').  |
| `job_id` | string |  | Numeric job posting ID when not providing url (e.g. '634181').  |
| `occupation` | string |  | Occupation slug when not providing url (e.g. 'ans').  |

## Details

This API retrieves detailed information for a specific JobMedley Japan job posting, including salary bounds, work hours, licensing requirements, duties, location, and facility IDs. Requests require either a full JobMedley listing URL or an occupation slug paired with a numeric job ID.

### Use cases

- Extracting structured compensation ranges and benefit packages for Japanese healthcare and nursing positions.
- Auditing required licenses and certifications across medical, nursing, and welfare job listings.
- Connecting job postings to corresponding facility profiles using the returned facility ID.
- Ingesting complete job descriptions, working hours, and holiday policies into internal recruiting databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/job-medley/get-job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_id": "546729", "occupation": "ans"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_id` | string | No | Numeric job posting ID when not providing url (e.g. '634181'). |
| `occupation` | string | No | Occupation slug when not providing url (e.g. 'ans'). |
| `url` | string | No | Full JobMedley job URL (e.g. 'https://job-medley.com/ans/634181/'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "benefits": "社会保険完備 ボーナス・賞与あり 交通費支給 退職金あり 住宅手当 年収600万円以上可能 年収500万円以上可能 日・祝日給与UP 引越し手当 スマホ・タブレット貸与あり 電動アシスト自転車・バイク・車貸与 ハラスメント相談窓口あり 各種社会保険完備 引越し準備金（当社規定） 住宅手当（当社規定） 電動アシスト...",
  "corporation_id": "35",
  "corporation_name": "LE.O.VE株式会社",
  "date_posted": "2026-12-16T14:36:06+09:00",
  "description": "東京都足立区 / 千住大橋駅\n【2年目正社員登用99％】月給45万円～｜土日or日月休み選択可◎｜選べるプリセプター制度×手厚い研修で未経験・ブランクも安心！【LE 在宅・施設 訪問看護リハビリステーション 北千住】\n------------------------------------------------...",
  "direct_apply": true,
  "employment_type": "CONTRACTOR",
  "facility_id": "261781",
  "facility_url": "https://job-medley.com/facility/261781/",
  "features": [
    "訪問看護ステーション"
  ],
  "hiring_organization": "LE 在宅・施設 訪問看護リハビリステーション 北千住",
  "holidays": "4週8休以上 土日祝休み 育児支援あり 年間休日120日以上 長期休暇あり 年末年始休暇あり 完全週休2日 ★土日休みor日月休み どちらかを選べます！ 年間122日は確保！！【最大127日以上の休日実績あり】 ※年間休日117日＋有給休暇（初年度10日） ※義務化された有休5日の取得を会社が徹底管理！ ※祝日は...",
  "image_url": "https://cdn.job-medley.com/customers/image_files/converted_v1-e069333d-5ac6-4cd5-8cdc-97a4d080cdb3.jpg",
  "incentive_compensation": "ボーナス・賞与あり",
  "industry": "医療、介護、保育",
  "job_id": "546729",
  "locality": "足立区",
  "occupation": "ans",
  "postal_code": "1200036",
  "prefecture": "東京都",
  "qualifications": "看護師 准看護師 自動車運転免許",
  "responsibilities": "・訪問看護業務 ・地域連携活動（顔出しコミュニケーション等） 【1日の流れ】 08:30 出勤・朝礼・掃除 09:00 訪問 11:30 顔出しコミュニケーション 12:30 お昼休み 13:30 訪問 17:00 申し送り・記録 17:30 退勤 ※従事すべき業務の変更：雇用主の定める業務全般 ※就業場所の変更...",
  "salary_currency": "JPY",
  "salary_max": 700000,
  "salary_min": 450000,
  "salary_text": "【契約職員】 月給 450,000円 〜 700,000円",
  "salary_unit": "MONTH",
  "street_address": "千住仲町24-4",
  "title": "看護師/准看護師（在宅療養支援・健康管理）",
  "url": "https://job-medley.com/ans/546729/",
  "work_hours": "8:30～17:30（休憩60分）"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `salary_min` | Minimum salary amount expressed as an integer. |
| `salary_max` | Maximum salary amount expressed as an integer. |
| `salary_unit` | Pay frequency associated with the salary figures, such as 'MONTH'. |
| `facility_id` | Identifier string for the specific hiring facility. |
| `date_posted` | Publication timestamp in ISO 8601 format with timezone offset. |
| `employment_type` | Classification of the position, such as 'CONTRACTOR'. |
| `qualifications` | Text string listing required licenses, certifications, and candidate prerequisites. |
| `features[]` | Array of tags describing facility attributes, specialties, or position perks. |

### Notes

- You must provide either 'url' or both 'job_id' and 'occupation' in the request body.
- Job postings whose recruitment is actively paused (募集を休止中) return a not_found response.
- You can find job IDs using [job-medley/search-jobs](search-jobs.md) or fetch organization details for 'facility_id' via [job-medley/get-facility](get-facility.md).
- Data comes from JobMedley Japan and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/job-medley/get-job.json`](../../../catalog/models/job-medley/get-job.json) · Store page: https://www.sandbase.ai/model/job-medley/get-job
