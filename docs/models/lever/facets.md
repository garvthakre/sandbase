# Lever job boards Facets API: pricing, parameters and code examples

`lever/facets` · data API · Lever job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lever-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lever%2Ffacets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Before filtering with `postings`, to learn which departments, teams and locations a company's board actually uses and how many openings each has.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lever%2Ffacets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lever%2Ffacets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lever/facets", "company": "leverdemo-8"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lever/facets', {'company': 'leverdemo-8'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lever/facets", {
  "company": "leverdemo-8"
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
	result, err := c.Run(ctx, "lever/facets", sandbase.Params{
		"company": "leverdemo-8",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lever/facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `region` | string |  | Lever data center hosting the board.  |
| `company` | string | yes | Board slug (the <company> in https://jobs.lever.co/<company>). Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$.  |

## Details

Returns available filter values and corresponding job counts for a company's Lever job board. It requires the company's board slug and accepts an optional data center region.

### Use cases

- Discover exact department and location names before querying for specific job listings.
- Display dynamic filter menus with active posting counts on a custom job search portal.
- Monitor how a company's hiring volume is distributed across departments and workplace types.
- Track the total number of open job requisitions across a company over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lever/facets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "leverdemo-8"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | Yes | Board slug (the <company> in https://jobs.lever.co/<company>). Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$. |
| `region` | string | No | Lever data center hosting the board. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "all_locations": [
    {
      "count": 78,
      "value": "Bay Area, CA"
    }
  ],
  "api_url": "https://api.lever.co/v0/postings/leverdemo-8?mode=json",
  "board_url": "https://jobs.lever.co/leverdemo-8",
  "commitments": [
    {
      "count": 141,
      "value": "Full Time"
    }
  ],
  "company": "leverdemo-8",
  "countries": [
    {
      "count": 302,
      "value": "US"
    }
  ],
  "departments": [
    {
      "count": 235,
      "value": "Customer Success"
    }
  ],
  "levels": [],
  "locations": [
    {
      "count": 72,
      "value": "Bay Area, CA"
    }
  ],
  "observed_at_ms": 1798436632401,
  "region": "us",
  "teams": [
    {
      "count": 73,
      "value": "Customer Enablement"
    }
  ],
  "total_postings": 430,
  "workplace_types": [
    {
      "count": 340,
      "value": "unspecified"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company` | The unique slug identifying the Lever job board. |
| `total_postings` | Total number of open job postings currently listed on the board. |
| `departments[].value` | Exact department name accepted as a filter by the postings endpoint. |
| `departments[].count` | Number of open postings assigned to this department. |
| `locations[].value` | Primary location name for the job postings. |
| `all_locations[].value` | Location name listed across both primary and secondary job locations. |
| `commitments[].value` | Employment type string, such as Full Time or Full-Time Remote. |
| `workplace_types[].value` | Workplace arrangement category, such as remote, onsite, or unspecified. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the board's facet data was generated. |

### Notes

- The `company` parameter must match the slug in the board URL (`https://jobs.lever.co/<company>`).
- Filter strings returned in these lists can be passed directly into [lever/postings](postings.md) to fetch matching jobs.
- Categories with no active openings return an empty array (for example, `levels`).
- Data comes from Lever job boards and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lever/facets.json`](../../../catalog/models/lever/facets.json) · Store page: https://www.sandbase.ai/model/lever/facets
