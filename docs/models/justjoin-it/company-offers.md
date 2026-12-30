# Just Join IT Company Offers API: pricing, parameters and code examples

`justjoin-it/company-offers` · data API · Just Join IT · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/just-join-it.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justjoin-it%2Fcompany-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Everything one company currently advertises on justjoin.it; the slugs feed get_offer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fcompany-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fcompany-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justjoin-it/company-offers", "company_slug": "link-group"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justjoin-it/company-offers', {'company_slug': 'link-group'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justjoin-it/company-offers", {
  "company_slug": "link-group"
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
	result, err := c.Run(ctx, "justjoin-it/company-offers", sandbase.Params{
		"company_slug": "link-group",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justjoin-it/company-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://justjoin.it/brands/story/<slug> URL instead of company_slug.  |
| `page` | number |  | Default 1.  |
| `page_size` | number |  | Default 20.  |
| `company_slug` | string |  | Company profile slug, e.g. link-group.  |

## Details

Returns a paginated list of active job advertisements published by a specific employer profile on Just Join IT. Requests require either the company slug or a full Just Join IT brand profile URL, with optional pagination parameters.

### Use cases

- List all open job positions currently advertised by a specific employer.
- Collect job offer slugs to query full listing details using the [justjoin-it/get-offer](get-offer.md) API.
- Monitor an employer's hiring activity, required technical skills, and seniority distributions over time.
- Extract direct application links and external applicant tracking system URLs for a target company's vacancies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justjoin-it/company-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_slug": "link-group"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_slug` | string | No | Company profile slug, e.g. link-group. |
| `page` | number | No | Default 1. |
| `page_size` | number | No | Default 20. |
| `url` | string | No | A pasted https://justjoin.it/brands/story/<slug> URL instead of company_slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company_slug": "link-group",
  "company_url": "https://justjoin.it/brands/story/link-group",
  "count": 20,
  "next_page": 2,
  "observed_at_ms": 1798442884582,
  "offers": [
    {
      "apply_url": "https://linkgroup.recruitify.ai/job/7cde6b6b-510e-4b25-a781-9846d28a340d?sourceId=37",
      "categories": [
        "architecture"
      ],
      "company": {
        "logo_url": "https://public.rocketjobs.pl/companies/logos/original/ab13b255506b8fd06f6ac7e300405caa4aca364c.png?1679310487",
        "name": "Link Group",
        "website": "https://linkgroup.co"
      },
      "employment_types": [
        {
          "amount_type": "gross",
          "currency": "GBP",
          "currency_source": "conversion",
          "from": null,
          "to": null,
          "type": "permanent",
          "unit": null
        }
      ],
      "experience_level": "senior",
      "expired_at": "2027-03-23T14:57:27.316441Z",
      "hiring_company": {
        "logo_url": "https://public.justjoin.it/companies/logos/original/b8ec131a1074810a98be228aa03cc01502dd077b.jpg?1675962484",
        "name": "Link Group",
        "short_name": "Link Group",
        "size": null,
        "website": null
      },
      "id": "637073a9-d29d-4dd2-af81-b237d112ea42",
      "job_board": "justjoinit",
      "locations": [
        {
          "city": "Warszawa",
          "country_code": "PL",
          "id": "0e9817c3-abf9-48c2-a86c-25e9593cbcca",
          "latitude": 52.2296756,
          "longitude": 21.0122287,
          "street": "Centrum"
        }
      ],
      "public_tags": [],
      "published_at": "2026-12-27T15:00:08.308904Z",
      "requirements": [
        {
          "level": 3,
          "name": "IAM",
          "required": true
        }
      ],
      "slug": "link-group-ai-security-solution-architect-warszawa-architecture",
      "slugs": [
        {
          "category_key": "architecture",
          "location_id": "0e9817c3-abf9-48c2-a86c-25e9593cbcca",
          "slug": "link-group-ai-security-solution-architect-warszawa-architecture",
          "url": "https://justjoin.it/job-offer/link-group-ai-security-solution-architect-warszawa-architecture"
        }
      ],
      "title": "AI Security & Solution Architect",
      "url": "https://justjoin.it/job-offer/link-group-ai-security-solution-architect-warszawa-architecture",
      "working_time": "full_time",
      "workplace_type": "remote"
    }
  ],
  "page": 1,
  "page_size": 20,
  "source": "justjoin.it",
  "source_url": "https://justjoin.it/api/candidate-api/company-profiles/link-group/job-advertisements?pageNumber=1&pageSize=20",
  "total_count": 354,
  "total_pages": 18
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company_slug` | Identifier slug for the employer profile matching the query. |
| `total_count` | Total number of active job listings published by the company across all pages. |
| `offers[].id` | Unique UUID assigned to the job advertisement. |
| `offers[].title` | Title of the job posting. |
| `offers[].experience_level` | Required seniority level for the role, such as senior or mid. |
| `offers[].workplace_type` | Workplace arrangement for the position, such as remote. |
| `offers[].published_at` | ISO 8601 UTC timestamp indicating when the job offer was published. |
| `offers[].requirements[].level` | Numeric rating representing the required skill proficiency on a scale from 1 to 5. |
| `offers[].locations[].city` | City name associated with the job opening location. |
| `offers[].slugs[].slug` | Location- and category-specific offer slug used to retrieve full details via [justjoin-it/get-offer](get-offer.md). |

### Notes

- Specify the target employer using either `company_slug` (e.g. "link-group") or a full profile URL in the `url` field.
- Pagination is controlled using `page` (default 1) and `page_size` (default 20), with `next_page` indicating the following page index.
- Individual offer slugs from `offers[].slugs[].slug` can be passed to [justjoin-it/get-offer](get-offer.md) to fetch the full job description.
- Data comes from Just Join IT and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justjoin-it/company-offers.json`](../../../catalog/models/justjoin-it/company-offers.json) · Store page: https://www.sandbase.ai/model/justjoin-it/company-offers
