# European Medicines Agency Applications API: pricing, parameters and code examples

`ema-europa-eu/applications` · data API · European Medicines Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-medicines-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ema-europa-eu%2Fapplications#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List applications for new human medicines under evaluation by EMA's CHMP, from EMA's monthly list: INN or common name, substance type, EMA product number, start of evaluation and flags for orphan, accelerated…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fapplications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fapplications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ema-europa-eu/applications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ema-europa-eu/applications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ema-europa-eu/applications", {});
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
	result, err := c.Run(ctx, "ema-europa-eu/applications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ema-europa-eu/applications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `month` | string |  | Month of the list, YYYY-MM; defaults to the latest. A month without a spreadsheet list is not_found. Pattern: ^[0-9]{4}-[0-9]{2}$.  |
| `query` | string |  | Words that must all appear, case-insensitive, in the INN, therapeutic area (lists before 2025) or product number, e.g. abatacept.  |
| `cursor` | string |  | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$.  |
| `orphan` | boolean |  | true: only designated orphan medicines.  |
| `ema_product_number` | string |  | Only this application, e.g. EMEA/H/C/006877. Not on the list is not_found. Pattern: ^EMEA/[HV]/C/[0-9]{6}$.  |

## Details

This API lists applications for new human medicines currently under evaluation by the European Medicines Agency's Committee for Medicinal Products for Human Use (CHMP). It returns product identifiers, international nonproprietary names (INN), substance classifications, evaluation timelines, and regulatory flags such as orphan or accelerated assessment status. Requests accept optional filters for specific product numbers, search terms, orphan designations, and historical report months dating back to February 2021.

### Use cases

- Track new human pharmaceutical submissions currently undergoing initial scientific review at the EMA.
- Identify pending applications that hold priority designations such as PRIME or accelerated assessment.
- Monitor upcoming generic, hybrid, and biosimilar applications under review for specific active substances.
- Analyze historical monthly pipelines to inspect evaluation start dates and clock-stop restarts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ema-europa-eu/applications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$. |
| `ema_product_number` | string | No | Only this application, e.g. EMEA/H/C/006877. Not on the list is not_found. Pattern: ^EMEA/[HV]/C/[0-9]{6}$. |
| `limit` | number | No | Limit. |
| `month` | string | No | Month of the list, YYYY-MM; defaults to the latest. A month without a spreadsheet list is not_found. Pattern: ^[0-9]{4}-[0-9]{2}$. |
| `orphan` | boolean | No | true: only designated orphan medicines. |
| `query` | string | No | Words that must all appear, case-insensitive, in the INN, therapeutic area (lists before 2025) or product number, e.g. abatacept. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "license": {
    "attribution": "Source: European Medicines Agency (EMA), https://www.ema.europa.eu. Reproduced under EMA's legal notice, which requires EMA to be acknowledged as the source:...",
    "name": "EMA legal notice",
    "url": "https://www.ema.europa.eu/en/about-us/about-website/legal-notice"
  },
  "month": "2026-12",
  "next_cursor": "10",
  "observed_at_ms": 1798473309055,
  "records": [
    {
      "accelerated_assessment": false,
      "ema_product_number": "EMEA/H/C/007032",
      "generic_hybrid_or_biosimilar": true,
      "inn": "Abatacept",
      "open": false,
      "orphan": false,
      "prime": false,
      "restarted_after_questions": null,
      "reverted_to_standard_timetable": null,
      "start_of_evaluation": "2026-10-01",
      "substance_type": "Biologicals",
      "therapeutic_area": null
    }
  ],
  "source_updated_at": "2026-12-09",
  "source_url": "https://www.ema.europa.eu/en/documents/report/applications-new-human-medicines-under-evaluation-december-2026_en.xlsx",
  "total_matching": 100,
  "withheld_fields": [
    "indication_summary"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `month` | The report month represented by the dataset in YYYY-MM format. |
| `next_cursor` | The numeric pagination cursor to supply in the next request to fetch the subsequent page of records. |
| `total_matching` | The total number of application records matching the requested query and filter parameters. |
| `records[].ema_product_number` | The unique EMA procedural identifier for the medicine application, such as EMEA/H/C/007032. |
| `records[].inn` | The International Nonproprietary Name or common active substance name for the medicine. |
| `records[].substance_type` | The scientific category of the substance, such as Biologicals or Chemicals. |
| `records[].start_of_evaluation` | The ISO 8601 date (YYYY-MM-DD) when the CHMP formally began its evaluation procedure. |
| `records[].restarted_after_questions` | The ISO 8601 date (YYYY-MM-DD) when the evaluation procedure resumed following an applicant response to questions, or null if not applicable. |
| `records[].orphan` | Boolean flag indicating whether the medicine holds an active orphan designation. |
| `records[].generic_hybrid_or_biosimilar` | Boolean flag indicating whether the submission is categorized as a generic, hybrid, or biosimilar application. |

### Notes

- Paginate through result sets by passing the numeric string from `next_cursor` into the `cursor` request parameter alongside identical filter values.
- The `month` filter requires a YYYY-MM string corresponding to published EMA spreadsheet releases dating back to 2021-02; months without published lists return a not_found error.
- Indication summaries are withheld by default, and therapeutic areas are generally null for lists published from 2025 onward.
- To track medicines after the evaluation concludes with a CHMP recommendation, consult [ema-europa-eu/opinions](opinions.md) or [ema-europa-eu/medicines](medicines.md).
- Data comes from European Medicines Agency and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ema-europa-eu/applications.json`](../../../catalog/models/ema-europa-eu/applications.json) · Store page: https://www.sandbase.ai/model/ema-europa-eu/applications
