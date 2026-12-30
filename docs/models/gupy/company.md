# Gupy Brazil job boards Company API: pricing, parameters and code examples

`gupy/company` · data API · Gupy Brazil job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gupy-brazil-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gupy%2Fcompany#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To confirm a Gupy employer subdomain exists and inspect its branding, description, total open jobs, and hiring footprint before listing jobs with company_jobs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gupy%2Fcompany#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gupy%2Fcompany#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gupy/company", "company": "qualitydigital"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gupy/company', {'company': 'qualitydigital'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gupy/company", {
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
	result, err := c.Run(ctx, "gupy/company", sandbase.Params{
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

Same call via the path form: `POST /v1/api/gupy/company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted employer career page URL: https://<company>.gupy.io/. Exactly one of company or url. Pattern: ^https?://.  |
| `company` | string |  | The employer's Gupy subdomain (e.g. qualitydigital, assai for https://qualitydigital.gupy.io/). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`.  |

## Details

This API retrieves metadata and aggregate hiring statistics for an employer career page hosted on Gupy (<company>.gupy.io). It returns company branding assets, descriptive text, total active job counts, and vacancy breakdowns by department, location, and workplace model. Requests require either the employer's Gupy subdomain or the full career page URL.

### Use cases

- Verify that a company's Gupy career portal is active and public before pulling individual job listings.
- Extract employer branding assets, such as logo images, banner URLs, and company overview text.
- Analyze an organization's current hiring footprint across departments, Brazilian states, and remote or on-site models.
- Track fluctuations in an employer's total open job count over time for competitive monitoring.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gupy/company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "qualitydigital"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | No | The employer's Gupy subdomain (e.g. qualitydigital, assai for https://qualitydigital.gupy.io/). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`. |
| `url` | string | No | A pasted employer career page URL: https://<company>.gupy.io/. Exactly one of company or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "about_html": "<p><span style=\"color: rgb(0, 0, 0); background-color: transparent;\">Aqui, não faltam histórias para contar! </span></p><p><span style=\"color: rgb(0, 0, 0);\"...",
  "about_text": "Aqui, não faltam histórias para contar! ☕ Então, que tal pegar sua xícara de café, chá, suco ou sua bebida preferida e saber mais sobre nós, se encantar, con...",
  "banner_url": "https://attachments.gupy.io/production/companies/36502/career/158542/images/2023-05-16_16-54_bannerUrl.png",
  "career_page_id": 158542,
  "company": "qualitydigital",
  "company_id": 36502,
  "company_url": "https://qualitydigital.gupy.io/",
  "departments": [
    {
      "count": 11,
      "value": "TECNOLOGIA"
    }
  ],
  "job_count": 48,
  "logo_url": "https://attachments.gupy.io/production/companies/36502/career/158542/images/2023-05-16_16-51_companyLogoUrl.png",
  "name": "Quality Digital",
  "observed_at_ms": 1798442208821,
  "publication_name": "Quality Digital",
  "source": "gupy.io",
  "source_url": "https://qualitydigital.gupy.io/",
  "states": [
    {
      "count": 18,
      "value": "São Paulo"
    }
  ],
  "visibility": "public",
  "workplace_types": [
    {
      "count": 25,
      "value": "on-site"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company` | The Gupy subdomain identifier for the employer. |
| `company_id` | The internal numeric identifier assigned to the company by Gupy. |
| `name` | The official display name of the employer. |
| `about_text` | The plain-text version of the company description displayed on their career page. |
| `job_count` | The total number of currently active job postings published by the employer. |
| `logo_url` | The direct URL to the employer's logo image. |
| `departments[]` | List of hiring departments with the count of open positions in each category. |
| `states[]` | List of geographic states with the count of active openings located in each state. |
| `workplace_types[]` | Breakdown of open jobs by work arrangement, such as on-site, remote, or hybrid. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the career page data was fetched. |

### Notes

- You must provide exactly one parameter: either the 'company' subdomain slug or the full 'url' string.
- Aggregations in 'departments', 'states', and 'workplace_types' reflect only currently published job counts at the time of observation.
- To retrieve the full list of individual open roles identified by 'job_count', query the [gupy/company-jobs](company-jobs.md) endpoint using the same subdomain.
- Data comes from Gupy Brazil job boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gupy/company.json`](../../../catalog/models/gupy/company.json) · Store page: https://www.sandbase.ai/model/gupy/company
