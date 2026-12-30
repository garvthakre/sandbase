# USAJOBS federal job announcements Get Announcement API: pricing, parameters and code examples

`usajobs/get-announcement` · data API · USAJOBS federal job announcements · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usajobs-federal-job-announcements.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=usajobs%2Fget-announcement#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a USAJOBS control number or a https://www.usajobs.gov/job/<id> link and need the posting's salary, grade, requirements or application details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Fget-announcement#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Fget-announcement#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "usajobs/get-announcement", "control_number": "826151900"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('usajobs/get-announcement', {'control_number': '826151900'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("usajobs/get-announcement", {
  "control_number": "826151900"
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
	result, err := c.Run(ctx, "usajobs/get-announcement", sandbase.Params{
		"control_number": "826151900",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/usajobs/get-announcement` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://www.usajobs.gov/job/<control number> URL; agency career subdomains such as treasury.usajobs.gov/job/<id> and the older /GetJob/ViewDetails/<id> form also work. Pattern: ^https?://.  |
| `include_text` | boolean |  | Also read the announcement text (default true; one extra request).  |
| `control_number` | string |  | USAJOBS control number, e.g. 826151900. Give control_number or url. Pattern: ^\s*[0-9]{5,12}\s*$.  |

## Details

This endpoint returns detailed data for a single federal job announcement, covering both active and historical postings. It provides administrative metadata, salary and grade levels, hiring paths, geographic locations, and full plain-text job announcement sections. Requests require either a numeric USAJOBS control number or a full job posting URL.

### Use cases

- Extract the complete text of duties, requirements, and qualifications for a specific USAJOBS vacancy.
- Verify the final status and actual close date of an announcement that closed early due to applicant limits.
- Parse pay scale, grade range, and posted salary brackets for federal compensation analysis.
- Check appointment type, remote eligibility, and clearance requirements for a saved vacancy link.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/usajobs/get-announcement" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"control_number": "826151900"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `control_number` | string | No | USAJOBS control number, e.g. 826151900. Give control_number or url. Pattern: ^\s*[0-9]{5,12}\s*$. |
| `include_text` | boolean | No | Also read the announcement text (default true; one extra request). |
| `url` | string | No | A https://www.usajobs.gov/job/<control number> URL; agency career subdomains such as treasury.usajobs.gov/job/<id> and the older /GetJob/ViewDetails/<id> form also work. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcement": {
    "agency": "National Park Service",
    "agency_code": "IN10",
    "announcement_number": "WO-1614-IR-25-12650455-DE",
    "apply_outside_usajobs": false,
    "appointment_type": "Term",
    "closed_early": "2025-01-04",
    "closes": "2025-01-17",
    "closing_type": "Applicant Cut-Off",
    "control_number": "826151900",
    "department": "Department of the Interior",
    "department_code": "IN",
    "drug_test_required": false,
    "grade_max": "15",
    "grade_min": "15",
    "hiring_paths": [
      "The public"
    ],
    "locations": [
      {
        "city": "Anywhere in the U.S. (remote job)",
        "country": "United States",
        "state": null
      }
    ],
    "opened": "2025-01-03",
    "pay_scale": "GS",
    "promotion_potential": "None",
    "relocation_reimbursed": false,
    "remote": true,
    "salary_max": 191900,
    "salary_min": 143736,
    "salary_type": "Per Year",
    "security_clearance": "Not Required",
    "security_clearance_required": false,
    "series": [
      "2210"
    ],
    "service_type": "Competitive",
    "status": "Candidate selected",
    "subelement": "Information Resources",
    "supervisory": false,
    "telework_eligible": false,
    "text": {
      "benefits": null,
      "benefits_url": "https://home.nps.gov/aboutus/benefits.htm",
      "clarification": null,
      "conditions_of_employment": null,
      "duties": "This is a fully remote position.\n\nThe major duties of the IT Specialist (Systems Analysis) position include, but are not limited to, the following:\n\n• The IT...",
      "education": "There is no substitution of education for experience at the grade level(s) of this announcement.",
      "evaluations": "Applicants will be evaluated based on how well they meet the qualification requirements.\n\nUpon receipt of the completed application package, a review of your...",
      "hiring_path_explanation": "Applications will be accepted from any U.S. Citizen. DIRECT HIRING AUTHORITY will be used to fill this position.",
      "how_to_apply": "To apply for this position: You must complete the occupational questionnaire and submit the documentation specified in the Required Documents section below. ...",
      "major_duties": null,
      "next_steps": "Once the Occupational Questionnaire is received you will receive acknowledgement that your submission was successful. If you are among the qualified candidat...",
      "other_information": "Open to the first 35 applicants or until 01/17/2025, whichever comes first. All applications submitted by 11:59 (EST) on the closing day will receive conside...",
      "qualifications": "All qualifications must be met by the closing date of this announcement-01/17/2025-unless otherwise stated in this vacancy announcement.\n\nCredit will be give...",
      "required_documents": "The following documents are required and must be submitted by 11:59 PM (EST) on 01/17/2025:\n\n• Resume which includes a list of all significant jobs held and ...",
      "requirements": "• U.S. Citizenship required.\n\n• Appointment subject to background investigation and favorable adjudication.\n\n• Meet Selective Service Registration Act requir...",
      "summary": "This position is located in the National Park Service Information Resources Directorate. The position will serve a critical part of delivering unparalleled v...",
      "truncated_sections": [],
      "video_url": "https://www.youtube.com/embed/nKonBsAFNbY"
    },
    "title": "IT Specialist (System Analysis) - Direct Hire Authority",
    "total_openings": "1",
    "travel_requirement": "Occasional travel",
    "url": "https://www.usajobs.gov/job/826151900",
    "who_may_apply": null,
    "work_schedule": "Full-time"
  },
  "observed_at_ms": 1798442763873,
  "source": "USAJOBS (U.S. Office of Personnel Management), Historic JOA public data API at data.usajobs.gov"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcement.control_number` | Unique numeric identifier for the USAJOBS vacancy announcement as a string. |
| `announcement.title` | Job title as listed on the vacancy announcement. |
| `announcement.status` | Current hiring status of the vacancy, such as 'Candidate selected'. |
| `announcement.salary_min` | Minimum posted base pay as a numeric integer. |
| `announcement.salary_max` | Maximum posted base pay as a numeric integer. |
| `announcement.pay_scale` | Federal pay plan code applied to the position, such as 'GS'. |
| `announcement.grade_min` | Lowest pay grade associated with the position. |
| `announcement.remote` | Boolean flag indicating whether the position is approved for fully remote work. |
| `announcement.locations[].city` | City or remote designation name for the position duty location. |
| `announcement.text.duties` | Full plain-text description of the major duties and responsibilities for the role. |

### Notes

- You must provide either `control_number` (a numeric string between 5 and 12 digits) or `url` (including standard usajobs.gov job links, legacy ViewDetails links, and agency subdomains).
- Setting `include_text` to false omits the nested announcement body sections under `announcement.text` to reduce response payload size.
- If you need to discover control numbers based on search criteria rather than looking up known IDs, use [usajobs/search-announcements](search-announcements.md).
- Data comes from USAJOBS federal job announcements and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/usajobs/get-announcement.json`](../../../catalog/models/usajobs/get-announcement.json) · Store page: https://www.sandbase.ai/model/usajobs/get-announcement
