# JOIN job ads Categories API: pricing, parameters and code examples

`join/categories` · data API · JOIN job ads · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/join-job-ads.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=join%2Fcategories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find category ids for jobs, or to name the category ids in jobs aggregations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=join%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=join%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "join/categories", "company_slug": "accenture"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('join/categories', {'company_slug': 'accenture'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("join/categories", {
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
	result, err := c.Run(ctx, "join/categories", sandbase.Params{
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

Same call via the path form: `POST /v1/api/join/categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted employer page URL https://join.com/companies/<slug>. Exactly one of company_slug, company_id or url. Pattern: ^https?://.  |
| `company_id` | string |  | JOIN's numeric company id (company.company_id). Exactly one of company_slug, company_id or url. Pattern: ^[0-9]{1,12}$.  |
| `company_slug` | string |  | The employer's slug on join.com: the segment after https://join.com/companies/ (equals company.domain in JOIN payloads), e.g. accenture, join. Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$.  |

## Details

This endpoint returns the job category taxonomy used by a specific employer on JOIN, including category identifiers, names, slugs, and parent department mappings. Requests require exactly one company identifier: a numeric company ID, a company slug, or a JOIN company profile URL.

### Use cases

- Translate numeric category IDs from job postings into human-readable department names.
- Label category counts returned in job search aggregations from [join/jobs](jobs.md).
- Construct an employer's departmental hierarchy using parent and child category IDs.
- Identify valid category IDs and slugs to target specific departments in job queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/join/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_slug": "accenture"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_id` | string | No | JOIN's numeric company id (company.company_id). Exactly one of company_slug, company_id or url. Pattern: ^[0-9]{1,12}$. |
| `company_slug` | string | No | The employer's slug on join.com: the segment after https://join.com/companies/ (equals company.domain in JOIN payloads), e.g. accenture, join. Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$. |
| `url` | string | No | A pasted employer page URL https://join.com/companies/<slug>. Exactly one of company_slug, company_id or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "id": 343,
      "name": "Consulting, Engineering",
      "parent_id": 4,
      "slug": "consulting_engineering"
    }
  ],
  "company": {
    "id": 1067,
    "name": "Accenture",
    "slug": "accenture",
    "url": "https://join.com/companies/accenture"
  },
  "count": 11,
  "observed_at_ms": 1798442040725,
  "source": "join.com",
  "source_url": "https://join.com/api/companies/1067/categories"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].id` | Unique numeric identifier for the job category. |
| `categories[].name` | Human-readable name of the job category or department. |
| `categories[].parent_id` | Numeric identifier of the parent category, indicating hierarchical structure. |
| `categories[].slug` | Normalized URL-safe string identifier for the category. |
| `company.id` | Numeric identifier of the company on JOIN. |
| `company.slug` | The company's URL directory slug on JOIN. |
| `count` | Total number of categories associated with the employer. |
| `observed_at_ms` | Unix timestamp in milliseconds when the category data was retrieved. |

### Notes

- Requests must supply exactly one lookup parameter: `company_id`, `company_slug`, or `url`.
- Category identifiers in this response map directly to `category_ids` arrays and category aggregations in [join/jobs](jobs.md).
- Nested categories reference their parent department through `parent_id`.
- Data comes from JOIN job ads and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/join/categories.json`](../../../catalog/models/join/categories.json) · Store page: https://www.sandbase.ai/model/join/categories
