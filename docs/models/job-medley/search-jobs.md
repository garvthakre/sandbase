# JobMedley Japan Job Postings API: pricing, parameters and code examples

`job-medley/search-jobs` · data API · JobMedley Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jobmedley-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=job-medley%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding open healthcare or medical job postings in Japan by occupation, prefecture, or keyword, returning job IDs, titles, salaries, requirements, addresses, and pagination continuation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=job-medley%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=job-medley%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "job-medley/search-jobs", "occupation": "ans"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('job-medley/search-jobs', {'occupation': 'ans'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("job-medley/search-jobs", {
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
	result, err := c.Run(ctx, "job-medley/search-jobs", sandbase.Params{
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

Same call via the path form: `POST /v1/api/job-medley/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page number (default 1, 30 jobs per page).  |
| `limit` | number |  | Maximum jobs to return from the page (default 20, max 30).  |
| `query` | string |  | Optional free-text keyword filter (e.g. '訪問', 'クリニック', '夜勤なし').  |
| `occupation` | string | yes | Occupation slug from list_occupations (e.g. 'ans' for nurses, 'dr' for doctors, 'apo' for pharmacists, 'dh' for dental hygienists, 'hh' for care workers).  |
| `prefecture_id` | number |  | Optional JIS prefecture code 1-47 (e.g. 1=Hokkaido, 13=Tokyo, 14=Kanagawa, 23=Aichi, 27=Osaka, 40=Fukuoka).  |

## Details

This API searches healthcare and medical job postings across Japan on JobMedley. It requires an occupation slug and accepts optional filters for Japanese prefecture ID, text search keywords, and pagination parameters. Responses include job identifiers, titles, salary descriptions, qualification requirements, facility addresses, and pagination controls.

### Use cases

- Find open registered nursing or care worker positions within a target Japanese prefecture.
- Track healthcare job listing volumes and average salary bands by medical specialization.
- Filter job postings with specific keywords such as clinic work, visit-based nursing, or no night shifts.
- Retrieve job IDs to fetch comprehensive posting details in follow-up queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/job-medley/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"occupation": "ans"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum jobs to return from the page (default 20, max 30). |
| `occupation` | string | Yes | Occupation slug from list_occupations (e.g. 'ans' for nurses, 'dr' for doctors, 'apo' for pharmacists, 'dh' for dental hygienists, 'hh' for care workers). |
| `page` | number | No | Result page number (default 1, 30 jobs per page). |
| `prefecture_id` | number | No | Optional JIS prefecture code 1-47 (e.g. 1=Hokkaido, 13=Tokyo, 14=Kanagawa, 23=Aichi, 27=Osaka, 40=Fukuoka). |
| `query` | string | No | Optional free-text keyword filter (e.g. '訪問', 'クリニック', '夜勤なし'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "next_page": 2
  },
  "has_next_page": true,
  "items": [
    {
      "address": "東京都足立区千住仲町24-4 京成本線 千住大橋駅から徒歩で8分 東京メトロ日比谷線 北千住駅から徒歩で7分 東京メトロ千代田線 北千住駅から徒歩で7分",
      "image_url": "https://cdn.job-medley.com/customers/image_files/converted_v1-e069333d-5ac6-4cd5-8cdc-97a4d080cdb3.jpg",
      "job_description": "・訪問看護業務 ・地域連携活動（顔出しコミュニケーション等） 【1日の流れ】 08:30 出勤・朝礼・掃除 09:00 訪問 11:30 顔出しコミュニケーション 12:30 お昼休み 13:30 訪問 17:00 申し送り・記録 17:30 退勤 ※従事すべき業務の変更：雇用主の定める業務全般 ※就業場所の変更...",
      "job_id": "546729",
      "requirements": "正看護師資格をお持ちの方 臨床経験2年以上 ※入職時点で2年を満たしていればご応募いただけます ※訪問未経験大歓迎",
      "salary": "契約職員 月給 450,000円 〜 700,000円",
      "summary": "【2年目正社員登用99％】月給45万円～｜土日or日月休み選択可◎｜選べるプリセプター制度×手厚い研修で未経験・ブランクも安心！【LE 在宅・施設 訪問看護リハビリステーション 北千住】",
      "title": "LE 在宅・施設 訪問看護リハビリステーション 北千住の正看護師求人",
      "url": "https://job-medley.com/ans/546729/"
    }
  ],
  "occupation": "ans",
  "page": 1,
  "prefecture_id": null,
  "query": null,
  "returned": 20,
  "total_count": 49002,
  "url": "https://job-medley.com/ans/search/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next_page` | Boolean flag indicating whether additional pages of results are available. |
| `continuation.next_page` | The page number to pass in subsequent requests to retrieve the next set of listings. |
| `items[].job_id` | The unique numerical identifier for the job posting on JobMedley. |
| `items[].title` | The full headline title of the job listing, including role and facility name. |
| `items[].salary` | Text describing employment type, pay frequency, and wage range in Japanese yen. |
| `items[].requirements` | Required certifications, licenses, and clinical experience levels for applicants. |
| `items[].address` | Physical location of the workplace, typically including nearby transit lines and walking distances. |
| `items[].url` | Canonical web URL of the job posting on JobMedley. |
| `total_count` | Total number of job listings matching the search criteria across all pages. |
| `returned` | Count of job listings returned in the current response page. |

### Notes

- Occupation slugs such as 'ans' or 'dr' can be discovered using [job-medley/list-occupations](list-occupations.md).
- Prefecture IDs follow standard JIS codes from 1 (Hokkaido) to 47 (Okinawa).
- Pagination returns up to 30 items per page; the `limit` parameter allows downscaling with a default of 20.
- Detailed descriptions and requirements for individual items can be fetched by ID using [job-medley/get-job](get-job.md).
- Data comes from JobMedley Japan and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/job-medley/search-jobs.json`](../../../catalog/models/job-medley/search-jobs.json) · Store page: https://www.sandbase.ai/model/job-medley/search-jobs
