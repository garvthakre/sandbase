# Coursera Course Details API: pricing, parameters and code examples

`coursera/get-course` · data API · Coursera · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coursera.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coursera%2Fget-course#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Retrieving structured details for a known Coursera course URL or slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coursera%2Fget-course#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coursera%2Fget-course#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coursera/get-course", "course": "machine-learning"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coursera/get-course', {'course': 'machine-learning'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coursera/get-course", {
  "course": "machine-learning"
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
	result, err := c.Run(ctx, "coursera/get-course", sandbase.Params{
		"course": "machine-learning",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coursera/get-course` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `course` | string | yes | Coursera course slug (e.g. machine-learning) or URL (https://www.coursera.org/learn/machine-learning).  |

## Details

This API retrieves metadata for an individual Coursera course, including its title, description, subject domains, partner institutions, workload estimate, and supported languages. It requires a single input parameter containing either the course slug or a full Coursera course URL.

### Use cases

- Displaying detailed course profiles and estimated completion times within an employee training portal.
- Enriching external educational directories with verified institution partner names and subject classifications.
- Verifying language availability and syllabus descriptions before recommending online coursework.
- Mapping course relationships to partner universities and organizations in academic databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coursera/get-course" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"course": "machine-learning"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `course` | string | Yes | Coursera course slug (e.g. machine-learning) or URL (https://www.coursera.org/learn/machine-learning). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "course_type": "v2.ondemand",
  "description": "In the first course of the Machine Learning Specialization, you will:\n• Build machine learning models in Python using popular machine learning libraries NumP...",
  "domains": [
    "data-science/machine-learning"
  ],
  "id": "T7hf5jWeEeuGCBL8_hyTUQ",
  "languages": [
    "en"
  ],
  "name": "Supervised Machine Learning: Regression and Classification",
  "partner_ids": [
    "475"
  ],
  "partners": [
    "DeepLearning.AI"
  ],
  "photo_url": "https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/https://coursera-course-photos.s3.amazonaws.com/9c/90ae67ecdb4185a4ae79ec9a5ae0b6/Course-Lo...",
  "slug": "machine-learning",
  "source_url": "https://api.coursera.org/api/courses.v1?q=slug&slug=machine-learning&fields=name%2Cslug%2Cdescription%2Cworkload%2CpartnerIds%2CdomainTypes%2CphotoUrl%2Ccour...",
  "url": "https://www.coursera.org/learn/machine-learning",
  "workload": "At the rate of 5 hours a week, it typically takes 3 weeks to complete this course."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique internal identifier string for the course. |
| `name` | Full title of the course. |
| `slug` | URL-safe course identifier string. |
| `description` | Summary text explaining course objectives, topics, and practical skills covered. |
| `domains[]` | Hierarchical category strings classifying the course subject area. |
| `languages[]` | List of language codes representing the languages available for the course. |
| `partner_ids[]` | Unique numeric string identifiers for the institutions offering the course. |
| `partners[]` | Names of the universities or organizations that created and deliver the course. |
| `workload` | Text description estimating the weekly hours and total weeks required to complete the course. |
| `url` | Direct canonical web address for the course on Coursera. |

### Notes

- The `course` input parameter accepts either a raw slug (such as `machine-learning`) or a full URL path (such as `https://www.coursera.org/learn/machine-learning`).
- Partner identifiers in `partner_ids[]` align by index with the names in `partners[]`, and can be queried further via [coursera/get-partner](get-partner.md).
- To find course slugs to look up with this endpoint, use [coursera/list-courses](list-courses.md).
- Data comes from Coursera and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coursera/get-course.json`](../../../catalog/models/coursera/get-course.json) · Store page: https://www.sandbase.ai/model/coursera/get-course
