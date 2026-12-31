# NAEP Questions Tool Available Subjects API: pricing, parameters and code examples

`nationsreportcard/list-subjects` · data API · NAEP Questions Tool · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/naep-questions-tool.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nationsreportcard%2Flist-subjects#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before search_items, to learn which subjects, grades, years and content areas have released NAEP questions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nationsreportcard%2Flist-subjects#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nationsreportcard%2Flist-subjects#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nationsreportcard/list-subjects"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nationsreportcard/list-subjects', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nationsreportcard/list-subjects", {});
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
	result, err := c.Run(ctx, "nationsreportcard/list-subjects", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nationsreportcard/list-subjects` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `grade` | number |  | Grade 4, 8 or 12 (arts 8, economics 12, technology-engineering-literacy 8); long-term trend subjects use student ages 9, 13 or 17.  |
| `subject` | string |  | Subject slug from list_subjects: arts, civics, economics, geography, us-history, mathematics, reading, science, technology-engineering-literacy, writing, ltt-mathematics or ltt-reading (long-term trend). A tool code…  |

## Details

This endpoint returns the list of available subjects and corresponding grade levels or age groups in the National Assessment of Educational Progress (NAEP) Questions Tool. When called without parameters, it returns all subjects; providing both a subject slug and grade returns the specific assessment years, item types, and content classifications available for filtering. It takes optional parameters for subject and grade.

### Use cases

- Look up valid subject slugs and supported grade levels before querying NAEP test items.
- Discover which assessment years contain released items for a specific subject and grade combination.
- Retrieve valid difficulty levels and item types to configure query parameters in downstream searches.
- Find content classification taxonomies and category descriptions used to organize question content.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nationsreportcard/list-subjects" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `grade` | number | No | Grade 4, 8 or 12 (arts 8, economics 12, technology-engineering-literacy 8); long-term trend subjects use student ages 9, 13 or 17. |
| `subject` | string | No | Subject slug from list_subjects: arts, civics, economics, geography, us-history, mathematics, reading, science, technology-engineering-literacy, writing, ltt-mathematics or ltt-reading (long-term trend). A tool code such as MAT also works. Needs grade. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "SOURCE: U.S. Department of Education, Institute of Education Sciences, National Center for Education Statistics, National Assessment of Educational Progress ...",
  "filters": null,
  "observed_at_ms": 1798437765820,
  "rights": "NAEP material is in the public domain, excluding any third-party copyrighted material it contains (passages, photographs, images), which carries a citation l...",
  "source_url": "https://www.nationsreportcard.gov/nqt/searchquestions",
  "subjects": [
    {
      "assessment": "main",
      "code": "ART",
      "grade_kind": "grade",
      "grades": [
        8
      ],
      "label": "Arts",
      "subject": "arts"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | A string citing the data source, primarily the U.S. Department of Education and National Center for Education Statistics. |
| `filters` | An object containing available search filters such as assessment years, item types, and classifications when subject and grade are provided, or null when queried without them. |
| `observed_at_ms` | A Unix timestamp in milliseconds indicating when the data snapshot was captured. |
| `rights` | A statement detailing copyright status, public domain usage, and third-party restrictions for NAEP items. |
| `source_url` | The URL of the official NAEP Questions Tool search interface from which the data originates. |
| `subjects[].assessment` | The type of NAEP assessment program, such as 'main' or long-term trend. |
| `subjects[].code` | The short uppercase identifier for the subject, such as 'ART' or 'CIV'. |
| `subjects[].grade_kind` | The grouping category for students, specifying whether cohort levels indicate school 'grade' or student age. |
| `subjects[].grades[]` | An integer representing a supported school grade (typically 4, 8, or 12) or age (9, 13, or 17 for long-term trend). |
| `subjects[].subject` | The URL-friendly slug for the subject used in API search parameters, such as 'arts' or 'civics'. |

### Notes

- To retrieve detailed content classifications, difficulty levels, and available years in the `filters` field, you must supply both `subject` and `grade` together.
- Standard subjects evaluate grades 4, 8, or 12, whereas long-term trend subjects (`ltt-mathematics`, `ltt-reading`) use student ages 9, 13, or 17 in the `grade` parameter.
- Use the valid subject slugs and filter values retrieved from this endpoint to construct queries for [nationsreportcard/search-items](search-items.md).
- Data comes from NAEP Questions Tool and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nationsreportcard/list-subjects.json`](../../../catalog/models/nationsreportcard/list-subjects.json) · Store page: https://www.sandbase.ai/model/nationsreportcard/list-subjects
