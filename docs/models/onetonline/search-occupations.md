# O*NET OnLine Search Occupations API: pricing, parameters and code examples

`onetonline/search-occupations` · data API · O*NET OnLine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/o-net-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=onetonline%2Fsearch-occupations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Map a job title ('software engineer', 'RN', 'forklift driver') to its O*NET-SOC occupation code before get_occupation or get_occupation_details, or to see which occupations a title could fall under.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fsearch-occupations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fsearch-occupations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "onetonline/search-occupations", "query": "25B"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('onetonline/search-occupations', {'query': '25B'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("onetonline/search-occupations", {
  "query": "25B"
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
	result, err := c.Run(ctx, "onetonline/search-occupations", sandbase.Params{
		"query": "25B",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/onetonline/search-occupations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum results returned (default 50).  |
| `match` | string |  | 'all' (default) returns every match in relevance order; 'closest' only O*NET's closest matches.  |
| `query` | string | yes | Job title, keyword or O*NET-SOC code, e.g. 'software developer', 'nurse', '15-1252.00'.  |

## Details

This API searches O*NET OnLine occupations by job title, keyword, or O*NET-SOC code. It returns matching occupation codes, titles, relevance rankings, and match classifications based on O*NET's keyword search engine. Requests require a query string and accept optional parameters to limit results or filter for closest matches.

### Use cases

- Map user-entered job titles like 'software engineer' or 'forklift driver' to standard O*NET-SOC occupation codes.
- Resolve partial or exact O*NET-SOC codes to standardized occupation titles.
- Discover related alternative occupations for a given job title or industry keyword.
- Identify which occupations matching a search term qualify for O*NET's Bright Outlook status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/onetonline/search-occupations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "25B"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum results returned (default 50). |
| `match` | string | No | 'all' (default) returns every match in relevance order; 'closest' only O*NET's closest matches. |
| `query` | string | Yes | Job title, keyword or O*NET-SOC code, e.g. 'software developer', 'nurse', '15-1252.00'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "This includes information from O*NET OnLine by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY 4.0 lic...",
  "closest_count": 0,
  "count": 0,
  "license_url": "https://www.onetonline.org/help/license",
  "match": "all",
  "observed_at_ms": 1798441430528,
  "query": "25B",
  "results": [],
  "source_url": "https://www.onetonline.org/find/result?s=25B",
  "total_matches": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | Legal attribution text required for using data sourced from O*NET OnLine and the USDOL/ETA. |
| `closest_count` | The number of matching occupations that O*NET designates as top tier or closest matches. |
| `count` | The total number of occupation items returned in the current response results array. |
| `license_url` | URL pointing to the O*NET OnLine terms of service and license agreement. |
| `match` | The matching mode used for the query, indicating either 'all' results or 'closest' matches. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the search data was fetched. |
| `query` | The original search string, job title, keyword, or code passed into the request. |
| `results` | List of matching occupation objects ordered by O*NET's relevance algorithm. |
| `source_url` | The direct O*NET OnLine website URL corresponding to the keyword search results. |
| `total_matches` | The total count of matching occupations found across the entire database for the query. |

### Notes

- Use the returned O*NET-SOC codes to retrieve full profiles via [onetonline/get-occupation](get-occupation.md) or detailed task breakdowns via [onetonline/get-occupation-details](get-occupation-details.md).
- Queries can be descriptive titles ('nurse'), keywords ('forklift'), or exact SOC codes ('15-1252.00').
- The 'limit' parameter caps the number of items returned, defaulting to 50 if omitted.
- When a query yields no matches, 'results' returns an empty array, and both 'count' and 'total_matches' evaluate to 0.
- Data comes from O*NET OnLine and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/onetonline/search-occupations.json`](../../../catalog/models/onetonline/search-occupations.json) · Store page: https://www.sandbase.ai/model/onetonline/search-occupations
