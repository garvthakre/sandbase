# US OMB OIRA Regulatory Review List Agency Summary API: pricing, parameters and code examples

`reginfo/list-agency-summary` · data API · US OMB OIRA Regulatory Review · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-omb-oira-regulatory-review.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reginfo%2Flist-agency-summary#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Getting a breakdown of which federal agencies have the most rules pending OIRA review or completed in the last 30 days.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reginfo%2Flist-agency-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reginfo%2Flist-agency-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reginfo/list-agency-summary"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reginfo/list-agency-summary', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reginfo/list-agency-summary", {});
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
	result, err := c.Run(ctx, "reginfo/list-agency-summary", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reginfo/list-agency-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum agency codes to return (default 25).  |
| `status` | string |  | Feed to summarize: pending (default) or completed_30d.  |

## Details

This API returns aggregate counts of regulatory reviews submitted to the Office of Information and Regulatory Affairs (OIRA), grouped by four-digit federal agency code. It accepts optional parameters to filter by review status and limit the number of agency summaries returned.

### Use cases

- Identify which federal agencies currently have the highest volume of rules pending OIRA review.
- Track the volume of economically significant regulations under review across different agencies.
- Monitor regulatory throughput by viewing review completions across agencies over the past 30 days.
- Display agency-level workload summaries on policy and regulatory tracking dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reginfo/list-agency-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum agency codes to return (default 25). |
| `status` | string | No | Feed to summarize: pending (default) or completed_30d. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "agency_code": "0910",
      "economically_significant_count": 0,
      "rule_count": 10
    }
  ],
  "run_date": "2026-12-28",
  "source_url": "https://www.reginfo.gov/public/do/XMLViewFileAction?f=EO_RULES_UNDER_REVIEW.xml",
  "status": "pending",
  "total_rules": 172
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of summary records grouped by federal agency. |
| `items[].agency_code` | The four-digit numeric identifier for the federal agency. |
| `items[].economically_significant_count` | The number of rules under review for this agency designated as economically significant. |
| `items[].rule_count` | The total number of rules associated with this agency in the selected feed. |
| `run_date` | The snapshot date when the summary data was compiled, formatted as YYYY-MM-DD. |
| `source_url` | The direct URL to the source XML feed on reginfo.gov used to generate the summary. |
| `status` | The review status summarized in the response, either 'pending' or 'completed_30d'. |
| `total_rules` | The aggregate count of all rules across all agencies in the selected status. |

### Notes

- The 'status' parameter defaults to 'pending' if omitted; set it to 'completed_30d' to aggregate reviews finalized in the last 30 days.
- The 'limit' parameter caps the number of agency summaries returned, with a default value of 25.
- To inspect individual regulations rather than agency-level aggregates, use [reginfo/list-pending-reviews](list-pending-reviews.md) or [reginfo/list-completed-reviews](list-completed-reviews.md).
- Data comes from US OMB OIRA Regulatory Review and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reginfo/list-agency-summary.json`](../../../catalog/models/reginfo/list-agency-summary.json) · Store page: https://www.sandbase.ai/model/reginfo/list-agency-summary
