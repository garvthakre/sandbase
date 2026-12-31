# JobMedley Japan Facility Profile API: pricing, parameters and code examples

`job-medley/get-facility` · data API · JobMedley Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jobmedley-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=job-medley%2Fget-facility#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting a hospital, clinic, pharmacy, or care facility's profile and all open roles it is currently recruiting for.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=job-medley%2Fget-facility#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=job-medley%2Fget-facility#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "job-medley/get-facility", "facility_id": "282619"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('job-medley/get-facility', {'facility_id': '282619'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("job-medley/get-facility", {
  "facility_id": "282619"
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
	result, err := c.Run(ctx, "job-medley/get-facility", sandbase.Params{
		"facility_id": "282619",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/job-medley/get-facility` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full JobMedley facility URL (e.g. 'https://job-medley.com/facility/282619/').  |
| `facility_id` | string |  | Numeric facility ID when not providing url (e.g. '282619').  |

## Details

The JobMedley Japan Get Facility API returns profile details and active job listings for a healthcare or medical facility on JobMedley. It requires either a numeric facility ID or a full JobMedley facility URL as input. The response includes organizational data, facility address, operating hours, and a list of currently open roles.

### Use cases

- Verify the operating hours, address, and legal corporation behind a clinic or hospital.
- Monitor active healthcare recruitment vacancies at a specific medical facility.
- Enrich internal provider directories with establishment dates and clinic service specialties.
- Extract job IDs to inspect individual position details via the [job-medley/get-job](get-job.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/job-medley/get-facility" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facility_id": "282619"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facility_id` | string | No | Numeric facility ID when not providing url (e.g. '282619'). |
| `url` | string | No | Full JobMedley facility URL (e.g. 'https://job-medley.com/facility/282619/'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "愛知県 名古屋市中村区 椿町6-9 エスカ地下街 JR中央本線(名古屋～塩尻) 名古屋駅から徒歩で3分 JR東海道本線(浜松～岐阜) 名古屋駅から徒歩で3分 JR関西本線(名古屋～亀山) 名古屋駅から徒歩で3分",
  "closed_days": "年末年始・エスカ地下街休業日",
  "corporation_id": "107052",
  "corporation_name": "医療法人山陽会",
  "corporation_url": "https://job-medley.com/corporation/107052/",
  "established": "2021年4月1日",
  "facility_id": "282619",
  "name": "ひだまりこころクリニック 名駅エスカ院",
  "open_job_count": 7,
  "open_jobs": [
    {
      "job_id": "634181",
      "occupation": "ans",
      "title": "正看護師(看護師/准看護師) (正職員)",
      "url": "https://job-medley.com/ans/634181/"
    }
  ],
  "opening_hours": "【平日】9:30～13：30 / 14：30～18:30 【土日】9:00～13:00 / 14:00～18:00 【祝日】9:00～13:00 ※土日が祝日の場合は、土日の診療時間に準ずる",
  "service_type": "診療所 心療内科、精神科",
  "url": "https://job-medley.com/facility/282619/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility_id` | The unique numeric identifier for the facility on JobMedley as a string. |
| `name` | The official name of the clinic, hospital, or care facility. |
| `corporation_name` | The name of the operating medical corporation or legal entity managing the facility. |
| `address` | The complete street address and nearest train transit access directions for the facility. |
| `service_type` | The medical specialties and category classification of the facility, such as outpatient clinic or psychiatric care. |
| `opening_hours` | Operating and consultation schedules segmented by weekdays, weekends, or holidays. |
| `open_job_count` | The total number of active recruitment listings currently available for this facility. |
| `open_jobs[].job_id` | The numeric identifier for an open job posting at the facility. |
| `open_jobs[].occupation` | The short code representing the occupational category, such as 'ans' for nurse or 'mc' for medical clerk. |
| `open_jobs[].title` | The recruitment listing title including role specialization and employment type. |

### Notes

- You must provide either `facility_id` (e.g., '282619') or `url` (e.g., 'https://job-medley.com/facility/282619/') in the request.
- To look up jobs across multiple facilities or regions, use [job-medley/search-jobs](search-jobs.md).
- Individual job postings retrieved in `open_jobs[].job_id` can be queried in full detail using [job-medley/get-job](get-job.md).
- Data comes from JobMedley Japan and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/job-medley/get-facility.json`](../../../catalog/models/job-medley/get-facility.json) · Store page: https://www.sandbase.ai/model/job-medley/get-facility
