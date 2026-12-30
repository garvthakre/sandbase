# Gupy Brazil job boards Search Jobs API: pricing, parameters and code examples

`gupy/search-jobs` · data API · Gupy Brazil job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gupy-brazil-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gupy%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To discover open jobs across Gupy Brazil by keyword, workplace mode (remote, hybrid, on-site), or Brazilian state, and obtain employer subdomains and job URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gupy%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gupy%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gupy/search-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gupy/search-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gupy/search-jobs", {});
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
	result, err := c.Run(ctx, "gupy/search-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gupy/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of jobs to return per request (1 to 50, default 20).  |
| `query` | string |  | Job title or keyword to search (e.g. engenheiro, desenvolvedor, vendas). Omit to browse latest openings.  |
| `state` | string |  | Brazilian state name (e.g. São Paulo, Rio de Janeiro, Minas Gerais).  |
| `offset` | number |  | Pagination offset (0 to 10000, default 0).  |
| `workplace_type` | string |  | Filter by workplace arrangement: remote, hybrid, or on-site.  |

## Details

This API searches active job postings listed across Brazilian employers on the Gupy job portal. It accepts optional filters for job title keywords, workplace arrangement, Brazilian state, and pagination parameters. Responses return an array of matching vacancies with company metadata, job URLs, and location details.

### Use cases

- Monitor newly published remote job opportunities across Brazil by filtering for the remote workplace type.
- Aggregate hiring activity and vacancy volume across specific Brazilian states such as São Paulo or Rio de Janeiro.
- Search for specific technical or operational roles across multiple employers using keyword queries.
- Discover company Gupy subdomains and job identifiers to feed into downstream vacancy tracking workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gupy/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Number of jobs to return per request (1 to 50, default 20). |
| `offset` | number | No | Pagination offset (0 to 10000, default 0). |
| `query` | string | No | Job title or keyword to search (e.g. engenheiro, desenvolvedor, vendas). Omit to browse latest openings. |
| `state` | string | No | Brazilian state name (e.g. São Paulo, Rio de Janeiro, Minas Gerais). |
| `workplace_type` | string | No | Filter by workplace arrangement: remote, hybrid, or on-site. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "jobs": [
    {
      "application_deadline": "2027-02-26T00:00:00.000Z",
      "city": "São Paulo",
      "company_logo_url": "https://attachments.gupy.io/production/companies/68123/career/164080/images/2023-07-20_22-47_companyLogoUrl.png",
      "company_name": "McDonald's Restaurante - Arcos Dorados",
      "company_subdomain": "restaurantemc",
      "description": "#A gente vai amar muito se você...&nbsp;😍🍟Responsabilidades e atribuiçõesComo será o seu dia a dia (spoiler: gerar muitos sorrisos faz parte do pacote)!A gen...",
      "disabilities": true,
      "id": 13076352,
      "job_type": "vacancy_type_effective",
      "job_url": "https://restaurantemc.gupy.io/job/eyJqb2JJZCI6MTMwNzYzNTIsInNvdXJjZSI6Imd1cHlfcG9ydGFsIn0=?jobBoardSource=gupy_portal",
      "name": "ATENDENTE DE RESTAURANTE II ( VILA SANTA CATARINA - SAO PAULO/SP)",
      "published_at": "2026-12-28T02:30:11.803Z",
      "state": "São Paulo",
      "workplace_type": "on-site"
    }
  ],
  "limit": 20,
  "next_offset": 20,
  "observed_at_ms": 1798436996595,
  "offset": 0,
  "query": null,
  "source": "gupy.io",
  "source_url": "https://portal.gupy.io/api/job-search/jobs?limit=20&offset=0",
  "state": null,
  "total": 100,
  "workplace_type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `jobs[].id` | Unique integer identifier for the job posting on Gupy. |
| `jobs[].name` | Title of the job position as specified by the employer. |
| `jobs[].company_name` | Display name of the hiring organization. |
| `jobs[].company_subdomain` | Subdomain used to host the employer's Gupy career portal. |
| `jobs[].job_url` | Direct URL to view and apply for the job posting on the company portal. |
| `jobs[].workplace_type` | Work arrangement category, such as on-site, hybrid, or remote. |
| `jobs[].city` | City where the job position is located. |
| `jobs[].state` | Brazilian state where the job position is based. |
| `jobs[].published_at` | Publication timestamp in ISO 8601 format. |
| `next_offset` | Offset value to pass in subsequent requests to fetch the next page of results. |

### Notes

- Pagination is controlled using `limit` (between 1 and 50, defaulting to 20) and `offset` (between 0 and 10000).
- The `workplace_type` filter strictly accepts `remote`, `hybrid`, or `on-site`.
- Use the returned `jobs[].id` with [gupy/job](job.md) to retrieve full job descriptions and application criteria, or use `company_subdomain` with [gupy/company-jobs](company-jobs.md) to inspect all openings from a specific employer.
- Data comes from Gupy Brazil job boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gupy/search-jobs.json`](../../../catalog/models/gupy/search-jobs.json) · Store page: https://www.sandbase.ai/model/gupy/search-jobs
