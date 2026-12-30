# Just Join IT Search Offers API: pricing, parameters and code examples

`justjoin-it/search-offers` · data API · Just Join IT · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/just-join-it.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justjoin-it%2Fsearch-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current open vacancies for a keyword, category, city or seniority on the Polish IT market; the slugs it returns feed get_offer and the company slugs feed company_profile / company_offers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fsearch-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fsearch-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justjoin-it/search-offers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justjoin-it/search-offers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justjoin-it/search-offers", {});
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
	result, err := c.Run(ctx, "justjoin-it/search-offers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justjoin-it/search-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name as the site spells it (Warszawa, Kraków, Wrocław, ...).  |
| `from` | number |  | Offset of the first offer; pass the previous call's continuation / next_from.  |
| `sort` | string |  | Sort order; default publishedAt (the site's default). `match` is relevance and needs a keyword to mean anything.  |
| `limit` | number |  | Offers per page; default 20.  |
| `order` | string |  | Default descending.  |
| `keyword` | string |  | Free-text search over titles, skills and company names.  |
| `languages` | array |  | Required language codes (pl, en, de, ...).  |
| `categories` | array |  | Category keys from job_categories (python, javascript, devops, data, ...).  |
| `min_salary` | number |  | Minimum monthly salary in PLN.  |
| `with_salary` | boolean |  | Only offers that post a salary.  |
| `keyword_type` | string |  | What `keyword` matches; default any. Needs keyword.  |
| `working_times` | array |  | Working times.  |
| `city_radius_km` | number |  | Radius around `city` in km. Needs city.  |
| `workplace_types` | array |  | Remote eligibility (the API's remoteWorkOptions).  |
| `employment_types` | array |  | Contract types.  |
| `experience_levels` | array |  | Seniority; several values are OR-ed.  |
| `published_since_days` | number |  | Only offers published within the last N days.  |

## Details

This endpoint searches active IT job listings on Just Join IT using criteria such as categories, locations, keywords, salary limits, and remote policies. It returns paginated lists of offers complete with hiring company identifiers, compensation ranges across currencies, required skill sets, and direct application links. All search filter inputs are optional.

### Use cases

- Track open remote or hybrid IT roles matching specific technology categories like data, architecture, or python.
- Monitor salary compensation benchmarks across different employment contracts like B2B or permanent contracts.
- Collect job offer slugs to look up full role descriptions and requirements via the [justjoin-it/get-offer](get-offer.md) endpoint.
- Extract hiring company slugs to inspect organization details using [justjoin-it/company-profile](company-profile.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justjoin-it/search-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `categories` | array<string> | No | Category keys from job_categories (python, javascript, devops, data, ...). |
| `city` | string | No | City name as the site spells it (Warszawa, Kraków, Wrocław, ...). |
| `city_radius_km` | number | No | Radius around `city` in km. Needs city. |
| `employment_types` | array<string> | No | Contract types. |
| `experience_levels` | array<string> | No | Seniority; several values are OR-ed. |
| `from` | number | No | Offset of the first offer; pass the previous call's continuation / next_from. |
| `keyword` | string | No | Free-text search over titles, skills and company names. |
| `keyword_type` | string | No | What `keyword` matches; default any. Needs keyword. |
| `languages` | array<string> | No | Required language codes (pl, en, de, ...). |
| `limit` | number | No | Offers per page; default 20. |
| `min_salary` | number | No | Minimum monthly salary in PLN. |
| `order` | string | No | Default descending. |
| `published_since_days` | number | No | Only offers published within the last N days. |
| `sort` | string | No | Sort order; default publishedAt (the site's default). `match` is relevance and needs a keyword to mean anything. |
| `with_salary` | boolean | No | Only offers that post a salary. |
| `working_times` | array<string> | No | Working times. |
| `workplace_types` | array<string> | No | Remote eligibility (the API's remoteWorkOptions). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "filters": {
    "categories": null,
    "city": null,
    "city_radius_km": null,
    "employment_types": null,
    "experience_levels": null,
    "keyword": null,
    "keyword_type": null,
    "languages": null,
    "min_salary": null,
    "order": "descending",
    "published_since_days": null,
    "sort": "publishedAt",
    "with_salary": null,
    "working_times": null,
    "workplace_types": null
  },
  "from": 0,
  "limit": 20,
  "next_from": 20,
  "observed_at_ms": 1798441619519,
  "offers": [
    {
      "apply_method": "external",
      "apply_url": "https://linkgroup.recruitify.ai/job/b19049be-02ab-4a93-aca4-690e25595581?sourceId=37",
      "category_key": "support",
      "category_parent_key": null,
      "city": "Warszawa",
      "company_logo_url": "https://imgproxy.justjoinit.tech/Z_sxsKj7-tHd-9Jn_bIBXrD4hUKXAtL-snUIzjPa1No/h:200/w:200/plain/https://public.justjoin.it/companies/logos/original/b8ec131a10...",
      "company_name": "Link Group",
      "company_profile_slug": "link-group",
      "company_profile_url": "https://justjoin.it/brands/story/link-group",
      "employment_types": [
        {
          "currency": "PLN",
          "currency_source": "original",
          "from": 15000,
          "from_per_unit": 15000,
          "gross": false,
          "to": 18500,
          "to_per_unit": 18500,
          "type": "b2b",
          "unit": "Month"
        }
      ],
      "experience_level": "mid",
      "expired_at": "2027-02-28T22:59:59.999999Z",
      "guid": "aeb99f3e-c11e-467f-a478-d9ae54aeaec8",
      "hybrid_work_schedule": null,
      "is_open_to_hire_ukrainians": false,
      "is_promoted": false,
      "is_remote_interview": false,
      "is_super_offer": true,
      "languages": [],
      "last_published_at": "2026-11-30T07:00:55.521309Z",
      "latitude": 52.2296756,
      "locations": [
        {
          "city": "Warszawa",
          "latitude": 52.2296756,
          "longitude": 21.0122287,
          "slug": "link-group-application-support-specialist-warszawa-support-e00398db",
          "street": "Centrum"
        }
      ],
      "longitude": 21.0122287,
      "nice_to_have_skills": [],
      "published_at": "2026-12-28T07:05:02.9526598Z",
      "required_skills": [
        {
          "level": 3,
          "name": "Incident management"
        }
      ],
      "slug": "link-group-application-support-specialist-warszawa-support-e00398db",
      "street": "Centrum",
      "title": "Application Support Specialist",
      "url": "https://justjoin.it/job-offer/link-group-application-support-specialist-warszawa-support-e00398db",
      "working_time": "full_time",
      "workplace_type": "hybrid"
    }
  ],
  "source": "justjoin.it",
  "source_url": "https://justjoin.it/api/candidate-api/offers?sortBy=publishedAt&orderBy=descending&from=0&itemsCount=20",
  "total_items": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_from` | Integer offset to supply to the `from` parameter in the next request to fetch the subsequent page of offers. |
| `offers[].slug` | Unique URL slug for the job offer, used to fetch full details via the offer endpoint. |
| `offers[].company_profile_slug` | Identifier slug for the hiring organization, compatible with company profile and company offer endpoints. |
| `offers[].workplace_type` | Work model classification, such as 'remote', 'hybrid', or 'office'. |
| `offers[].experience_level` | Seniority level of the listing, such as 'intern', 'mid', or 'senior'. |
| `offers[].employment_types[].type` | Contract classification, such as 'b2b' or employment contract. |
| `offers[].employment_types[].from` | Lower bound of the compensation range for the given currency and time unit. |
| `offers[].employment_types[].currency` | Three-letter currency code (e.g., 'PLN', 'USD', 'EUR') for the associated salary range. |
| `offers[].required_skills[].name` | Name of a technical skill or tool expected for the role. |
| `offers[].locations[].city` | Name of the target city or office location associated with the listing. |

### Notes

- Pagination uses offset-based indexing; pass the value returned in `next_from` to the `from` parameter on the subsequent request.
- Page sizes default to 20 offers and can be set up to 100 via the `limit` parameter.
- Category keys used in the `categories` array filter correspond to identifiers available from [justjoin-it/job-categories](job-categories.md).
- Setting `sort` to 'match' relies on relevance scoring and requires a populated `keyword` parameter.
- Data comes from Just Join IT and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justjoin-it/search-offers.json`](../../../catalog/models/justjoin-it/search-offers.json) · Store page: https://www.sandbase.ai/model/justjoin-it/search-offers
