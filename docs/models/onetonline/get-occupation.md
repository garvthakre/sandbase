# O*NET OnLine Occupation Summary API: pricing, parameters and code examples

`onetonline/get-occupation` · data API · O*NET OnLine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/o-net-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=onetonline%2Fget-occupation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full occupation overview for a known O*NET-SOC code (from search_occupations) or a pasted onetonline.org /link/summary/ or /link/details/ URL: what the job does, required skills, education, tools and salary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fget-occupation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fget-occupation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "onetonline/get-occupation", "code": "15-1252.00"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('onetonline/get-occupation', {'code': '15-1252.00'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("onetonline/get-occupation", {
  "code": "15-1252.00"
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
	result, err := c.Run(ctx, "onetonline/get-occupation", sandbase.Params{
		"code": "15-1252.00",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/onetonline/get-occupation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.onetonline.org/link/summary/<code> or /link/details/<code> URL instead of code.  |
| `code` | string |  | O*NET-SOC code such as 15-1252.00; a six-digit SOC code such as 15-1252 is read as its .00 occupation. Exactly one of code and url.  |

## Details

This endpoint returns an occupation's summary report, including job tasks, required skills, education levels, technology tools, and Bureau of Labor Statistics wage metrics. It requires exactly one input: either a standardized O*NET-SOC code or a full O*NET OnLine summary URL.

### Use cases

- Displaying comprehensive career overviews and job requirements on employment portals.
- Mapping company job descriptions to standardized skills, knowledge requirements, and Job Zones.
- Identifying in-demand and trending software tools for workforce training programs.
- Showing median national salary data and 10-year projected employment growth for specific professions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/onetonline/get-occupation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "15-1252.00"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | No | O*NET-SOC code such as 15-1252.00; a six-digit SOC code such as 15-1252 is read as its .00 occupation. Exactly one of code and url. |
| `url` | string | No | A pasted https://www.onetonline.org/link/summary/<code> or /link/details/<code> URL instead of code. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abilities": [
    {
      "description": "The ability to apply general rules to specific problems to produce answers that make sense.",
      "name": "Deductive Reasoning"
    }
  ],
  "apprenticeship_titles": [
    "Application Developer"
  ],
  "attribution": "This includes information from O*NET OnLine by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY 4.0 lic...",
  "bright_outlook": true,
  "code": "15-1252.00",
  "description": "Research, design, and develop computer and network software or specialized utility programs. Analyze user needs and develop software solutions, applying prin...",
  "detailed_work_activities": [
    "Monitor computer system performance to ensure proper operation."
  ],
  "education": [
    {
      "level": "Bachelor’s degree required",
      "percent": 85
    }
  ],
  "essential_skills": [
    {
      "description": "Using logic and reasoning to identify the strengths and weaknesses of alternative solutions, conclusions, or approaches to problems.",
      "name": "Critical Thinking"
    }
  ],
  "interests": {
    "code": "IC",
    "types": [
      {
        "areas": [
          {
            "description": "Work involves developing and applying mathematics and statistical theory and methods.",
            "name": "Mathematics/Statistics"
          }
        ],
        "description": "Work involves studying and researching non-living objects, living organisms, disease or other forms of impairment, or human behavior. Investigative occupatio...",
        "name": "Investigative"
      }
    ]
  },
  "job_zone": {
    "education": "Most of these occupations require a four-year bachelor's degree, but some do not.",
    "examples": "Many of these occupations involve coordinating, supervising, managing, or training others. Examples include real estate brokers, sales managers, database adm...",
    "job_training": "Employees in these occupations usually need several years of work-related experience, on-the-job training, and/or vocational training.",
    "level": 4,
    "related_experience": "A considerable amount of work-related skill, knowledge, or experience is needed for these occupations. For example, an accountant must complete four years of...",
    "svp_range": "(7.0 to < 8.0)",
    "title": "Job Zone Four: Considerable Preparation Needed"
  },
  "knowledge": [
    {
      "description": "Knowledge of circuit boards, processors, chips, electronic equipment, and computer hardware and software, including applications and programming.",
      "name": "Computers and Electronics"
    }
  ],
  "license_url": "https://www.onetonline.org/help/license",
  "notice": null,
  "observed_at_ms": 1798442826872,
  "professional_associations": [
    {
      "name": "Association for Computing Machinery",
      "scope": "national",
      "url": "https://www.acm.org/"
    }
  ],
  "related_occupations": [
    {
      "bright_outlook": true,
      "code": "17-2061.00",
      "title": "Computer Hardware Engineers",
      "url": "https://www.onetonline.org/link/summary/17-2061.00"
    }
  ],
  "sample_job_titles": [
    "Application Developer"
  ],
  "source_url": "https://www.onetonline.org/link/summary/15-1252.00",
  "tasks": [
    "Analyze user needs and software requirements to determine feasibility of design within time and cost constraints."
  ],
  "technology_skills": [
    {
      "category": "Access software",
      "examples": [
        {
          "hot_technology": false,
          "name": "Citrix cloud computing software"
        }
      ],
      "more_count": null
    }
  ],
  "title": "Software Developers",
  "transferable_skills": [
    {
      "description": "Writing computer programs for various purposes.",
      "name": "Programming"
    }
  ],
  "updated": "2026",
  "url": "https://www.onetonline.org/link/summary/15-1252.00",
  "wages": {
    "employment": 1717800,
    "employment_year": "2025",
    "median_annual": 135980,
    "median_hourly": 65.38,
    "median_wages_text": "$65.38 hourly, $135,980 annual",
    "projected_growth": "Much faster than average (7% or higher)",
    "projected_openings": 95300,
    "projection_period": "2025-2035",
    "top_industries": [
      "Professional, Scientific, and Technical Services"
    ],
    "wage_year": "2025"
  },
  "work_activities": [
    {
      "description": "Using computers and computer systems (including hardware and software) to program, write software, set up functions, enter data, or process information.",
      "name": "Working with Computers"
    }
  ],
  "work_context": [
    {
      "description": "95% responded “Continually or almost continually.”",
      "name": "Spend Time Sitting"
    }
  ],
  "work_styles": [
    {
      "description": "A tendency to be inventive, to be imaginative, and to adopt new perspectives on ways to accomplish work.",
      "name": "Innovation"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The standardized O*NET-SOC occupation code. |
| `bright_outlook` | Boolean flag indicating whether the occupation is projected to grow rapidly or produce large numbers of job openings. |
| `job_zone.level` | Numeric tier from 1 to 5 representing the required level of education, experience, and training. |
| `education[].level` | Description of the educational degree or attainment level. |
| `education[].percent` | Percentage of surveyed workers or experts reporting this educational level as required. |
| `technology_skills[].examples[].hot_technology` | Boolean indicating whether the software tool frequently appears in current job postings. |
| `wages.median_annual` | National median annual salary in USD. |
| `wages.projected_growth` | Qualitative description of anticipated employment growth over the projection window. |
| `related_occupations[].code` | O*NET-SOC code for a functionally similar occupation. |

### Notes

- Requests must include either `code` or `url`, but not both.
- If passing a six-digit SOC code without decimals (such as `15-1252`), the API automatically targets the `.00` occupation.
- Military designations and 'All Other' residual titles return a description and notice text with empty detail arrays.
- To find an occupation code from a job title or keyword, use [onetonline/search-occupations](search-occupations.md).
- Data comes from O*NET OnLine and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/onetonline/get-occupation.json`](../../../catalog/models/onetonline/get-occupation.json) · Store page: https://www.sandbase.ai/model/onetonline/get-occupation
