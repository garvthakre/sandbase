# National Labor Relations Board Search Cases API: pricing, parameters and code examples

`nlrb/search-cases` · data API · National Labor Relations Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-labor-relations-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nlrb%2Fsearch-cases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding NLRB cases involving a specific company, union, or case number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nlrb%2Fsearch-cases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nlrb%2Fsearch-cases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nlrb/search-cases", "query": "starbucks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nlrb/search-cases', {'query': 'starbucks'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nlrb/search-cases", {
  "query": "starbucks"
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
	result, err := c.Run(ctx, "nlrb/search-cases", sandbase.Params{
		"query": "starbucks",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nlrb/search-cases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index (default 0).  |
| `limit` | number |  | Maximum cases to return from the page (default 20, max 50).  |
| `query` | string | yes | Employer name, union name, or case number to search for (for example 'starbucks').  |
| `continuation` | string |  | Opaque page cursor from a previous call.  |

## Details

This API searches National Labor Relations Board (NLRB) records for unfair labor practice and union representation cases. It accepts search keywords such as an employer name, union name, or case number alongside pagination parameters. It returns matching case listings including docket numbers, filing dates, regional assignments, and status details.

### Use cases

- Track ongoing unfair labor practice charges filed against a specific employer.
- Monitor union representation petitions (RC, RM, RD) filed in a specific region or company.
- Locate official NLRB case numbers to retrieve full docket records.
- Screen an organization's labor relations history prior to an acquisition or partnership.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nlrb/search-cases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "starbucks"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque page cursor from a previous call. |
| `limit` | number | No | Maximum cases to return from the page (default 20, max 50). |
| `page` | number | No | Zero-based page index (default 0). |
| `query` | string | Yes | Employer name, union name, or case number to search for (for example 'starbucks'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "1",
  "has_next_page": true,
  "items": [
    {
      "case_name": "Starbucks Corporation",
      "case_number": "03-CA-402039",
      "case_url": "https://www.nlrb.gov/case/03-CA-402039",
      "date_filed": "December 23, 2026",
      "location": "Clifton Park, NY",
      "region_assigned": "Region 03, Buffalo, New York",
      "status": "Open"
    }
  ],
  "page": 0,
  "query": "starbucks"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque string cursor used to fetch the next set of paginated results. |
| `has_next_page` | A boolean indicating whether additional result pages are available. |
| `items[].case_name` | The party or employer name associated with the NLRB case filing. |
| `items[].case_number` | The official NLRB docket number identifying the case and proceeding type. |
| `items[].case_url` | The direct URL to the case page on the official NLRB website. |
| `items[].date_filed` | The date the case was filed, formatted as 'Month Day, Year'. |
| `items[].location` | The city and state where the incident or petition occurred. |
| `items[].region_assigned` | The NLRB regional office number and location handling the case. |
| `items[].status` | The current disposition status of the case, such as 'Open'. |
| `page` | The zero-based page index of the returned results. |

### Notes

- The 'limit' parameter defaults to 20 cases per page and accepts a maximum value of 50.
- Pagination can be controlled either by passing the zero-based 'page' integer or using the 'continuation' cursor string from the previous response.
- Use the 'case_number' from the response to look up full case details with [nlrb/get-case](get-case.md).
- Data comes from National Labor Relations Board and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nlrb/search-cases.json`](../../../catalog/models/nlrb/search-cases.json) · Store page: https://www.sandbase.ai/model/nlrb/search-cases
