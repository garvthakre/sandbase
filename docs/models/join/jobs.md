# JOIN job ads Jobs API: pricing, parameters and code examples

`join/jobs` · data API · JOIN job ads · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/join-job-ads.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=join%2Fjobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here with an employer slug (or company_id from company) to enumerate its openings; pass next_page back as page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=join%2Fjobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=join%2Fjobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "join/jobs", "company_slug": "accenture"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('join/jobs', {'company_slug': 'accenture'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("join/jobs", {
  "company_slug": "accenture"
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
	result, err := c.Run(ctx, "join/jobs", sandbase.Params{
		"company_slug": "accenture",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/join/jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted employer page URL https://join.com/companies/<slug>. Exactly one of company_slug, company_id or url. Pattern: ^https?://.  |
| `page` | number |  | 1-based page; pass next_page back here. A page past the last one is rejected as invalid_input.  |
| `city_id` | string |  | JOIN city UUID (filters.placeIds); from company offices[].city_id or aggregations.cities[].city_id. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |
| `page_size` | number |  | Ads per page (the API accepted up to 50).  |
| `company_id` | string |  | JOIN's numeric company id (company.company_id). Exactly one of company_slug, company_id or url. Pattern: ^[0-9]{1,12}$.  |
| `category_ids` | array |  | JOIN category ids (filters.categoryIds); ids from categories or aggregations.categories.  |
| `company_slug` | string |  | The employer's slug on join.com: the segment after https://join.com/companies/ (equals company.domain in JOIN payloads), e.g. accenture, join. Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$.  |

## Details

Returns a paginated list of active job advertisements for a specific employer on JOIN, along with category and city aggregation counts. It requires an employer identifier provided via company_slug, company_id, or url. Results can be filtered server-side by category IDs and city UUIDs.

### Use cases

- Enumerate all current job openings published by a specific company.
- Filter an employer's open roles by department using category identifiers.
- Analyze an employer's hiring distribution across different office cities and remote setups.
- Extract job IDs to fetch detailed job profiles and compensation packages from the job details API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/join/jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_slug": "accenture"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_ids` | array<number> | No | JOIN category ids (filters.categoryIds); ids from categories or aggregations.categories. |
| `city_id` | string | No | JOIN city UUID (filters.placeIds); from company offices[].city_id or aggregations.cities[].city_id. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `company_id` | string | No | JOIN's numeric company id (company.company_id). Exactly one of company_slug, company_id or url. Pattern: ^[0-9]{1,12}$. |
| `company_slug` | string | No | The employer's slug on join.com: the segment after https://join.com/companies/ (equals company.domain in JOIN payloads), e.g. accenture, join. Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$. |
| `page` | number | No | 1-based page; pass next_page back here. A page past the last one is rejected as invalid_input. |
| `page_size` | number | No | Ads per page (the API accepted up to 50). |
| `url` | string | No | A pasted employer page URL https://join.com/companies/<slug>. Exactly one of company_slug, company_id or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aggregations": {
    "categories": [
      {
        "category_id": 354,
        "count": 1
      }
    ],
    "cities": [
      {
        "city_id": "04d66278-4ebb-4c00-a281-ed2aa195250d",
        "count": 2,
        "name": "Berlin, Germany"
      }
    ]
  },
  "category_ids": null,
  "city_id": null,
  "company": {
    "id": 1067,
    "name": "Accenture",
    "slug": "accenture",
    "url": "https://join.com/companies/accenture"
  },
  "count": 20,
  "items": [
    {
      "category": {
        "id": 381,
        "name": "Manufacturing, Production"
      },
      "city": {
        "country": "Germany",
        "id": "f005f6e6-32a0-49d3-b1b5-0fe6496e2968",
        "name": "Hamburg",
        "region": "Hamburg"
      },
      "contract_type": {
        "id": 24,
        "name": "Permanent employment (Unbefristeter Arbeitsvertrag)"
      },
      "country": {
        "iso3166": "DE",
        "name": "Germany"
      },
      "created_at": "2026-12-21T09:04:40.920Z",
      "employment_terms": {
        "annual_vacation_days": 26,
        "duration_months": null,
        "probation_months": 6,
        "start_date": null,
        "weekly_working_hours": 40
      },
      "employment_type": {
        "id": 6,
        "name": "Employee"
      },
      "hybrid": null,
      "id": 17058378,
      "id_param": "17058378-herstellungsmitarbeiter-luftfahrt-all-genders",
      "last_id": 17058378,
      "remote_type": null,
      "status": "ONLINE",
      "title": "Herstellungsmitarbeiter Luftfahrt (all genders)",
      "updated_at": "2026-12-21T09:30:18.123Z",
      "url": "https://join.com/companies/accenture/17058378-herstellungsmitarbeiter-luftfahrt-all-genders",
      "workplace_type": "ONSITE"
    }
  ],
  "next_page": null,
  "observed_at_ms": 1798442047233,
  "page": 1,
  "page_count": 1,
  "page_size": 20,
  "row_count": 20,
  "source": "join.com",
  "source_url": "https://join.com/candidate-api/graphql"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `aggregations.categories[].category_id` | Numeric identifier for the job category, usable in category_ids filters. |
| `aggregations.cities[].city_id` | UUID of the location office, or null for remote roles, usable in the city_id filter. |
| `items[].id` | Unique integer identifier for the job advertisement. |
| `items[].workplace_type` | Workplace arrangement policy, such as ONSITE or HYBRID. |
| `items[].employment_terms.weekly_working_hours` | Expected weekly commitment in working hours. |
| `items[].employment_terms.annual_vacation_days` | Total allocated paid vacation days per calendar year. |
| `items[].hybrid.weekly_in_office_days` | Required number of in-office working days per week for hybrid arrangements. |
| `next_page` | Page number to supply in the subsequent request for pagination, or null if on the last page. |

### Notes

- Identify the employer using exactly one parameter: company_slug, company_id (from [join/company](company.md)), or url.
- JOIN does not support free-text keyword search; filter listings by category_ids (discoverable via [join/categories](categories.md)) or city_id.
- Salary information is omitted from list items; retrieve compensation and full descriptions using [join/job](job.md) with the listing id.
- Pagination uses 1-based indexing with page sizes up to 50 ads, and querying a page past the final one returns an invalid_input error.
- Data comes from JOIN job ads and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/join/jobs.json`](../../../catalog/models/join/jobs.json) · Store page: https://www.sandbase.ai/model/join/jobs
