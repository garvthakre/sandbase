# Freep interim assignments Assignment Stats API: pricing, parameters and code examples

`freep-nl/assignment-stats` · data API · Freep interim assignments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/freep-interim-assignments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=freep-nl%2Fassignment-stats#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull annual interim assignment statistics by segment and year. Review monthly posting volumes alongside maximum hourly rate distribution brackets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Fassignment-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Fassignment-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "freep-nl/assignment-stats", "segment": "ICT Informatievoorziening", "year": 2010}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('freep-nl/assignment-stats', {'segment': 'ICT Informatievoorziening', 'year': 2010})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("freep-nl/assignment-stats", {
  "segment": "ICT Informatievoorziening",
  "year": 2010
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
	result, err := c.Run(ctx, "freep-nl/assignment-stats", sandbase.Params{
		"segment": "ICT Informatievoorziening",
		"year": 2010,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/freep-nl/assignment-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | Calendar year, e.g. 2023. The site answered empty for 2025 and 2026 on 2026-09-22; an empty year is a successful empty result.  |
| `segment` | string | yes | Exact segment (category) name as the site spells it, e.g. `ICT Informatievoorziening`, `Juridisch`, `Financieel Economisch` (24 values; the `available_segments` facet of list_assignments lists them with counts).…  |

## Details

This API returns annual statistics for interim assignments on Freep within a specified sector, detailing monthly posting volumes and hourly rate distributions. It requires an exact segment name and a calendar year to generate the report. Queries return historical volume trends alongside the spread of maximum hourly rates across predefined euro brackets.

### Use cases

- Analyze month-over-month interim assignment volumes for specific sectors like ICT or legal services.
- Evaluate typical contractor rate bands within a segment to benchmark freelance project budgets.
- Track year-over-year market demand shifts across specialized public and private sector categories.
- Verify the historical availability of high-rate versus undisclosed-rate contracts in a given domain.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/freep-nl/assignment-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"segment": "ICT Informatievoorziening", "year": 2010}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `segment` | string | Yes | Exact segment (category) name as the site spells it, e.g. `ICT Informatievoorziening`, `Juridisch`, `Financieel Economisch` (24 values; the `available_segments` facet of list_assignments lists them with counts). Matched case-insensitively after trimming. Required: the statistics endpoints answer empty without a segment. |
| `year` | number | Yes | Calendar year, e.g. 2023. The site answered empty for 2025 and 2026 on 2026-09-22; an empty year is a successful empty result. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "monthly_counts": [],
  "monthly_url": "https://api.freep.nl/v1/stats/assignments?segment=ICT+Informatievoorziening&year=2010",
  "observed_at_ms": 1798473100100,
  "rate_buckets": [],
  "rates_url": "https://api.freep.nl/v1/stats/assignments/rates?segment=ICT+Informatievoorziening&year=2010",
  "segment": "ICT Informatievoorziening",
  "total_entries": 0,
  "year": 2010
}
```

### Response fields

| Field | Meaning |
|---|---|
| `monthly_counts` | List of monthly assignment counts recorded for the specified segment and year. |
| `monthly_url` | The source API URL queried for monthly assignment volume statistics. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was retrieved. |
| `rate_buckets` | List of rate ranges in euros showing the distribution of maximum hourly rates across assignments. |
| `rates_url` | The source API URL queried for the rate bracket distribution data. |
| `segment` | The category name for which statistics are reported, matching the queried segment. |
| `total_entries` | Total number of assignments included in the statistical sample for the year. |
| `year` | The calendar year analyzed in the response. |

### Notes

- The `segment` parameter is required; valid segment names and current totals can be retrieved using [freep-nl/list-assignments](list-assignments.md).
- Queries for recognized segments during years with no logged activity return a 200 response with empty arrays for `monthly_counts` and `rate_buckets`.
- Submitting an unrecognized segment name results in a `not_found` response.
- Data comes from Freep interim assignments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/freep-nl/assignment-stats.json`](../../../catalog/models/freep-nl/assignment-stats.json) · Store page: https://www.sandbase.ai/model/freep-nl/assignment-stats
