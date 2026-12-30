# Gupy Brazil job boards Company Jobs API: pricing, parameters and code examples

`gupy/company-jobs` · data API · Gupy Brazil job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gupy-brazil-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gupy%2Fcompany-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To enumerate open positions at a known Gupy employer subdomain, optionally filtered by keyword, workplace mode, city, state (name or 2-letter UF), or job type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gupy%2Fcompany-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gupy%2Fcompany-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gupy/company-jobs", "company": "qualitydigital"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gupy/company-jobs', {'company': 'qualitydigital'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gupy/company-jobs", {
  "company": "qualitydigital"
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
	result, err := c.Run(ctx, "gupy/company-jobs", sandbase.Params{
		"company": "qualitydigital",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gupy/company-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted employer career page URL: https://<company>.gupy.io/. Exactly one of company or url. Pattern: ^https?://.  |
| `city` | string |  | Case-insensitive city substring filter.  |
| `page` | number |  | 1-based page number (1 to 1000, default 1).  |
| `query` | string |  | Case-insensitive substring filter over title, department, city, and state.  |
| `state` | string |  | Filter by Brazilian state name (e.g. São Paulo) or 2-letter code (e.g. SP).  |
| `company` | string |  | The employer's Gupy subdomain (e.g. qualitydigital, assai). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`.  |
| `job_type` | string |  | Filter by Gupy vacancy type substring (e.g. effective, talent_pool, internship, apprentice).  |
| `per_page` | number |  | Number of jobs per page (1 to 100, default 25).  |
| `workplace_type` | string |  | Filter by workplace arrangement: remote, hybrid, or on-site.  |

## Details

This API lists and filters active job openings from a specific employer's Gupy career portal. Requests require either the employer's Gupy subdomain identifier or their full career page URL, with optional filters for location, job type, and keywords.

### Use cases

- Monitor newly published job openings for a specific company over time.
- Filter vacancies at a target employer by workplace arrangement such as remote or hybrid.
- Extract open roles in a specific Brazilian city or state for targeted hiring analysis.
- Collect job IDs from an employer board to retrieve full descriptions using the [gupy/job](job.md) endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gupy/company-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "qualitydigital"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | Case-insensitive city substring filter. |
| `company` | string | No | The employer's Gupy subdomain (e.g. qualitydigital, assai). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`. |
| `job_type` | string | No | Filter by Gupy vacancy type substring (e.g. effective, talent_pool, internship, apprentice). |
| `page` | number | No | 1-based page number (1 to 1000, default 1). |
| `per_page` | number | No | Number of jobs per page (1 to 100, default 25). |
| `query` | string | No | Case-insensitive substring filter over title, department, city, and state. |
| `state` | string | No | Filter by Brazilian state name (e.g. São Paulo) or 2-letter code (e.g. SP). |
| `url` | string | No | A pasted employer career page URL: https://<company>.gupy.io/. Exactly one of company or url. Pattern: ^https?://. |
| `workplace_type` | string | No | Filter by workplace arrangement: remote, hybrid, or on-site. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company": "qualitydigital",
  "company_name": "Quality Digital",
  "company_url": "https://qualitydigital.gupy.io/",
  "jobs": [
    {
      "city": "Guarulhos",
      "country": "Brasil",
      "department": "INFRAESTRUTURA",
      "id": 12739397,
      "job_type": "vacancy_type_effective",
      "job_url": "https://qualitydigital.gupy.io/jobs/12739397",
      "quick_apply": false,
      "state": "São Paulo",
      "state_code": "SP",
      "title": "12739397 - Técnico de Suporte e Cabeamento Pleno",
      "workplace_type": "on-site"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798442211517,
  "page": 1,
  "per_page": 25,
  "source": "gupy.io",
  "source_url": "https://qualitydigital.gupy.io/",
  "total_company_jobs": 48,
  "total_matching": 48
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company` | The subdomain identifier of the employer on Gupy. |
| `company_name` | The display name of the employer. |
| `total_matching` | The total number of job postings matching the applied search and filter criteria. |
| `total_company_jobs` | The total count of all active job postings hosted on the company's Gupy board. |
| `next_page` | The page index to request for the next set of results, or null if no further pages exist. |
| `jobs[].id` | Unique integer identifier for the job vacancy. |
| `jobs[].title` | The title of the job listing as published by the employer. |
| `jobs[].workplace_type` | The work location model for the position, such as on-site, remote, or hybrid. |
| `jobs[].state_code` | The two-letter Brazilian state abbreviation (UF) where the job is located. |
| `jobs[].job_url` | The direct web URL to the job listing page on Gupy. |

### Notes

- You must provide exactly one target identifier: either the company subdomain or the full URL.
- Pagination uses 1-based indexing via the page parameter (1 to 1000) and limits per_page to a maximum of 100 items.
- Use the state parameter with either the full state name or the 2-letter state code (UF) to restrict geographic results.
- To retrieve comprehensive details for any returned vacancy ID, call [gupy/job](job.md).
- Data comes from Gupy Brazil job boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gupy/company-jobs.json`](../../../catalog/models/gupy/company-jobs.json) · Store page: https://www.sandbase.ai/model/gupy/company-jobs
