# Regulations.gov Regulatory Action API: pricing, parameters and code examples

`regulations/regulatory-action` · data API · Regulations.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/regulations-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=regulations%2Fregulatory-action#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

A docket or document carries a RIN and you want the rulemaking's agenda status and timetable.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fregulatory-action#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fregulatory-action#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "regulations/regulatory-action", "rin": "2060-AV51"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('regulations/regulatory-action', {'rin': '2060-AV51'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("regulations/regulatory-action", {
  "rin": "2060-AV51"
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
	result, err := c.Run(ctx, "regulations/regulatory-action", sandbase.Params{
		"rin": "2060-AV51",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/regulations/regulatory-action` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rin` | string | yes | Regulation Identifier Number, `NNNN-XXXX` (e.g. `2060-AV51`). `Not Assigned` is not a RIN. Pattern: ^[0-9]{4}-[A-Z0-9]{4}$.  |

## Details

This API retrieves Unified Agenda details for a single federal rulemaking action using its Regulation Identifier Number (RIN). It returns rule metadata including the current stage, priority classification, major-rule determination, affected CFR parts, legal authorities, and the HTML abstract. It also includes historical and projected timetable entries with corresponding Federal Register citations.

### Use cases

- Look up the current agenda stage and statutory authority for a regulation identified on a docket.
- Verify whether a pending rule is designated as a major rule or Section 3(f)(1) significant action.
- Extract Federal Register volume and page citations for past milestones like NPRMs or Final Rules.
- Identify predecessor, successor, or related RINs connected to an ongoing regulatory initiative.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/regulations/regulatory-action" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rin": "2060-AV51"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `rin` | string | Yes | Regulation Identifier Number, `NNNN-XXXX` (e.g. `2060-AV51`). `Not Assigned` is not a RIN. Pattern: ^[0-9]{4}-[A-Z0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract_html": "<p>This action applies in certain states for which EPA has either disapproved a good neighbor” state implementation plan (SIP) submission under CAA section 1...",
  "cfr": [
    "40 CFR 52"
  ],
  "energy_affected": "Yes",
  "eo13771_designation": null,
  "federalism": "No",
  "government_levels": [
    "Federal"
  ],
  "international_interest": "No",
  "legal_authority": [
    "42 U.S.C. 7401 et seq. Clean Air Act"
  ],
  "legal_deadline": null,
  "major": "Yes",
  "observed_at_ms": 1798476746959,
  "priority_category": "Section 3(f)(1) Significant",
  "publication_period": "202310",
  "regulatory_plan": "No",
  "related_rins": [
    "2060-AV86"
  ],
  "rfa_required": "No",
  "rin": "2060-AV51",
  "rule_stage": "Completed Actions",
  "rule_title": "Federal “Good Neighbor Plan” for the 2015 Ozone National Ambient Air Quality Standards",
  "small_entity": null,
  "timetable": [
    {
      "action": "NPRM",
      "date": "04/06/2022",
      "fr_citation": "87 FR 20036"
    }
  ],
  "unfunded_mandate": [
    "No"
  ],
  "url": "https://api.regulations.gov/v4/regulatoryactions/2060-AV51"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rin` | The eight-character Regulation Identifier Number formatted as four digits, a hyphen, and four alphanumeric characters. |
| `rule_title` | The official title of the regulatory action as published in the Unified Agenda. |
| `rule_stage` | The current stage of rulemaking, such as 'Proposed Rule' or 'Completed Actions'. |
| `priority_category` | The regulatory significance category assigned under executive order guidelines. |
| `major` | A 'Yes' or 'No' string indicating whether the action is classified as a major rule under 5 U.S.C. 804(2). |
| `cfr[]` | List of Code of Federal Regulations titles and parts affected by the regulation. |
| `abstract_html` | The official summary abstract of the regulatory action, provided as raw HTML markup. |
| `timetable[].action` | The publication stage or milestone type, such as 'NPRM', 'Notice', or 'Final Rule'. |
| `timetable[].date` | The milestone publication or target date formatted as MM/DD/YYYY. |
| `timetable[].fr_citation` | The Federal Register volume and page citation for published actions (e.g., '88 FR 36654'). |

### Notes

- The RIN must follow the exact pattern ^[0-9]{4}-[A-Z0-9]{4}$; placeholder values like 'Not Assigned' are invalid.
- Queries with nonexistent RINs return a not_found error, while syntactically valid RINs with unrecognized agency prefixes return invalid_input.
- Contact information for agency rulemakers is omitted from the response.
- To retrieve files and public dockets associated with a rule, use [regulations/docket](docket.md) or [regulations/document](document.md).
- Data comes from Regulations.gov and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/regulations/regulatory-action.json`](../../../catalog/models/regulations/regulatory-action.json) · Store page: https://www.sandbase.ai/model/regulations/regulatory-action
