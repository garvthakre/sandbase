# USAJOBS federal job announcements Search Announcements API: pricing, parameters and code examples

`usajobs/search-announcements` · data API · USAJOBS federal job announcements · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usajobs-federal-job-announcements.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=usajobs%2Fsearch-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need federal job postings for an occupation, agency or time window, for example 2210 IT jobs at an agency, postings that opened last month, or which jobs are accepting applications now.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Fsearch-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Fsearch-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "usajobs/search-announcements", "opened_from": "2025-01-01", "opened_to": "2025-01-31", "position_series": "2210"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('usajobs/search-announcements', {'opened_from': '2025-01-01', 'opened_to': '2025-01-31', 'position_series': '2210'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("usajobs/search-announcements", {
  "opened_from": "2025-01-01",
  "opened_to": "2025-01-31",
  "position_series": "2210"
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
	result, err := c.Run(ctx, "usajobs/search-announcements", sandbase.Params{
		"opened_from": "2025-01-01",
		"opened_to": "2025-01-31",
		"position_series": "2210",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/usajobs/search-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `grade` | number |  | Client-side: keep postings whose grade range includes this grade, e.g. 13 for GS-13.  |
| `limit` | number |  | Results per call, default 25.  |
| `cursor` | string |  | next_cursor from the previous call with the same filters.  |
| `location` | string |  | Client-side: keep postings with a location whose city, state or country contains this text (case-insensitive), e.g. Denver, Texas, Japan.  |
| `closed_to` | string |  | Announcement closes on or before this date. Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$.  |
| `opened_to` | string |  | Announcement opened on or before this date. Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$.  |
| `closed_from` | string |  | Announcement closes on or after this date. Use today's date to find postings that are still open or recently closed. Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$.  |
| `hiring_path` | string |  | Client-side: keep postings open to a hiring path containing this text, e.g. 'the public', 'veterans', 'students', 'recent graduates', 'military spouses'.  |
| `opened_from` | string |  | Announcement opened on or after this date (YYYY-MM-DD). Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$.  |
| `remote_only` | boolean |  | Client-side: keep postings listing 'Anywhere in the U.S. (remote job)'.  |
| `title_contains` | string |  | Client-side: keep postings whose title contains this text (case-insensitive). Applied to fetched pages only.  |
| `position_series` | string |  | Four-digit OPM occupational series, e.g. 2210 (IT Management) or 0343 (Management and Program Analysis). See lookup_occupational_series. Pattern: ^\s*[0-9]{4}\s*$.  |
| `hiring_agency_code` | string |  | Hiring agency code, e.g. VALA (Veterans Benefits Administration) or IN10 (National Park Service). See lookup_agencies. Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$.  |
| `announcement_number` | string |  | Agency announcement number, exact.  |
| `accepting_applications` | boolean |  | Keep postings whose status is Accepting applications. Also asks USAJOBS only for postings closing today or later (closed_from defaults to today), so it counts as a server-side filter.  |
| `hiring_department_code` | string |  | Department code, e.g. VA, IN, DD (Defense). Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$.  |

## Details

This API searches current and historical federal job announcements from USAJOBS. Every query requires at least one primary search filter: an occupational series, an agency or department code, an announcement number, an open or close date range, or the accepting applications flag. It returns matching job announcements with salary ranges, grade levels, hiring paths, locations, and direct links to usajobs.gov.

### Use cases

- Find all active IT Management (series 2210) job announcements currently accepting applications.
- Track newly opened postings at a specific agency using its hiring agency or department code.
- Review historical federal job announcements opened or closed during a specific month.
- Filter federal job opportunities by grade level, hiring path, and remote work availability.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/usajobs/search-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"opened_from": "2025-01-01", "opened_to": "2025-01-31", "position_series": "2210"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `accepting_applications` | boolean | No | Keep postings whose status is Accepting applications. Also asks USAJOBS only for postings closing today or later (closed_from defaults to today), so it counts as a server-side filter. |
| `announcement_number` | string | No | Agency announcement number, exact. |
| `closed_from` | string | No | Announcement closes on or after this date. Use today's date to find postings that are still open or recently closed. Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$. |
| `closed_to` | string | No | Announcement closes on or before this date. Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$. |
| `cursor` | string | No | next_cursor from the previous call with the same filters. |
| `grade` | number | No | Client-side: keep postings whose grade range includes this grade, e.g. 13 for GS-13. |
| `hiring_agency_code` | string | No | Hiring agency code, e.g. VALA (Veterans Benefits Administration) or IN10 (National Park Service). See lookup_agencies. Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$. |
| `hiring_department_code` | string | No | Department code, e.g. VA, IN, DD (Defense). Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$. |
| `hiring_path` | string | No | Client-side: keep postings open to a hiring path containing this text, e.g. 'the public', 'veterans', 'students', 'recent graduates', 'military spouses'. |
| `limit` | number | No | Results per call, default 25. |
| `location` | string | No | Client-side: keep postings with a location whose city, state or country contains this text (case-insensitive), e.g. Denver, Texas, Japan. |
| `opened_from` | string | No | Announcement opened on or after this date (YYYY-MM-DD). Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$. |
| `opened_to` | string | No | Announcement opened on or before this date. Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$. |
| `position_series` | string | No | Four-digit OPM occupational series, e.g. 2210 (IT Management) or 0343 (Management and Program Analysis). See lookup_occupational_series. Pattern: ^\s*[0-9]{4}\s*$. |
| `remote_only` | boolean | No | Client-side: keep postings listing 'Anywhere in the U.S. (remote job)'. |
| `title_contains` | string | No | Client-side: keep postings whose title contains this text (case-insensitive). Applied to fetched pages only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filters": {
    "accepting_applications": false,
    "announcement_number": null,
    "closed_from": null,
    "closed_to": null,
    "grade": null,
    "hiring_agency_code": null,
    "hiring_department_code": null,
    "hiring_path": null,
    "location": null,
    "opened_from": "2025-01-01",
    "opened_to": "2025-01-31",
    "pay_scale": null,
    "position_series": "2210",
    "remote_only": false,
    "title_contains": null
  },
  "next_cursor": "-~25",
  "observed_at_ms": 1798442781023,
  "records_scanned": 25,
  "results": [
    {
      "agency": "U.S. Army Cyber Command",
      "agency_code": "AR2A",
      "announcement_number": "KB247490217052",
      "apply_outside_usajobs": false,
      "appointment_type": "Permanent",
      "closed_early": "2024-01-31",
      "closes": "2025-01-06",
      "closing_type": "Closing Date",
      "control_number": "770635000",
      "department": "Department of the Army",
      "department_code": "AR",
      "drug_test_required": false,
      "grade_max": "13",
      "grade_min": "13",
      "hiring_paths": [
        "Federal employees - Competitive service"
      ],
      "locations": [
        {
          "city": "Fort Gordon",
          "country": "United States",
          "state": "Georgia"
        }
      ],
      "opened": "2025-01-01",
      "pay_scale": "GG",
      "promotion_potential": "None",
      "relocation_reimbursed": false,
      "remote": false,
      "salary_max": 134435,
      "salary_min": 103409,
      "salary_type": "Per Year",
      "security_clearance": "Top Secret",
      "security_clearance_required": true,
      "series": [
        "2210"
      ],
      "service_type": "Excepted",
      "status": "Job canceled",
      "subelement": "U.S. Army Cyber Command",
      "supervisory": true,
      "telework_eligible": false,
      "title": "Information Technology Specialist (Policy and Planning)",
      "total_openings": "1",
      "travel_requirement": "25% or less",
      "url": "https://www.usajobs.gov/job/770635000",
      "who_may_apply": null,
      "work_schedule": "Full-time"
    }
  ],
  "returned": 25,
  "source": "USAJOBS (U.S. Office of Personnel Management), Historic JOA public data API at data.usajobs.gov",
  "total_count": 931
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].title` | Official job title of the announcement. |
| `results[].agency` | Name of the hiring agency or sub-agency. |
| `results[].series[]` | Four-digit OPM occupational series codes associated with the position. |
| `results[].salary_min` | Minimum compensation for the role as a numeric amount. |
| `results[].salary_max` | Maximum compensation for the role as a numeric amount. |
| `results[].salary_type` | Payment frequency for the stated salary range, such as 'Per Year'. |
| `results[].locations[].city` | City name for the job duty location. |
| `results[].status` | Current announcement status, such as 'Job canceled' or 'Applications under review'. |
| `results[].url` | Direct link to the job posting on usajobs.gov. |
| `next_cursor` | Opaque cursor string to pass into the cursor parameter to fetch the next batch of records. |

### Notes

- At least one server-side parameter is required: position_series, hiring_agency_code, hiring_department_code, announcement_number, an opened or closed date range, or accepting_applications set to true.
- All date inputs (opened_from, opened_to, closed_from, closed_to) must use the YYYY-MM-DD format.
- Results are ordered by USAJOBS search rank rather than by date, and pagination is handled by passing next_cursor into the cursor parameter.
- Valid codes for position_series and hiring_agency_code can be identified using [usajobs/lookup-occupational-series](lookup-occupational-series.md) and [usajobs/lookup-agencies](lookup-agencies.md).
- Data comes from USAJOBS federal job announcements and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/usajobs/search-announcements.json`](../../../catalog/models/usajobs/search-announcements.json) · Store page: https://www.sandbase.ai/model/usajobs/search-announcements
