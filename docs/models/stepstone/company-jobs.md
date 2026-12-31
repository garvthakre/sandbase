# StepStone Company Job Listings API: pricing, parameters and code examples

`stepstone/company-jobs` · data API · StepStone · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/stepstone.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stepstone%2Fcompany-jobs#inspect)

**Price:** $0.0075 per run in this example (actual price may vary) · **Modes:** sync

List active job postings for a specific company on StepStone using a company URL, slug, or ID. Returns up to 25 job listings per page with job titles, locations, summaries, and dates.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.0075 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0075)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stepstone%2Fcompany-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stepstone%2Fcompany-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stepstone/company-jobs", "company": "https://www.stepstone.de/cmp/de/HAPEKO-Deutschland-GmbH-22545/jobs.html"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stepstone/company-jobs', {'company': 'https://www.stepstone.de/cmp/de/HAPEKO-Deutschland-GmbH-22545/jobs.html'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stepstone/company-jobs", {
  "company": "https://www.stepstone.de/cmp/de/HAPEKO-Deutschland-GmbH-22545/jobs.html"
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
	result, err := c.Run(ctx, "stepstone/company-jobs", sandbase.Params{
		"company": "https://www.stepstone.de/cmp/de/HAPEKO-Deutschland-GmbH-22545/jobs.html",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stepstone/company-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `domain` | string |  | Which site a bare number or short name belongs to: stepstone.de (default) or stepstone.at. A link already says it.  |
| `company` | string | yes | The company page link, the company_url from search or job_detail, or its short name with the number, such as lekker-energie-gmbh-19266.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token.  |

## Details

This endpoint returns current job vacancies listed by an employer on StepStone. Users provide a company profile link, slug, or identifier, along with an optional domain. Responses provide up to 25 job postings per page alongside pagination tokens.

### Use cases

- Monitor open positions and recruitment activity for target competitors.
- Track hiring surges across specific employer locations and roles.
- Aggregate job opening summaries from individual corporate hiring pages.
- Collect direct links to StepStone job application postings for an employer.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stepstone/company-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "https://www.stepstone.de/cmp/de/HAPEKO-Deutschland-GmbH-22545/jobs.html"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | Yes | The company page link, the company_url from search or job_detail, or its short name with the number, such as lekker-energie-gmbh-19266. |
| `domain` | string | No | Which site a bare number or short name belongs to: stepstone.de (default) or stepstone.at. A link already says it. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "company_jobs",
  "count": 25,
  "next_page_token": "pt1.8yVZi3jq6sn14OLs0MyTvsLNnWNEOKqR1wMAoB6fyHdbSpxdtiPhzKs7L5mYZaZOvhGlQlEY3q8Hp6oyOLBUm-_4pG0MrE3GAY8-Qh0D6lTlRszF6KcFFeCALy3fMsgjMj0AWqHaO_V6ugPuBRTuxq0HN...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "stepstone",
  "results": [
    {
      "company_id": "22545",
      "company_logo_url": "https://www.stepstone.de/upload_DE/logo/F/logoHAPEKO-Hanseatisches-Personalkontor-GmbH-22545DE-2207151306.gif",
      "company_name": "HAPEKO Deutschland GmbH",
      "company_slug": "hapeko-deutschland-gmbh-22545",
      "company_url": "https://www.stepstone.de/cmp/de/hapeko-deutschland-gmbh-22545/jobs",
      "domain": "stepstone.de",
      "expires_at": "2027-01-22T09:33:22+00:00",
      "id": "14932522",
      "is_sponsored": false,
      "is_top_job": false,
      "labels": [
        "Anschreiben nicht erforderlich"
      ],
      "location": "Mannheim",
      "platform": "stepstone",
      "posted_at": "2026-12-23T09:33:22+00:00",
      "text": "Der Mandant ist ein spezialisiertes Unternehmen für industrielle Rohrleitungs- und Metallverarbeitung im Raum Mannheim. Gesucht wird ein Anlagenmechaniker (m...",
      "title": "Anlagenmechaniker (m/w/d)",
      "total_count": 258,
      "url": "https://www.stepstone.de/stellenangebote--Anlagenmechaniker-m-w-d-Mannheim-HAPEKO-Deutschland-GmbH--14932522-inline.html?cs=true&rltr=1_1_25_crl_m_1_0_0_0_0_0"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of job listings returned in the current response page. |
| `next_page_token` | Token used as page_token in the next request to retrieve subsequent results. |
| `pagination.has_more` | Boolean indicating whether additional pages of job listings exist. |
| `results[].id` | Unique StepStone identifier for the job posting. |
| `results[].title` | Job title of the vacancy. |
| `results[].location` | Geographic work locations specified for the position. |
| `results[].posted_at` | Timestamp indicating when the job was posted. |
| `results[].expires_at` | Timestamp indicating when the job listing will expire. |
| `results[].text` | Short summary text describing the job position. |
| `results[].total_count` | Total count of active job listings associated with the company. |

### Notes

- The company parameter accepts full StepStone company URLs, slugs, or short names containing the numeric company ID.
- The domain parameter defaults to stepstone.de, but can be set to stepstone.at when specifying bare IDs or slugs.
- Pagination yields up to 25 results per call; pass next_page_token into page_token to fetch following pages until next_page_token is missing.

### Pricing

$0.0075 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stepstone/company-jobs.json`](../../../catalog/models/stepstone/company-jobs.json) · Store page: https://www.sandbase.ai/model/stepstone/company-jobs
