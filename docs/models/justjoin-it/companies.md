# Just Join IT Companies API: pricing, parameters and code examples

`justjoin-it/companies` · data API · Just Join IT · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/just-join-it.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justjoin-it%2Fcompanies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find an employer's profile slug for company_profile / company_offers, or list the employers hiring in a city or industry.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fcompanies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fcompanies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justjoin-it/companies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justjoin-it/companies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justjoin-it/companies", {});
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
	result, err := c.Run(ctx, "justjoin-it/companies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justjoin-it/companies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Substring of the company name.  |
| `page` | number |  | Page number; default 1.  |
| `cities` | array |  | Cities.  |
| `industry` | string |  | Industry key as the site uses it (it_software, fintech, ...).  |
| `page_size` | number |  | Default 20.  |
| `company_type` | string |  | Company type key as the site uses it (corporation, agency, startup, ...).  |
| `shuffle_seed` | number |  | Seed the previous page returned, for a stable order across pages.  |
| `actively_recruiting` | boolean |  | Actively recruiting.  |

## Details

Returns a paginated list of employer profiles published on justjoin.it, including company names, profile slugs, industry classifications, and current hiring activity. Requests can be filtered by criteria such as name substring, city, industry, company type, or recruiting status. It accepts pagination parameters along with a shuffle seed to preserve consistent ordering across page requests.

### Use cases

- Discover company profile slugs to fetch deeper organizational details using the [justjoin-it/company-profile](company-profile.md) API.
- Retrieve active employers within a specific city or industry to evaluate local tech hiring trends.
- Identify companies that are currently actively recruiting and have published open job offers.
- Build a searchable directory of tech companies categorized by company type and industry sector.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justjoin-it/companies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `actively_recruiting` | boolean | No | Actively recruiting. |
| `cities` | array<string> | No | Cities. |
| `company_type` | string | No | Company type key as the site uses it (corporation, agency, startup, ...). |
| `industry` | string | No | Industry key as the site uses it (it_software, fintech, ...). |
| `name` | string | No | Substring of the company name. |
| `page` | number | No | Page number; default 1. |
| `page_size` | number | No | Default 20. |
| `shuffle_seed` | number | No | Seed the previous page returned, for a stable order across pages. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "companies": [
    {
      "company_type": "corporation",
      "cover_photo_url": "https://imgproxy.justjoinit.tech/1ketu6phwtqHVxDLKtbNt29uDDtvkwY778JgukGcDyU/w:1200/q:90/f:webp/plain/https://s3.eu-west-1.amazonaws.com/public.justjoin.com/...",
      "industry": "marketing",
      "is_actively_recruiting": true,
      "is_top_company": true,
      "job_boards": [
        "justjoinit"
      ],
      "logo_url": "https://imgproxy.justjoinit.tech/Y4Hxd9tcr993jg6d7EBuuRRpqn3Vr7QzaqrOnnHgpUg/w:300/q:90/f:webp/plain/https://s3.eu-west-1.amazonaws.com/public.justjoin.com/c...",
      "name": "RTB House",
      "profile_id": "aebff51c-0a6b-41f7-957a-ed01b45f8ebf",
      "published_offers": {
        "justjoinit": 14
      },
      "short_description_html": "<p>RTB House is a next-generation performance demand-side platform (DSP) that uses proprietary Deep Learning AI algorithms to help brands grow as the market ...",
      "slug": "rtb-house",
      "tier": "Expert",
      "url": "https://justjoin.it/brands/story/rtb-house"
    }
  ],
  "count": 20,
  "filters": {
    "actively_recruiting": null,
    "cities": null,
    "company_type": null,
    "industry": null,
    "name": null
  },
  "next_page": 2,
  "observed_at_ms": 1798441604640,
  "page": 1,
  "page_size": 20,
  "shuffle_seed": 367409847,
  "source": "justjoin.it",
  "source_url": "https://justjoin.it/api/candidate-api/company-profiles?pageNumber=1&pageSize=20",
  "total_count": 665,
  "total_pages": 34
}
```

### Response fields

| Field | Meaning |
|---|---|
| `companies[].name` | The public display name of the employer. |
| `companies[].slug` | The URL-friendly unique identifier for the company profile used in site URLs and downstream API endpoints. |
| `companies[].company_type` | The organization category key, such as corporation, agency, or startup. |
| `companies[].industry` | The primary industry sector key associated with the company, such as it_software or telecommunications. |
| `companies[].is_actively_recruiting` | Boolean flag indicating whether the company is currently marked as actively hiring. |
| `companies[].published_offers.justjoinit` | The count of currently active job listings posted by the employer on justjoin.it. |
| `companies[].url` | The full direct web URL to the employer's profile page on justjoin.it. |
| `shuffle_seed` | Numeric seed generated for the randomized result order, which should be passed into subsequent page requests to ensure stable pagination. |
| `total_count` | The total number of company profiles matching the provided filter criteria. |
| `total_pages` | The total number of pages available at the current page_size. |

### Notes

- Results are shuffled randomly by default; pass the returned `shuffle_seed` into subsequent requests to maintain deterministic order across pages.
- Pagination is configured using `page` (default 1) and `page_size` (default 20).
- Use the returned `companies[].slug` values to fetch complete listings via [justjoin-it/company-offers](company-offers.md) or full company info via [justjoin-it/company-profile](company-profile.md).
- Data comes from Just Join IT and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justjoin-it/companies.json`](../../../catalog/models/justjoin-it/companies.json) · Store page: https://www.sandbase.ai/model/justjoin-it/companies
