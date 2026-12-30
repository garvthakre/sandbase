# Just Join IT Offer Facets API: pricing, parameters and code examples

`justjoin-it/offer-facets` · data API · Just Join IT · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/just-join-it.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justjoin-it%2Foffer-facets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get active job posting counts aggregated by category, experience, contract, and location using keyword, salary, and employment filter parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Foffer-facets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Foffer-facets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justjoin-it/offer-facets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justjoin-it/offer-facets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justjoin-it/offer-facets", {});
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
	result, err := c.Run(ctx, "justjoin-it/offer-facets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justjoin-it/offer-facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name as the site spells it (Warszawa, Kraków, Wrocław, ...).  |
| `keyword` | string |  | Free-text search over titles, skills and company names.  |
| `languages` | array |  | Required language codes (pl, en, de, ...).  |
| `categories` | array |  | Category keys from job_categories (python, javascript, devops, data, ...).  |
| `min_salary` | number |  | Minimum monthly salary in PLN.  |
| `with_salary` | boolean |  | Only offers that post a salary.  |
| `keyword_type` | string |  | What `keyword` matches; default any. Needs keyword.  |
| `working_times` | array |  | Working times.  |
| `city_radius_km` | number |  | Radius around `city` in km. Needs city.  |
| `workplace_types` | array |  | Remote eligibility (the API's remoteWorkOptions).  |
| `employment_types` | array |  | Employment types.  |
| `experience_levels` | array |  | Experience levels.  |
| `published_since_days` | number |  | Only offers published within the last N days.  |

## Details

This API returns the number of active job postings grouped by category, employment contract, experience level, language, working time, remote arrangement, and publication window. It accepts optional search parameters such as keywords, location, minimum salary, and facet filters. Sending an empty JSON object returns facet counts across all currently active listings.

### Use cases

- Display real-time job counts next to filter checkboxes in a job search interface.
- Track hiring demand shifts across tech stacks, experience levels, and remote work options over time.
- Verify whether a specific combination of filters has active vacancies before querying full listings.
- Compare the volume of B2B contracts versus permanent employment across different seniority levels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justjoin-it/offer-facets" \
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
| `employment_types` | array<string> | No | Employment types. |
| `experience_levels` | array<string> | No | Experience levels. |
| `keyword` | string | No | Free-text search over titles, skills and company names. |
| `keyword_type` | string | No | What `keyword` matches; default any. Needs keyword. |
| `languages` | array<string> | No | Required language codes (pl, en, de, ...). |
| `min_salary` | number | No | Minimum monthly salary in PLN. |
| `published_since_days` | number | No | Only offers published within the last N days. |
| `with_salary` | boolean | No | Only offers that post a salary. |
| `working_times` | array<string> | No | Working times. |
| `workplace_types` | array<string> | No | Remote eligibility (the API's remoteWorkOptions). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "count": 2281,
      "key": "data"
    }
  ],
  "employment_types": [
    {
      "count": 16885,
      "key": "b2b"
    }
  ],
  "experience_levels": [
    {
      "count": 53,
      "key": "intern"
    }
  ],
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
    "published_since_days": null,
    "with_salary": null,
    "working_times": null,
    "workplace_types": null
  },
  "languages": [
    {
      "count": 3949,
      "key": "pl"
    }
  ],
  "observed_at_ms": 1798441610947,
  "published_since_days": [
    {
      "count": 110,
      "key": "1"
    }
  ],
  "source": "justjoin.it",
  "source_url": "https://justjoin.it/api/candidate-api/offers/facets/count?sortBy=publishedAt&orderBy=descending",
  "working_times": [
    {
      "count": 17452,
      "key": "full_time"
    }
  ],
  "workplace_types": [
    {
      "count": 1026,
      "key": "office"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].key` | Job category identifier, such as data or pm. |
| `categories[].count` | Number of matching offers available within this category. |
| `employment_types[].key` | Contract type identifier, such as b2b, permanent, or mandate_contract. |
| `employment_types[].count` | Number of matching offers offering this contract type. |
| `experience_levels[].key` | Seniority level identifier, such as intern, junior, or mid. |
| `experience_levels[].count` | Number of matching offers at this experience level. |
| `workplace_types[].key` | Work arrangement identifier, such as office, hybrid, or remote. |
| `languages[].key` | Language requirement code, such as pl, en, or de. |
| `published_since_days[].key` | Recency threshold in days, formatted as a string. |
| `observed_at_ms` | Unix timestamp in milliseconds when the facet counts were captured. |

### Notes

- Certain parameters have dependencies: city_radius_km requires city, and keyword_type requires keyword.
- Category slugs can be discovered using [justjoin-it/job-categories](job-categories.md).
- To retrieve the individual job records matching these facet totals, query [justjoin-it/search-offers](search-offers.md).
- Data comes from Just Join IT and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justjoin-it/offer-facets.json`](../../../catalog/models/justjoin-it/offer-facets.json) · Store page: https://www.sandbase.ai/model/justjoin-it/offer-facets
