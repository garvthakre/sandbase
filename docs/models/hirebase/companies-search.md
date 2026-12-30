# Hirebase Companies Search API: pricing, parameters and code examples

`hirebase/companies-search` · data API · Hirebase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hirebase.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hirebase%2Fcompanies-search#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Find companies by name, website, LinkedIn page, description, industry, headquarters, funding or technology, and get their Hirebase slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fcompanies-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fcompanies-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hirebase/companies-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hirebase/companies-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hirebase/companies-search", {});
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
	result, err := c.Run(ctx, "hirebase/companies-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hirebase/companies-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Companies per page, 1 to 25. Defaults to 1. Each company returned costs 4 credits.  |
| `query` | string |  | Full-text search over company names and descriptions.  |
| `sort_by` | string |  | hottest (default), size or newest.  |
| `keywords` | array |  | Companies described by any of these.  |
| `industries` | array |  | Hirebase industries, such as Tech, Software & IT Services, Healthcare or Finance. Only Hirebase's own industry names are accepted; another value is refused with the full list.  |
| `company_link` | string |  | Company website, such as stripe.com.  |
| `company_name` | string |  | Company name to match.  |
| `company_sizes` | array |  | Company headcount buckets; pass several to combine ranges.  |
| `funding_types` | array |  | Latest funding rounds, such as Seed or Series A.  |
| `linkedin_link` | string |  | Company LinkedIn URL.  |
| `subindustries` | array |  | Hirebase sub-industries.  |
| `hq_geolocations` | array |  | Headquarters locations as {city, region, country} objects, such as [{"city": "Austin", "region": "Texas", "country": "United States"}]. Plain-text locations are refused.  |
| `technology_slugs` | array |  | Companies whose jobs mention any of these technology slugs.  |
| `hide_recruiter_agencies` | boolean |  | Leave out recruiting and staffing agencies. Defaults to true.  |

## Details

The Hirebase Companies Search API returns company profiles and pagination metadata matching specific search criteria. It accepts filters such as company names, website URLs, LinkedIn links, industries, employee headcount ranges, headquarters locations, and funding types. By default, it returns a single company per request unless the limit parameter is increased.

### Use cases

- Find a company's Hirebase slug using its website domain or LinkedIn profile URL.
- Generate a list of enterprise tech companies headquartered in a specific city and state.
- Filter out recruiting agencies to compile target employer lists by industry and sub-industry.
- Retrieve company metadata, including stock ticker symbols and headcount ranges, based on full-text keyword searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hirebase/companies-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Full-text search over company names and descriptions. |
| `company_name` | string | No | Company name to match. |
| `company_link` | string | No | Company website, such as stripe.com. |
| `linkedin_link` | string | No | Company LinkedIn URL. |
| `keywords` | array<string> | No | Companies described by any of these. |
| `industries` | array<string> | No | Hirebase industries, such as Tech, Software & IT Services, Healthcare or Finance. Only Hirebase's own industry names are accepted; another value is refused with the full list. |
| `subindustries` | array<string> | No | Hirebase sub-industries. |
| `company_sizes` | array<string> | No | Company headcount buckets; pass several to combine ranges. |
| `hq_geolocations` | array<string> | No | Headquarters locations as {city, region, country} objects, such as [{"city": "Austin", "region": "Texas", "country": "United States"}]. Plain-text locations are refused. |
| `funding_types` | array<string> | No | Latest funding rounds, such as Seed or Series A. |
| `technology_slugs` | array<string> | No | Companies whose jobs mention any of these technology slugs. |
| `hide_recruiter_agencies` | boolean | No | Leave out recruiting and staffing agencies. Defaults to true. |
| `sort_by` | string | No | hottest (default), size or newest. |
| `page` | number | No | Page number, from 1. |
| `limit` | number | No | Companies per page, 1 to 25. Defaults to 1. Each company returned costs 4 credits. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "companies": [
    {
      "aliases": [
        "Alphabet"
      ],
      "clout": 7.63,
      "company_link": "https://about.google",
      "company_logo": "https://logos.hirebase.org/3f55e9ee-4df5-447a-be4e-cc52b3d9b422/google-320x320-q95.jpg",
      "company_name": "Google",
      "company_slug": "google",
      "culture_summary": "Google promotes a collaborative, curiosity‑driven culture that values diversity, inclusion, and solving big problems for everyone.",
      "description_summary": "Google is a global technology leader that builds products and services across search, advertising, mobile, cloud, AI, and hardware. Its core offerings includ...",
      "founded": null,
      "funding_info": null,
      "headquarters": {
        "address": "Mountain View, Santa Clara County, California, United States",
        "bbox": [
          37.3542156
        ],
        "city": "Mountain View",
        "coordinates": {
          "coordinates": [
            -122.0832101
          ],
          "type": "Point"
        },
        "country": "United States",
        "region": "California"
      },
      "industries": [
        "Tech, Software & IT Services"
      ],
      "is_3rd_party_agency": false,
      "is_recruiting_agency": false,
      "linkedin_link": "https://www.linkedin.com/company/google",
      "matching_roles": null,
      "mean_opinion_score": 10,
      "open_jobs": null,
      "parent_company": "Alphabet",
      "score": 0,
      "services": [
        "Search"
      ],
      "size_range": {
        "max": null,
        "min": 10001
      },
      "stock_info": {
        "index": "NASDAQ",
        "stock_type": "Public",
        "symbol": "GOOGL"
      },
      "subindustries": [
        "Software Development & Engineering"
      ],
      "subsidiaries": null,
      "technologies": null,
      "type": "Enterprise"
    }
  ],
  "limit": 1,
  "page": 1,
  "total_count": 1239139,
  "total_pages": 10001
}
```

### Response fields

| Field | Meaning |
|---|---|
| `companies[].company_name` | The official display name of the matched company. |
| `companies[].company_slug` | The unique URL-friendly identifier used to reference the company in other Hirebase endpoints. |
| `companies[].company_link` | The primary website URL for the company. |
| `companies[].linkedin_link` | The full URL to the company's official LinkedIn page. |
| `companies[].headquarters.address` | The full formatted text address of the company's headquarters location. |
| `companies[].headquarters.coordinates.coordinates` | A two-element geographic coordinate array containing longitude followed by latitude for the headquarters. |
| `companies[].size_range.min` | The minimum estimated employee headcount for the company's size bucket, or null if unstated. |
| `companies[].stock_info.symbol` | The public trading ticker symbol for publicly listed companies, or null if private. |
| `total_count` | The total number of companies matching the provided search filters. |
| `limit` | The maximum number of company records requested per page, ranging from 1 to 25. |

### Notes

- The limit parameter defaults to 1 and can be increased up to 25 to retrieve multiple matches per page.
- Headquarters locations in hq_geolocations require structured objects containing city, region, and country keys; plain text strings are rejected.
- The industries parameter accepts only standardized Hirebase industry taxonomy names; invalid entries cause the request to fail with a list of valid values.
- Use the returned company_slug with [hirebase/companies-get](companies-get.md) or [hirebase/companies-jobs](companies-jobs.md) to retrieve full company profiles or active job listings.
- Data comes from Hirebase and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hirebase/companies-search.json`](../../../catalog/models/hirebase/companies-search.json) · Store page: https://www.sandbase.ai/model/hirebase/companies-search
