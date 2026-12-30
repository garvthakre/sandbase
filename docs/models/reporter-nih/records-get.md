# NIH RePORTER Records Get API: pricing, parameters and code examples

`reporter-nih/records-get` · data API · NIH RePORTER · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-reporter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reporter-nih%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Re-read or verify one record from records_list or records_changes by its RePORTER id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reporter-nih/records-get", "appl_id": 11171443}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reporter-nih/records-get', {'appl_id': 11171443})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reporter-nih/records-get", {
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
	result, err := c.Run(ctx, "reporter-nih/records-get", sandbase.Params{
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

Same call via the path form: `POST /v1/api/reporter-nih/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `appl_id` | number | yes | RePORTER application id (source_record_id), e.g. 11171443.  |

## Details

This API retrieves a single project-year record from NIH RePORTER using its numeric application identifier. It returns the complete record, including project dates, funding amounts, principal investigators, organization details, and full text for the abstract and public health relevance narrative.

### Use cases

- Retrieve the full abstract and public health narrative for a specific grant award year.
- Verify direct and indirect funding cost breakdowns for an application identifier.
- Look up principal investigator profile IDs and organizational affiliations for an awarded project.
- Inspect record metadata and source timestamps after receiving an update alert.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reporter-nih/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"appl_id": 11171443}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `appl_id` | number | Yes | RePORTER application id (source_record_id), e.g. 11171443. |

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
  "observed_at_ms": 1798476637264,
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
  "publication_id": "11171443@2025-08-23T18:59:39",
  "retrieved_at": "2026-12-28T16:50:37Z",
  "source_record_id": "11171443",
  "source_url": "https://reporter.nih.gov/project-details/11171443",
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
| `appl_id` | The unique numeric RePORTER application identifier for this specific project-year record. |
| `project_num` | Full NIH grant number string containing the application type, activity code, institute, serial number, and project year. |
| `award_amount` | Total dollar amount awarded for this project year in USD. |
| `funding.direct_cost` | Allocated direct costs for the budget period in USD. |
| `funding.indirect_cost` | Allocated indirect facilities and administrative costs for the budget period in USD. |
| `principal_investigators[].profile_id` | Unique numeric identifier assigned to the investigator within the NIH system. |
| `principal_investigators[].is_contact_pi` | Boolean flag indicating if the investigator serves as the primary contact for the project. |
| `organization.name` | Full legal name of the grantee institution or organization. |
| `abstract` | Full-text description outlining the project goals, methodology, and scope of work. |

### Notes

- The request requires a single numeric application identifier in the `appl_id` field.
- If the provided `appl_id` does not match any record in the database, the API returns a not found response.
- To find `appl_id` values or monitor records as they are updated, refer to [reporter-nih/records-list](records-list.md) and [reporter-nih/records-changes](records-changes.md).
- Data comes from NIH RePORTER and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reporter-nih/records-get.json`](../../../catalog/models/reporter-nih/records-get.json) · Store page: https://www.sandbase.ai/model/reporter-nih/records-get
