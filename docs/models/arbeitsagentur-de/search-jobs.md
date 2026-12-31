# Bundesagentur für Arbeit Job Postings API: pricing, parameters and code examples

`arbeitsagentur-de/search-jobs` · data API · Bundesagentur für Arbeit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bundesagentur-f-r-arbeit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=arbeitsagentur-de%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding active job postings in Germany and DACH listed on Bundesagentur für Arbeit Jobsuche.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=arbeitsagentur-de%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=arbeitsagentur-de%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "arbeitsagentur-de/search-jobs", "query": "Software"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('arbeitsagentur-de/search-jobs', {'query': 'Software'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("arbeitsagentur-de/search-jobs", {
  "query": "Software"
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
	result, err := c.Run(ctx, "arbeitsagentur-de/search-jobs", sandbase.Params{
		"query": "Software",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/arbeitsagentur-de/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page (default 1).  |
| `size` | number |  | Results per page (default 20, max 50).  |
| `query` | string | yes | Job title, occupation, or skill keyword (was).  |
| `location` | string |  | Optional city, postal code, or region filter (wo).  |
| `continuation` | string |  | Opaque continuation cursor from the previous page.  |

## Details

This API searches active job postings listed on the German Federal Employment Agency (Bundesagentur für Arbeit Jobsuche) platform across Germany and the DACH region. It requires a text query for the job title, skill, or occupation, and optionally accepts a geographic location filter. Responses return paginated job listing objects containing employer names, contract types, locations, and direct application links.

### Use cases

- Monitor open software development and engineering vacancies across German federal states.
- Aggregate regional employment opportunities by postal code or city for local job boards.
- Track hiring activity and employer postings across Germany and Austria.
- Enrich job market analytics dashboards with official vacancy counts and direct portal URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/arbeitsagentur-de/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Software"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque continuation cursor from the previous page. |
| `location` | string | No | Optional city, postal code, or region filter (wo). |
| `page` | number | No | 1-based results page (default 1). |
| `query` | string | Yes | Job title, occupation, or skill keyword (was). |
| `size` | number | No | Results per page (default 20, max 50). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "city": "Wedel",
      "contract_type": "UNBEFRISTET",
      "country": "DEUTSCHLAND",
      "employer": "engineering people GmbH",
      "full_time": true,
      "occupation": "Software-Architect",
      "postal_code": "22880",
      "published_date": "2026-12-25",
      "reference_number": "12727-UL1384841-S",
      "region": "SCHLESWIG_HOLSTEIN",
      "remote_possible": null,
      "title": "Software Engineer (m/w/d)",
      "url": "https://www.arbeitsagentur.de/jobsuche/jobdetail/12727-UL1384841-S"
    }
  ],
  "page": 1,
  "query": "Software",
  "total_count": 25232
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of job listing items returned in the current response page. |
| `page` | The 1-based index of the current results page. |
| `total_count` | The total number of job postings matching the query across all pages. |
| `items[].title` | The advertised job title as specified by the employer. |
| `items[].employer` | The name of the company or agency offering the position. |
| `items[].contract_type` | The employment contract classification, such as 'UNBEFRISTET' for permanent roles. |
| `items[].full_time` | Boolean flag indicating whether the role is full-time (true) or part-time (false). |
| `items[].published_date` | The publication date of the listing in ISO 8601 YYYY-MM-DD format. |
| `items[].reference_number` | The unique job posting identifier assigned by the employment agency. |
| `items[].url` | The direct web URL to view the full job posting on the agency portal or external partner board. |

### Notes

- Results default to 20 items per page with a maximum `size` of 50 items, navigated using the 1-based `page` index or an opaque `continuation` token.
- The `location` parameter accepts city names, postal codes, or region names matching the German portal's 'wo' filter.
- Standardized occupation terms retrieved from [arbeitsagentur-de/search-occupations](search-occupations.md) can be passed into `query` to target specific job profiles.
- Data comes from Bundesagentur für Arbeit and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/arbeitsagentur-de/search-jobs.json`](../../../catalog/models/arbeitsagentur-de/search-jobs.json) · Store page: https://www.sandbase.ai/model/arbeitsagentur-de/search-jobs
