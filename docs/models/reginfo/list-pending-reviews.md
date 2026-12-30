# US OMB OIRA Regulatory Review List Pending Reviews API: pricing, parameters and code examples

`reginfo/list-pending-reviews` · data API · US OMB OIRA Regulatory Review · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-omb-oira-regulatory-review.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reginfo%2Flist-pending-reviews#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking pending US federal rules under OIRA review, filterable by 4-digit agency code, rulemaking stage, economic significance, or title keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reginfo%2Flist-pending-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reginfo%2Flist-pending-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reginfo/list-pending-reviews"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reginfo/list-pending-reviews', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reginfo/list-pending-reviews", {});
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
	result, err := c.Run(ctx, "reginfo/list-pending-reviews", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reginfo/list-pending-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum pending reviews to return (default 25).  |
| `query` | string |  | Optional case-insensitive title or RIN substring filter.  |
| `stage` | string |  | Optional rulemaking stage substring filter (e.g. Proposed Rule, Final Rule).  |
| `agency_code` | string |  | Optional 4-digit federal agency code filter (e.g. 0575, 2060).  |
| `economically_significant` | boolean |  | Optional filter for economically significant rules.  |

## Details

This API returns a list of US federal regulatory actions currently pending Executive Order 12866 review by the Office of Information and Regulatory Affairs (OIRA). Requests can be submitted with an empty body or filtered by agency code, rulemaking stage, economic significance, or text query. Results include details such as the Regulation Identifier Number (RIN), review stage, receipt date, and agency code.

### Use cases

- Track regulations submitted by a specific federal agency using its 4-digit agency code.
- Identify economically significant rules currently pending clearance before public issuance.
- Find specific pending regulatory actions by searching for keywords or Regulation Identifier Numbers.
- Monitor regulatory pipeline volume across stages such as Proposed Rule or Final Rule.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reginfo/list-pending-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_code` | string | No | Optional 4-digit federal agency code filter (e.g. 0575, 2060). |
| `economically_significant` | boolean | No | Optional filter for economically significant rules. |
| `limit` | number | No | Maximum pending reviews to return (default 25). |
| `query` | string | No | Optional case-insensitive title or RIN substring filter. |
| `stage` | string | No | Optional rulemaking stage substring filter (e.g. Proposed Rule, Final Rule). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "agency_code": "0575",
      "date_received": "2026-06-17",
      "economically_significant": "No",
      "international_impacts": "No",
      "legal_deadline": "None",
      "rin": "0575-AC86",
      "stage": "Proposed Rule",
      "title": "Implementation of the Multi-Family Housing U.S. Citizenship Requirements"
    }
  ],
  "run_date": "2026-12-28",
  "source_url": "https://www.reginfo.gov/public/do/XMLViewFileAction?f=EO_RULES_UNDER_REVIEW.xml",
  "total": 172
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of regulatory actions currently pending OIRA review. |
| `items[].agency_code` | Four-digit code identifying the federal agency that submitted the rule. |
| `items[].date_received` | Date the regulatory action was received by OIRA, formatted as YYYY-MM-DD. |
| `items[].economically_significant` | Indicates whether the rule meets economic significance thresholds, returned as 'Yes' or 'No'. |
| `items[].rin` | Regulation Identifier Number assigned to the regulatory action. |
| `items[].stage` | Current stage of the rulemaking process, such as 'Proposed Rule' or 'Final Rule'. |
| `items[].title` | Official title of the regulatory action under review. |
| `run_date` | Date when the pending review report was generated, formatted as YYYY-MM-DD. |
| `total` | Total count of pending reviews matching the request parameters. |

### Notes

- The limit parameter controls the maximum number of items returned in the items array and defaults to 25.
- The agency_code parameter expects a 4-digit string, such as '0575' or '2060'.
- To look up historical or concluded actions, use [reginfo/list-completed-reviews](list-completed-reviews.md), or look up a specific rule using [reginfo/get-review-by-rin](get-review-by-rin.md).
- Data comes from US OMB OIRA Regulatory Review and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reginfo/list-pending-reviews.json`](../../../catalog/models/reginfo/list-pending-reviews.json) · Store page: https://www.sandbase.ai/model/reginfo/list-pending-reviews
