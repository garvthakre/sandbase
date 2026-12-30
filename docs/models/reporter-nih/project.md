# NIH RePORTER Project API: pricing, parameters and code examples

`reporter-nih/project` · data API · NIH RePORTER · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-reporter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reporter-nih%2Fproject#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the abstract and funding detail of a grant found with search_projects, or resolve a pasted reporter.nih.gov project link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Fproject#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Fproject#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reporter-nih/project", "appl_id": 11171443}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reporter-nih/project', {'appl_id': 11171443})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reporter-nih/project", {
  "appl_id": 11171443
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
	result, err := c.Run(ctx, "reporter-nih/project", sandbase.Params{
		"appl_id": 11171443,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reporter-nih/project` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A RePORTER project page, e.g. https://reporter.nih.gov/project-details/11171443.  |
| `appl_id` | number |  | Application id from search_projects, e.g. 11171443.  |
| `project_num` | string |  | Full project number, e.g. 5P01CA244114-05. Returns the parent record (not a subproject); when several fiscal-year records share the number, the latest one with a warning. Pattern: ^\s*[A-Za-z0-9-]+\s*$.  |

## Details

This API retrieves a single NIH RePORTER grant record containing full abstract text, public health relevance narratives, budget breakdowns, investigator details, and recipient institution data. It accepts an application ID, a full project number, or a direct RePORTER web URL as the lookup parameter.

### Use cases

- Fetch the complete abstract and public health narrative for a grant identified via project search.
- Resolve a pasted NIH RePORTER browser URL into structured project and recipient data.
- Inspect direct, indirect, and institute-specific funding amounts for a specific grant fiscal year.
- Retrieve investigator profile IDs and administrative contact details for compliance verification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reporter-nih/project" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"appl_id": 11171443}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `appl_id` | number | No | Application id from search_projects, e.g. 11171443. |
| `project_num` | string | No | Full project number, e.g. 5P01CA244114-05. Returns the parent record (not a subproject); when several fiscal-year records share the number, the latest one with a warning. Pattern: ^\s*[A-Za-z0-9-]+\s*$. |
| `url` | string | No | A RePORTER project page, e.g. https://reporter.nih.gov/project-details/11171443. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "Abstract (Overall):\nPancreatic Ductal Adenocarcinoma (PDAC) is a deadly disease whose mechanisms of development remain\nincompletely understood. Evidence sugg...",
  "activity_code": "P01",
  "agency": {
    "abbreviation": "NCI",
    "code": "CA",
    "name": "National Cancer Institute"
  },
  "agency_code": "NIH",
  "appl_id": 11171443,
  "award_amount": 2023000,
  "award_notice_date": "2025-08-20",
  "contact_pi_name": "KIM, SEUNG K",
  "core_project_num": "P01CA244114",
  "date_added": "2025-08-23",
  "fiscal_year": 2025,
  "funding": {
    "arra_funded": false,
    "award_type": "5",
    "budget_end": "2027-07-31",
    "budget_start": "2025-08-01",
    "cfda_code": "93.396",
    "covid_response": [],
    "direct_cost": 1283733,
    "ic_fundings": [
      {
        "abbreviation": "NCI",
        "code": "CA",
        "direct_cost": 1283733,
        "fiscal_year": 2025,
        "indirect_cost": 739267,
        "name": "National Cancer Institute",
        "total_cost": 2023000
      }
    ],
    "indirect_cost": 739267,
    "is_new": false,
    "opportunity_number": "PAR-20-077"
  },
  "funding_mechanism": "Non-SBIR/STTR",
  "is_active": true,
  "observed_at_ms": 1798476637854,
  "organization": {
    "city": "STANFORD",
    "congressional_district": "CA-16",
    "country": "UNITED STATES",
    "department": "ANATOMY/CELL BIOLOGY",
    "duns": "009214214",
    "ipf_code": "8046501",
    "latitude": 37.426852,
    "longitude": -122.17047,
    "name": "STANFORD UNIVERSITY",
    "state": "CA",
    "type": "SCHOOLS OF MEDICINE",
    "uei": "HJD6G4D6TJY5",
    "zipcode": "943052004"
  },
  "principal_investigators": [
    {
      "first_name": "LAURA",
      "full_name": "LAURA D ATTARDI",
      "is_contact_pi": false,
      "last_name": "ATTARDI",
      "middle_name": "D",
      "profile_id": 1885021,
      "title": "PROFESSOR"
    }
  ],
  "program_officers": [
    {
      "first_name": "NATALIA",
      "full_name": "NATALIA MERCER",
      "last_name": "MERCER"
    }
  ],
  "project_end_date": "2027-07-31",
  "project_num": "5P01CA244114-05",
  "project_start_date": "2021-08-01",
  "public_health_relevance": "Project Narrative (Overall):\nThis P01 application from investigators at Stanford University seeks to discover, apply, and translate science\nabout pancreatic ...",
  "spending_categories": [],
  "study_section": {
    "code": "ZCA1",
    "name": "ZCA1-RPRB-H(J1)P"
  },
  "subproject_id": null,
  "terms": [
    "Acceleration"
  ],
  "title": "Pancreatic Cancer Development: Genetic and Immune Regulation",
  "url": "https://reporter.nih.gov/project-details/11171443"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `appl_id` | Unique numerical application identifier for the grant record. |
| `project_num` | Full project number string identifying the award type, activity code, institute, serial number, and fiscal year suffix. |
| `award_amount` | Total awarded funding amount in USD for the recorded fiscal year. |
| `funding.direct_cost` | Portion of the award allocated directly to research operations, in USD. |
| `funding.indirect_cost` | Portion of the award allocated for institutional overhead and facilities costs, in USD. |
| `funding.ic_fundings[].name` | Name of the specific NIH Institute or Center administering and distributing the funds. |
| `organization.uei` | Unique Entity Identifier (UEI) assigned to the recipient institution. |
| `principal_investigators[].profile_id` | Numerical person profile identifier assigned to the investigator within the NIH system. |
| `terms[]` | Standardized scientific indexing keyword or Research, Condition, and Disease Categorization (RCDC) term associated with the project. |

### Notes

- Supply exactly one lookup parameter: `appl_id`, `project_num`, or `url`.
- Querying by `project_num` targets the parent award record; if multiple fiscal years match, it resolves to the most recent record.
- To look up projects by free-text keywords, criteria filters, or organizational lists, use [reporter-nih/search-projects](search-projects.md) first.
- If you already possess a set of application IDs and require batch collection records, consider using [reporter-nih/records-get](records-get.md).
- Data comes from NIH RePORTER and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reporter-nih/project.json`](../../../catalog/models/reporter-nih/project.json) · Store page: https://www.sandbase.ai/model/reporter-nih/project
