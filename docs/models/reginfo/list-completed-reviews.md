# US OMB OIRA Regulatory Review List Completed Reviews API: pricing, parameters and code examples

`reginfo/list-completed-reviews` · data API · US OMB OIRA Regulatory Review · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-omb-oira-regulatory-review.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reginfo%2Flist-completed-reviews#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking recently concluded OIRA reviews, decisions (Consistent without Change, Consistent with Change, Withdrawn), completion dates, and major-rule status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reginfo%2Flist-completed-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reginfo%2Flist-completed-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reginfo/list-completed-reviews"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reginfo/list-completed-reviews', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reginfo/list-completed-reviews", {});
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
	result, err := c.Run(ctx, "reginfo/list-completed-reviews", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reginfo/list-completed-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional historical calendar year (2009-2025); overrides window.  |
| `limit` | number |  | Maximum completed reviews to return (default 25).  |
| `query` | string |  | Optional case-insensitive title or RIN substring filter.  |
| `window` | string |  | Time window when year is omitted: 30d (last 30 days, default) or ytd (year to date).  |
| `decision` | string |  | Optional OIRA decision substring filter (e.g. Consistent with Change, Withdrawn).  |
| `agency_code` | string |  | Optional 4-digit federal agency code filter.  |

## Details

This API returns completed OMB OIRA Executive Order 12866 regulatory reviews, detailing review outcomes, completion dates, and rule classifications. By default, it queries reviews concluded within the last 30 days, but it can also return year-to-date data or historical data for a specified calendar year. Requests accept optional filters such as agency code, decision type, and text search strings.

### Use cases

- Checking whether recently concluded regulatory reviews were approved with changes or withdrawn.
- Auditing an agency's finalized regulatory actions across a specific historical calendar year.
- Monitoring when a specific regulation identified by its RIN completes review.
- Filtering concluded reviews to identify rules flagged as major or economically significant.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reginfo/list-completed-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_code` | string | No | Optional 4-digit federal agency code filter. |
| `decision` | string | No | Optional OIRA decision substring filter (e.g. Consistent with Change, Withdrawn). |
| `limit` | number | No | Maximum completed reviews to return (default 25). |
| `query` | string | No | Optional case-insensitive title or RIN substring filter. |
| `window` | string | No | Time window when year is omitted: 30d (last 30 days, default) or ytd (year to date). |
| `year` | number | No | Optional historical calendar year (2009-2025); overrides window. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "agency_code": "0348",
      "date_completed": "2026-12-03",
      "date_published": null,
      "date_received": "2025-12-01",
      "decision": "Consistent with Change",
      "economically_significant": "No",
      "major": "No",
      "rin": "0348-AB93",
      "stage": "Interim Final Rule",
      "title": "American Security Drone Act of 2023; Unmanned Aircraft System List of Associated Elements"
    }
  ],
  "run_date": "2026-12-28",
  "source_url": "https://www.reginfo.gov/public/do/XMLViewFileAction?f=EO_RULE_COMPLETED_30_DAYS.xml",
  "total": 115
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].agency_code` | The four-digit federal agency identifier responsible for the rulemaking. |
| `items[].rin` | The Regulation Identifier Number (RIN) associated with the rule. |
| `items[].title` | The title of the regulatory action. |
| `items[].stage` | The rulemaking stage of the submission, such as Proposed Rule or Final Rule. |
| `items[].decision` | The OIRA review outcome, such as Consistent with Change or Withdrawn. |
| `items[].date_received` | The date OIRA received the rule for review, formatted as YYYY-MM-DD. |
| `items[].date_completed` | The date OIRA concluded its review, formatted as YYYY-MM-DD. |
| `items[].major` | Whether the action is classified as a major rule, indicated as Yes or No. |
| `total` | Total number of completed regulatory reviews matching the request criteria. |

### Notes

- Providing a `year` parameter (available for 2009 through 2025) overrides any value set in `window`.
- The default response size is 25 items unless configured with the `limit` parameter.
- To view active regulatory reviews rather than concluded ones, use [reginfo/list-pending-reviews](list-pending-reviews.md), or look up a single action directly with [reginfo/get-review-by-rin](get-review-by-rin.md).
- Data comes from US OMB OIRA Regulatory Review and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reginfo/list-completed-reviews.json`](../../../catalog/models/reginfo/list-completed-reviews.json) · Store page: https://www.sandbase.ai/model/reginfo/list-completed-reviews
