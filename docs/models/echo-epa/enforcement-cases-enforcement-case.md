# US EPA ECHO Enforcement Cases Enforcement Case API: pricing, parameters and code examples

`echo-epa/enforcement-cases-enforcement-case` · data API · US EPA ECHO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-epa-echo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=echo-epa%2Fenforcement-cases-enforcement-case#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_enforcement_cases or facility_report: what a case was about, who was named, what the settlement required.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fenforcement-cases-enforcement-case#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fenforcement-cases-enforcement-case#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "echo-epa/enforcement-cases-enforcement-case", "case_number": "03-1999-0365"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('echo-epa/enforcement-cases-enforcement-case', {'case_number': '03-1999-0365'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("echo-epa/enforcement-cases-enforcement-case", {
  "case_number": "03-1999-0365"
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
	result, err := c.Run(ctx, "echo-epa/enforcement-cases-enforcement-case", sandbase.Params{
		"case_number": "03-1999-0365",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/echo-epa/enforcement-cases-enforcement-case` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An https://echo.epa.gov/enforcement-case-report?id=... link. Mutually exclusive with case_number. Pattern: ^https?://.  |
| `case_number` | string |  | ICIS case number or activity id, e.g. 03-1999-0365. Give case_number or url. Pattern: ^[A-Za-z0-9_-]{3,40}$.  |

## Details

This API retrieves a detailed civil enforcement case report from the US EPA ECHO system using an ICIS case number or direct report URL. It returns case metadata, summaries, relevant environmental statutes, key milestones, defendants, associated facilities, and settlement details including financial penalties and required actions. It supports federal and state civil cases but rejects criminal enforcement IDs.

### Use cases

- Look up settlement outcomes, including federal penalties and Supplemental Environmental Project (SEP) costs, for a resolved environmental lawsuit.
- Identify specific facilities and Facility Registry Service (FRS) IDs associated with a civil enforcement action.
- Review the chronological enforcement milestones from initial violation referral to final court order.
- Inspect pollutant reduction targets and complying actions mandated by a consent decree.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/echo-epa/enforcement-cases-enforcement-case" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"case_number": "03-1999-0365"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_number` | string | No | ICIS case number or activity id, e.g. 03-1999-0365. Give case_number or url. Pattern: ^[A-Za-z0-9_-]{3,40}$. |
| `url` | string | No | An https://echo.epa.gov/enforcement-case-report?id=... link. Mutually exclusive with case_number. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activity_id": "18704",
  "case_name": "BD OIL GATHERING CORPORATION",
  "case_number": "03-1999-0365",
  "case_report_url": "https://echo.epa.gov/enforcement-case-report?id=03-1999-0365",
  "case_type": "JDC",
  "citations": [],
  "defendants": [
    {
      "name": "BD OIL GATHERING CORPORATION",
      "named_in_complaint": true,
      "named_in_settlement": true
    }
  ],
  "doj_docket": "90-5-1-1-06959",
  "enforcement_type": "Civil Judicial Action",
  "facilities": [
    {
      "city": "MARIETTA",
      "dfr_url": "https://echo.epa.gov/detailed-facility-report?fid=110013718511",
      "naics": [],
      "name": "BD OIL GATHERING CORP INC",
      "no_longer_exists": false,
      "program_ids": [
        {
          "id": "41409",
          "system": "ICIS"
        }
      ],
      "registry_id": "110013718511",
      "sic": [],
      "state": "OH",
      "street": "RR 1 BOX 55P",
      "zip": "457509381"
    }
  ],
  "facility_count": 1,
  "hq_division": "WAT",
  "laws": [
    {
      "law": "CWA",
      "programs": null,
      "sections": "311: Oil and Hazardous Substance Liability"
    }
  ],
  "lead": "EPA",
  "milestones": [
    {
      "date": "1999-09-30",
      "event": "Referred To Dept Of Justice"
    }
  ],
  "multimedia": false,
  "observed_at_ms": 1798442287054,
  "outcome": null,
  "penalties": {
    "collected": 0,
    "compliance_action_cost": 35000,
    "cost_recovery": 0,
    "federal": 11000,
    "sep_cost": 35000,
    "state_local": 0
  },
  "pollutants": [
    {
      "cas_number": null,
      "name": "OIL"
    }
  ],
  "regional_docket": "2:03-0253",
  "relief_sought": "Penalty",
  "settlements": [
    {
      "closed_date": null,
      "compliance_action_cost": 35000,
      "complying_actions": [
        {
          "category": "Direct Environmental Reduction",
          "type": "Migrated Other (Must Describe)"
        }
      ],
      "cost_recovery": 0,
      "entered_date": "2003-06-02",
      "facility_registry_ids": [
        "110013718511"
      ],
      "federal_penalty": 11000,
      "lodged_date": "2003-03-24",
      "name": "BD Oil Gathering Corporation",
      "number": "1",
      "pollutant_reductions": [
        {
          "annual_amount": 92,
          "from_sep": false,
          "media": "Water",
          "pollutant": "OIL",
          "units": "Drums (55 Gallons)"
        }
      ],
      "sep_cost": 35000,
      "seps": [
        {
          "amount": 35000,
          "categories": [
            "Emergency Planning and Preparedness"
          ],
          "description": "Oil Spill Response vehicle equipped & vail for use in oil spill response.",
          "sep_id": "2543"
        }
      ],
      "state_penalty": null,
      "type": "Consent Decree or Court Order Resolving a Civil Judicial Action"
    }
  ],
  "status": "Settlement Present",
  "status_date": "2003-06-02",
  "summary": "A LITIGATION REPORT WAS FORWARDED TO DOJ RECOMMENDING THAT A CIVIL ACTION BE FILED AGAINST BD OIL GATHERING CORPORATION SEEKING PENALTIES FOR VIOLATION FO CW...",
  "violations": "Oil Spill Violation Under CWA/OPA",
  "voluntary_disclosure": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_number` | The unique identifier assigned to the enforcement case or activity, such as '03-1999-0365'. |
| `enforcement_type` | The legal classification of the action, such as 'Civil Judicial Action' or administrative proceedings. |
| `laws[].sections` | Specific statutory provisions cited in the enforcement action, including section numbers and descriptions. |
| `defendants[].named_in_complaint` | Boolean indicating whether the defendant was explicitly named in the initial legal complaint. |
| `facilities[].registry_id` | The EPA Facility Registry Service (FRS) identifier for the facility involved in the case. |
| `milestones[].date` | The calendar date when a specific case event occurred, formatted as YYYY-MM-DD. |
| `penalties.federal` | Total dollar amount of federal civil penalties assessed in the case. |
| `settlements[].pollutant_reductions[].annual_amount` | The annual quantity of a pollutant required to be reduced under the settlement agreement. |
| `settlements[].seps[].amount` | The dollar value allocated to an agreed Supplemental Environmental Project (SEP). |

### Notes

- You must provide either 'case_number' or 'url', as the parameters are mutually exclusive.
- Criminal enforcement case numbers starting with 'CR_' are rejected by this endpoint.
- The 'facilities' list contains up to the first 25 facilities associated with the enforcement action.
- Use [echo-epa/enforcement-cases-search-enforcement-cases](enforcement-cases-search-enforcement-cases.md) to identify case numbers before calling this endpoint, or link to [echo-epa/facilities-facility-report](facilities-facility-report.md) using the facility registry IDs.
- Data comes from US EPA ECHO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/echo-epa/enforcement-cases-enforcement-case.json`](../../../catalog/models/echo-epa/enforcement-cases-enforcement-case.json) · Store page: https://www.sandbase.ai/model/echo-epa/enforcement-cases-enforcement-case
