# Manatal Careers Page Company Profile API: pricing, parameters and code examples

`careers-page/get-company` · data API · Manatal Careers Page · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/manatal-careers-page.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=careers-page%2Fget-company#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Looking up company overview, website, logo, and social links for a Manatal-hosted career page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=careers-page%2Fget-company#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=careers-page%2Fget-company#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "careers-page/get-company", "slug": "manatal"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('careers-page/get-company', {'slug': 'manatal'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("careers-page/get-company", {
  "slug": "manatal"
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
	result, err := c.Run(ctx, "careers-page/get-company", sandbase.Params{
		"slug": "manatal",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/careers-page/get-company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full careers-page.com URL.  |
| `slug` | string |  | Company career-page slug (e.g. 'manatal').  |

## Details

The Manatal Careers Page Get Company API retrieves public profile details for an organization hosted on Manatal's career portal. It accepts either a company career-page slug or a full careers-page.com URL as an input parameter. The response returns company metadata, including branding assets, website links, descriptions, and page visibility settings.

### Use cases

- Populate employer profile cards on job aggregation boards using their Manatal page slug.
- Verify whether an organization has active job listings enabled before querying vacancies.
- Import company branding assets like logos and descriptions into candidate-facing portals.
- Extract social media and official website links for company directory enrichment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/careers-page/get-company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "manatal"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Company career-page slug (e.g. 'manatal'). |
| `url` | string | No | Full careers-page.com URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Manatal is one of the most popular cloud-based recruitment software for talent acquisition, recruitment & HR teams. As a company that supports new and innova...",
  "facebook_url": "https://www.facebook.com/manatalapp/",
  "is_job_listing_enabled": true,
  "is_organizations_visible": true,
  "linkedin_url": "https://www.linkedin.com/company/manatal/",
  "logo": "https://manatal-backend-public-assets.s3.amazonaws.com/media/career_portal_logo_direct_upload/9e748fea-af4e-4351-a429-0c712daf5647_Manatal-112-word.png",
  "name": "Manatal Co LTD",
  "slug": "manatal",
  "url": "https://www.careers-page.com/manatal",
  "website": "https://www.manatal.com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The registered legal or display name of the company. |
| `slug` | The unique URL identifier string assigned to the company's career portal. |
| `description` | A text summary describing the company, its mission, and its background. |
| `logo` | The direct HTTPS URL pointing to the hosted company logo image asset. |
| `website` | The HTTPS URL of the company's primary corporate website. |
| `url` | The canonical HTTPS URL of the company's hosted careers page on careers-page.com. |
| `linkedin_url` | The public HTTPS URL to the company's official LinkedIn profile page. |
| `facebook_url` | The public HTTPS URL to the company's official Facebook page. |
| `is_job_listing_enabled` | A boolean flag indicating whether the company currently displays public job postings on its portal. |
| `is_organizations_visible` | A boolean flag indicating whether sub-organizations or internal hiring divisions are publicly visible. |

### Notes

- You can identify the target employer using either the 'slug' parameter (such as 'manatal') or the complete 'url' string (such as 'https://www.careers-page.com/manatal').
- To view open positions after checking company status, use the [careers-page/list-jobs](list-jobs.md) endpoint.
- Social media links like 'facebook_url' and 'linkedin_url' return null or omitted values if not configured by the employer.
- Data comes from Manatal Careers Page and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/careers-page/get-company.json`](../../../catalog/models/careers-page/get-company.json) · Store page: https://www.sandbase.ai/model/careers-page/get-company
