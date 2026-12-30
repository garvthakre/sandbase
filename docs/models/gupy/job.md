# Gupy Brazil job boards Job API: pricing, parameters and code examples

`gupy/job` · data API · Gupy Brazil job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gupy-brazil-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gupy%2Fjob#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read the complete job description, requirements, hiring stages, and deadlines for a specific Gupy posting obtained from search_jobs or company_jobs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gupy%2Fjob#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gupy%2Fjob#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gupy/job", "company": "restaurantemc", "job_id": "13076352"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gupy/job', {'company': 'restaurantemc', 'job_id': '13076352'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gupy/job", {
  "company": "restaurantemc",
  "job_id": "13076352"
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
	result, err := c.Run(ctx, "gupy/job", sandbase.Params{
		"company": "restaurantemc",
		"job_id": "13076352",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gupy/job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted Gupy job URL: https://<company>.gupy.io/jobs/<id> or https://<company>.gupy.io/job/<base64_hash>. Pattern: ^https?://.  |
| `job_id` | string |  | Numeric Gupy job posting id (e.g. 4975382). Required with company when url is omitted. Pattern: ^[0-9]{1,15}$.  |
| `company` | string |  | The employer's Gupy subdomain (e.g. qualitydigital). Required with job_id when url is omitted. Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`.  |

## Details

This API returns the full details of an individual Gupy job listing, including the rich HTML job description, prerequisites, responsibilities, hiring pipeline steps, and employer metadata. It requires either a direct Gupy job URL or both the company subdomain and the numeric job ID.

### Use cases

- Load complete job descriptions and prerequisite lists for postings found via search APIs.
- Map recruitment pipeline stages and interview step types into an applicant tracking system.
- Track application deadlines, expiration dates, and vacancy publication statuses.
- Verify location details, remote or on-site workplace models, and accessibility status for vacancies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gupy/job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "restaurantemc", "job_id": "13076352"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | No | The employer's Gupy subdomain (e.g. qualitydigital). Required with job_id when url is omitted. Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`. |
| `job_id` | string | No | Numeric Gupy job posting id (e.g. 4975382). Required with company when url is omitted. Pattern: ^[0-9]{1,15}$. |
| `url` | string | No | A pasted Gupy job URL: https://<company>.gupy.io/jobs/<id> or https://<company>.gupy.io/job/<base64_hash>. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "city": "São Paulo",
  "code": "68123-13076352",
  "company": "mcdonalds",
  "company_id": 68123,
  "company_logo_url": "https://attachments.gupy.io/production/companies/68123/career/164080/images/2023-07-20_22-47_companyLogoUrl.png",
  "company_name": "McDonald's Restaurante - Arcos Dorados",
  "country": "Brasil",
  "description_html": "<p><strong style=\"color: black;\">#A gente vai amar muito se você...&nbsp;😍</strong></p><p><br></p><p>🍟</p>",
  "disabilities": true,
  "expires_at": "2027-01-27",
  "id": 13076352,
  "job_type": "vacancy_type_effective",
  "job_url": "https://mcdonalds.gupy.io/jobs/13076352",
  "name": "ATENDENTE DE RESTAURANTE II ( VILA SANTA CATARINA - SAO PAULO/SP)",
  "observed_at_ms": 1798442219434,
  "prerequisites_html": "<p><strong style=\"color: black;\">Ingrediente que não pode faltar&nbsp;🍔</strong></p><ul><li>Ensino médio cursando ou completo.</li></ul><p><span style=\"lette...",
  "published_at": "2026-12-28T02:30:11.803Z",
  "quick_apply": false,
  "register_end_date": "2027-02-26",
  "relevant_experiences_html": "<p><strong style=\"color: black;\">Benefícios que deixam tudo ainda mais gostoso&nbsp;😋</strong></p><p><br></p><ul><li>Assistência Médica</li><li>Assistência O...",
  "responsibilities_html": "<p><strong style=\"color: black;\">Como será o seu dia a dia</strong></p><p><strong style=\"color: black;\"> (spoiler: gerar muitos sorrisos faz parte do pacote)...",
  "skills": [],
  "source": "gupy.io",
  "source_url": "https://restaurantemc.gupy.io/jobs/13076352",
  "state": "São Paulo",
  "state_code": "SP",
  "status": "published",
  "steps": [
    {
      "category": "registration",
      "name": "Cadastro",
      "order": 0,
      "type": "register"
    }
  ],
  "workplace_type": "on-site"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the job posting. |
| `name` | Title of the job listing. |
| `company_name` | Display name of the hiring organization. |
| `description_html` | Full overview and introduction of the job role formatted as an HTML string. |
| `prerequisites_html` | Candidate requirements and qualifications formatted as an HTML string. |
| `responsibilities_html` | Detailed daily duties and expectations formatted as an HTML string. |
| `workplace_type` | Workplace model for the role, such as on-site or remote. |
| `register_end_date` | Final date for candidate applications formatted as YYYY-MM-DD. |
| `steps[]` | Array of sequential stages in the recruitment and hiring process. |
| `steps[].category` | Functional category classification of the hiring step, such as registration or interview. |

### Notes

- Requests must provide either the 'url' parameter or both 'company' and 'job_id'.
- The 'url' parameter supports both standard ID URLs (e.g. /jobs/<id>) and base64 hash URLs (e.g. /job/<hash>).
- Job identifiers and employer subdomains can be retrieved using [gupy/search-jobs](search-jobs.md) or [gupy/company-jobs](company-jobs.md).
- Rich text sections such as 'description_html', 'prerequisites_html', and 'responsibilities_html' contain raw HTML formatting.
- Data comes from Gupy Brazil job boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gupy/job.json`](../../../catalog/models/gupy/job.json) · Store page: https://www.sandbase.ai/model/gupy/job
