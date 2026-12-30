# Paycom career pages Board API: pricing, parameters and code examples

`paycomonline/board` · data API · Paycom career pages · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/paycom-career-pages.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=paycomonline%2Fboard#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here with the employer's clientkey or a pasted paycomonline.net recruitment URL, to get the filter ids search accepts and to check the board exists.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=paycomonline%2Fboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=paycomonline%2Fboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "paycomonline/board", "clientkey": "870330F1FA6B5B9A3317D134FFAF1355"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('paycomonline/board', {'clientkey': '870330F1FA6B5B9A3317D134FFAF1355'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("paycomonline/board", {
  "clientkey": "870330F1FA6B5B9A3317D134FFAF1355"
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
	result, err := c.Run(ctx, "paycomonline/board", sandbase.Params{
		"clientkey": "870330F1FA6B5B9A3317D134FFAF1355",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/paycomonline/board` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted employer recruitment URL on paycomonline.net that carries the clientkey: .../v4/ats/web.php/jobs?clientkey=..., .../v4/ats/web.php/portal/{clientkey}/career-page or .../portal/{clientkey}/jobs/{job_id}.…  |
| `clientkey` | string |  | The employer's 32-hex Paycom job-board key, i.e. the {clientkey} in https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/career-page or ?clientkey=. Exactly one of clientkey or url. Pattern: ^[0-9A-Fa-f]{32}$.  |

## Details

This endpoint returns structural metadata and current opening summaries for an employer's Paycom career board, including the company name, total job count, available locations, and supported search filter values. It requires either a 32-character hexadecimal employer client key or a valid Paycom career portal URL.

### Use cases

- Verify that an employer's Paycom career portal exists and is actively listing open positions.
- Retrieve valid category, position type, and location IDs prior to querying the search endpoint.
- Monitor high-level changes in an organization's total open position count and title catalog over time.
- Normalize employer career page URLs down to standard company identifiers and client keys.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/paycomonline/board" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"clientkey": "870330F1FA6B5B9A3317D134FFAF1355"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `clientkey` | string | No | The employer's 32-hex Paycom job-board key, i.e. the {clientkey} in https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/career-page or ?clientkey=. Exactly one of clientkey or url. Pattern: ^[0-9A-Fa-f]{32}$. |
| `url` | string | No | A pasted employer recruitment URL on paycomonline.net that carries the clientkey: .../v4/ats/web.php/jobs?clientkey=..., .../v4/ats/web.php/portal/{clientkey}/career-page or .../portal/{clientkey}/jobs/{job_id}. Exactly one of clientkey or url. Pattern: ^https?://(www\.)?paycomonline\.net/v4/ats/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "career_page_url": "https://www.paycomonline.net/v4/ats/web.php/portal/870330F1FA6B5B9A3317D134FFAF1355/career-page",
  "clientkey": "870330F1FA6B5B9A3317D134FFAF1355",
  "company_name": "CENTER FOR FAMILY REPRESENTATION",
  "filters": {
    "categories": [
      {
        "id": "99204",
        "label": "Accounting"
      }
    ],
    "education_levels": [
      {
        "id": "13470",
        "label": "None"
      }
    ],
    "other_filters": [
      {
        "id": "H",
        "label": "Hot Jobs"
      }
    ],
    "position_types": [
      {
        "id": "16016",
        "label": "Contractor"
      }
    ],
    "shift_types": [],
    "travel_types": [],
    "work_environments": [
      {
        "id": "R",
        "label": "Fully Remote"
      }
    ]
  },
  "job_count": 7,
  "job_titles": [
    "Internal Legal Counsel"
  ],
  "locations": [
    {
      "id": "locationId-19550",
      "label": "Manhattan - New York, NY 10013"
    }
  ],
  "observed_at_ms": 1798442266705,
  "source": "paycomonline.net"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company_name` | The official display name of the employer hosting the job board. |
| `clientkey` | The 32-character hexadecimal identifier corresponding to the employer. |
| `job_count` | The total number of open positions currently listed on this board. |
| `job_titles[]` | A sample list of active job titles available on the employer's board. |
| `filters.categories[].id` | The unique numeric string ID for a department or job category used to filter search queries. |
| `filters.work_environments[].id` | The code representing the workplace model, such as 'R' for Fully Remote or 'H' for Hybrid. |
| `locations[].id` | The prefixed location identifier, such as 'locationId-19550', corresponding to a specific physical office or region. |
| `observed_at_ms` | The timestamp indicating when the board metadata was retrieved, represented in Unix milliseconds. |

### Notes

- Requests must provide exactly one parameter: either a 32-hex `clientkey` or a full Paycom recruitment `url`.
- Filter arrays such as `shift_types` or `travel_types` will return empty if the employer does not configure or use them.
- Use the returned filter and location IDs to query specific openings with [paycomonline/search](search.md), or view geospatial placement using [paycomonline/job-map](job-map.md).
- Data comes from Paycom career pages and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/paycomonline/board.json`](../../../catalog/models/paycomonline/board.json) · Store page: https://www.sandbase.ai/model/paycomonline/board
