# SEC Investment Adviser Public Disclosure Get Individual API: pricing, parameters and code examples

`adviserinfo-sec/get-individual` · data API · SEC Investment Adviser Public Disclosure · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sec-investment-adviser-public-disclosure.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adviserinfo-sec%2Fget-individual#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an individual CRD (from `search_individuals` or a pasted summary URL) and need the full record including disclosures.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fget-individual#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fget-individual#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adviserinfo-sec/get-individual", "crd": "5202152"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adviserinfo-sec/get-individual', {'crd': '5202152'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adviserinfo-sec/get-individual", {
  "crd": "5202152"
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
	result, err := c.Run(ctx, "adviserinfo-sec/get-individual", sandbase.Params{
		"crd": "5202152",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adviserinfo-sec/get-individual` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `crd` | string |  | CRD number (Central Registration Depository id), digits only, e.g. `7691`. Pattern: ^[0-9]{1,10}$.  |
| `url` | string |  | A pasted summary URL, https://adviserinfo.sec.gov/individual/summary/{crd} (alternative to `crd`).  |

## Details

Returns the complete SEC Investment Adviser Public Disclosure (IAPD) record for an individual financial professional. It provides current and past employments, branch office coordinates, exam history, state and SRO registrations, disclosure records, and a link to the official detailed PDF report. The endpoint requires either a numeric CRD identifier or an IAPD individual summary URL.

### Use cases

- Verify the active broker-dealer and investment adviser scopes for a specific representative.
- Retrieve geographic coordinates and street addresses for an individual's active branch offices.
- Check for historical regulatory disciplinary actions, customer disputes, or disclosure flags.
- Audit professional qualification exams taken by category, date, and scope.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adviserinfo-sec/get-individual" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"crd": "5202152"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `crd` | string | No | CRD number (Central Registration Depository id), digits only, e.g. `7691`. Pattern: ^[0-9]{1,10}$. |
| `url` | string | No | A pasted summary URL, https://adviserinfo.sec.gov/individual/summary/{crd} (alternative to `crd`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bd_scope": "Active",
  "broker_details": {
    "has_bc_comments": false,
    "has_ia_comments": false,
    "legacy_report_status": "Not Requested"
  },
  "crd": "5202152",
  "current_employments": [
    {
      "bd_sec_number": "8-7221",
      "branch_offices": [
        {
          "branch_office_id": "92846",
          "city": "INDIANAPOLIS",
          "country": "United States",
          "display_order": 1,
          "ela_begin_date": "08/07/2006",
          "latitude": 39.905097,
          "located_at": true,
          "longitude": -86.115878,
          "non_registered_office": false,
          "private_residence": false,
          "state": "IN",
          "street1": "510 E 96TH ST",
          "street2": null,
          "supervised_from": false,
          "zip_code": "46240"
        }
      ],
      "firm_bd_scope": "ACTIVE",
      "firm_crd": "7691",
      "firm_ia_scope": "ACTIVE",
      "firm_name": "MERRILL LYNCH, PIERCE, FENNER & SMITH INCORPORATED",
      "ia_only": false,
      "ia_sec_number": "801-14235",
      "registration_begin_date": "11/9/2006"
    }
  ],
  "current_ia_employments": [
    {
      "bd_sec_number": "8-7221",
      "branch_offices": [
        {
          "branch_office_id": "92846",
          "city": "INDIANAPOLIS",
          "country": "United States",
          "display_order": 1,
          "ela_begin_date": "08/07/2006",
          "latitude": 39.905097,
          "located_at": true,
          "longitude": -86.115878,
          "non_registered_office": false,
          "private_residence": false,
          "state": "IN",
          "street1": "510 E 96TH ST",
          "street2": null,
          "supervised_from": false,
          "zip_code": "46240"
        }
      ],
      "firm_bd_scope": "ACTIVE",
      "firm_crd": "7691",
      "firm_ia_scope": "ACTIVE",
      "firm_name": "MERRILL LYNCH, PIERCE, FENNER & SMITH INCORPORATED",
      "ia_only": true,
      "ia_sec_number": "801-14235",
      "registration_begin_date": "12/8/2006"
    }
  ],
  "disclosure_flag": false,
  "disclosures": [],
  "documents": {
    "detailed_report_pdf_url": "https://reports.adviserinfo.sec.gov/reports/individual/individual_5202152.pdf"
  },
  "exams": {
    "principal": [],
    "principal_exam_count": 0,
    "product": [
      {
        "category": "SIE",
        "name": "Securities Industry Essentials Examination",
        "scope": "BC",
        "taken_date": "10/1/2018"
      }
    ],
    "product_exam_count": 2,
    "state": [
      {
        "category": "Series 66",
        "name": "Uniform Combined State Law Examination",
        "scope": "BOTH",
        "taken_date": "12/7/2006"
      }
    ],
    "state_exam_count": 1
  },
  "first_name": "SCOTT",
  "ia_disclosure_counts": [],
  "ia_disclosure_flag": false,
  "ia_scope": "Active",
  "industry_start_date": "11/8/2006",
  "last_name": "A'HEARN",
  "middle_name": null,
  "name_suffix": null,
  "observed_at_ms": 1798442778959,
  "other_names": [
    "SCOTT G A HEARN"
  ],
  "previous_employments": [],
  "previous_ia_employments": [],
  "registered_sros": [
    {
      "sro": "Cboe BYX Exchange, Inc.",
      "status": "APPROVED"
    }
  ],
  "registered_states": [
    {
      "reg_date": "1/24/2017",
      "reg_scope": "BC",
      "state": "Arizona",
      "status": "APPROVED"
    }
  ],
  "registration_counts": {
    "approved_finra_registration_count": 1,
    "approved_ia_state_registration_count": 4,
    "approved_sro_registration_count": 6,
    "approved_state_registration_count": 31,
    "has_inactive_registration": false,
    "has_suspended_registration": false
  },
  "source_url": "https://api.adviserinfo.sec.gov/search/individual/5202152?hl=true&includePrevious=true&nrows=12&query=john&r=25&sort=bc_lastname_sort+asc,bc_firstname_sort+a...",
  "url": "https://adviserinfo.sec.gov/individual/summary/5202152"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `crd` | The Central Registration Depository identification number for the individual, represented as a numeric string. |
| `bd_scope` | Current broker-dealer registration status for the individual, such as 'Active'. |
| `ia_scope` | Current investment adviser registration status for the individual, such as 'Active'. |
| `current_employments[].firm_crd` | The CRD number of the employing firm for the representative's active broker-dealer association. |
| `current_employments[].branch_offices[].latitude` | Latitude coordinate of the firm's branch office location, or null if unlisted or a private residence. |
| `disclosure_flag` | Boolean indicator showing whether any disclosure events are recorded on the individual's file. |
| `disclosures` | List of reported disclosure events, including regulatory actions, customer complaints, criminal charges, and civil proceedings. |
| `exams.product[].taken_date` | Date the product qualification exam was completed, formatted as M/D/YYYY. |
| `documents.detailed_report_pdf_url` | Direct URL to download the full individual disclosure report PDF hosted on adviserinfo.sec.gov. |
| `registration_counts.approved_state_registration_count` | Total count of approved state-level registrations held by the individual. |

### Notes

- Accepts either a 1 to 10 digit numeric string in `crd` or an IAPD profile URL matching `https://adviserinfo.sec.gov/individual/summary/{crd}` in `url`.
- Individuals can be resolved from name or firm searches via [adviserinfo-sec/search-individuals](search-individuals.md).
- Branch offices marked with `private_residence: true` omit street addresses and geographical coordinates for privacy.
- Data comes from SEC Investment Adviser Public Disclosure and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adviserinfo-sec/get-individual.json`](../../../catalog/models/adviserinfo-sec/get-individual.json) · Store page: https://www.sandbase.ai/model/adviserinfo-sec/get-individual
