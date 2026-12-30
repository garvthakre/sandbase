# US OMB OIRA Regulatory Review Get Review by Rin API: pricing, parameters and code examples

`reginfo/get-review-by-rin` · data API · US OMB OIRA Regulatory Review · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-omb-oira-regulatory-review.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reginfo%2Fget-review-by-rin#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Look up OMB OIRA regulatory review records and status using a Regulation Identifier Number, with an optional year to retrieve historical review data.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reginfo%2Fget-review-by-rin#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reginfo%2Fget-review-by-rin#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reginfo/get-review-by-rin", "rin": "0331-AA10"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reginfo/get-review-by-rin', {'rin': '0331-AA10'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reginfo/get-review-by-rin", {
  "rin": "0331-AA10"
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
	result, err := c.Run(ctx, "reginfo/get-review-by-rin", sandbase.Params{
		"rin": "0331-AA10",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reginfo/get-review-by-rin` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rin` | string | yes | Federal Regulation Identifier Number (e.g. 0331-AA10).  |
| `year` | number |  | Optional historical completed-reviews year (2009-2025). When omitted, searches current pending reviews.  |

## Details

This API retrieves US OMB OIRA Executive Order 12866 regulatory review records associated with a specific Regulation Identifier Number (RIN). It requires a valid RIN string and accepts an optional historical year to search completed reviews rather than active pending reviews.

### Use cases

- Track the progress and final decision of a specific federal regulation undergoing OIRA review.
- Check whether a rule was classified as economically significant or major prior to publication.
- Verify the timeline between when OIRA received a regulatory action and when the review was completed.
- Audit historical review stages for a regulation that went through multiple revisions in a given year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reginfo/get-review-by-rin" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rin": "0331-AA10", "year": 2025}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `rin` | string | Yes | Federal Regulation Identifier Number (e.g. 0331-AA10). |
| `year` | number | No | Optional historical completed-reviews year (2009-2025). When omitted, searches current pending reviews. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "items": [
    {
      "agency_code": "0331",
      "date_completed": "2025-12-02",
      "date_published": null,
      "date_received": "2025-08-11",
      "decision": "Consistent with Change",
      "economically_significant": "No",
      "major": "Yes",
      "rin": "0331-AA10",
      "stage": "Final Rule",
      "title": "Removal of National Environmental Policy Act Implementing Regulations"
    }
  ],
  "rin": "0331-AA10",
  "source_url": "https://www.reginfo.gov/public/do/XMLViewFileAction?f=EO_RULE_COMPLETED_2025.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of review records returned matching the requested RIN and year filter. |
| `items[].agency_code` | Four-digit numerical identifier representing the federal agency submitting the rule. |
| `items[].date_completed` | Date on which OIRA concluded its review, formatted as YYYY-MM-DD, or null if still pending. |
| `items[].date_received` | Date on which OIRA officially received the regulatory package from the agency, formatted as YYYY-MM-DD. |
| `items[].decision` | Final outcome determination issued by OIRA, such as 'Consistent with Change'. |
| `items[].economically_significant` | Flag indicating whether the rule meets the economic significance threshold ('Yes' or 'No'). |
| `items[].major` | Flag indicating whether the regulation qualifies as a major rule under the Congressional Review Act ('Yes' or 'No'). |
| `items[].stage` | Rulemaking phase evaluated during the review, such as 'Proposed Rule', 'Interim Final Rule', or 'Final Rule'. |
| `items[].title` | Official title of the federal regulation under review. |
| `source_url` | Direct URL to the government XML data source used to generate the response. |

### Notes

- Omitting the optional 'year' parameter restricts the search to currently pending reviews; specify a year between 2009 and 2025 to search historical completed reviews.
- The 'rin' parameter must follow the standard federal format, typically four digits, a hyphen, and four alphanumeric characters (e.g., '0331-AA10').
- To browse broader regulatory review queues without filtering by a single RIN, use [reginfo/list-pending-reviews](list-pending-reviews.md) or [reginfo/list-completed-reviews](list-completed-reviews.md).
- Data comes from US OMB OIRA Regulatory Review and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reginfo/get-review-by-rin.json`](../../../catalog/models/reginfo/get-review-by-rin.json) · Store page: https://www.sandbase.ai/model/reginfo/get-review-by-rin
