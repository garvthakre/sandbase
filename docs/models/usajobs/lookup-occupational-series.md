# USAJOBS federal job announcements Lookup Occupational Series API: pricing, parameters and code examples

`usajobs/lookup-occupational-series` · data API · USAJOBS federal job announcements · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usajobs-federal-job-announcements.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=usajobs%2Flookup-occupational-series#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the series code for an occupation (for example 'nurse' or 'cybersecurity') before searching announcements or summarizing salaries, or the name of a series code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Flookup-occupational-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Flookup-occupational-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "usajobs/lookup-occupational-series", "query": "2210"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('usajobs/lookup-occupational-series', {'query': '2210'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("usajobs/lookup-occupational-series", {
  "query": "2210"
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
	result, err := c.Run(ctx, "usajobs/lookup-occupational-series", sandbase.Params{
		"query": "2210",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/usajobs/lookup-occupational-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Default 25.  |
| `query` | string | yes | A four-digit series code or words in the series title, e.g. 2210 or 'information technology'.  |
| `include_disabled` | boolean |  | Include retired series.  |

## Details

This API searches OPM occupational series codes and titles used across USAJOBS listings. It accepts a search term such as a 4-digit series code or title keyword, along with optional filters for retired series and result limits. It returns matching job series records including their codes, full titles, associated job family codes, and retirement status.

### Use cases

- Look up the 4-digit occupational code for a job title like 'nurse' before filtering job postings.
- Resolve a numeric OPM series code into its official job title and parent job family.
- Retrieve valid occupational series codes to pass into search queries for [usajobs/search-announcements](search-announcements.md).
- Identify whether a specific federal occupational series has been retired.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/usajobs/lookup-occupational-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "2210"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_disabled` | boolean | No | Include retired series. |
| `limit` | number | No | Default 25. |
| `query` | string | Yes | A four-digit series code or words in the series title, e.g. 2210 or 'information technology'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798441216730,
  "series": [
    {
      "code": "2210",
      "disabled": false,
      "job_family": "2200",
      "job_family_name": null,
      "name": "Information Technology Management"
    }
  ],
  "source": "USAJOBS (U.S. Office of Personnel Management), Historic JOA public data API at data.usajobs.gov",
  "total_matches": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `source` | Attribution string identifying the source dataset and authority. |
| `total_matches` | Total count of occupational series records matching the query. |
| `series[]` | List of occupational series records matching the search criteria. |
| `series[].code` | Four-digit string representing the official OPM occupational series code. |
| `series[].name` | Official title of the occupational series. |
| `series[].job_family` | Four-digit string representing the parent OPM job family code. |
| `series[].job_family_name` | Name of the parent job family, or null if not populated. |
| `series[].disabled` | Boolean flag indicating whether the occupational series is retired. |

### Notes

- The `query` parameter accepts either a 4-digit numeric series code or keywords matching words in the series title.
- By default, retired series are omitted; set `include_disabled` to true to include them in the results.
- Result sizes default to 25 items and can be adjusted using the `limit` parameter.
- Use the returned series codes to filter job postings in [usajobs/search-announcements](search-announcements.md) or aggregate pay data in [usajobs/salary-summary](salary-summary.md).
- Data comes from USAJOBS federal job announcements and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/usajobs/lookup-occupational-series.json`](../../../catalog/models/usajobs/lookup-occupational-series.json) · Store page: https://www.sandbase.ai/model/usajobs/lookup-occupational-series
