# Coursera Course Catalog API: pricing, parameters and code examples

`coursera/list-courses` · data API · Coursera · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coursera.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coursera%2Flist-courses#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing or paginating Coursera courses with institution metadata and subject classifications.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coursera%2Flist-courses#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coursera%2Flist-courses#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coursera/list-courses"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coursera/list-courses', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coursera/list-courses", {});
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
	result, err := c.Run(ctx, "coursera/list-courses", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coursera/list-courses` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of courses to return (default 20, max 100).  |
| `start` | number |  | 0-based pagination offset (default 0).  |

## Details

This API retrieves a paginated list of courses from the Coursera catalog. It returns course identifiers, partner institutions, subject domains, descriptions, language codes, and estimated workloads. Requests take optional pagination parameters to control page offset and page size.

### Use cases

- Building a searchable directory or catalog browser for online learning courses.
- Mapping courses to specific technology domains like cloud computing or data science.
- Displaying estimated completion times and institutional providers for educational programs.
- Syncing Coursera course identifiers to fetch granular details using sibling endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coursera/list-courses" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of courses to return (default 20, max 100). |
| `start` | number | No | 0-based pagination offset (default 0). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "courses": [
    {
      "course_type": "v2.ondemand",
      "description": "This is a self-paced lab that takes place in the Google Cloud console. This lab will provide an introductory, hands-on experience with Generative AI on Googl...",
      "domains": [
        "information-technology/cloud-computing"
      ],
      "id": "l31la3mKEe-zFg7heHyXOQ",
      "languages": [
        "en"
      ],
      "name": "Getting started with the Vertex AI Gemini 1.5 Pro Model",
      "partner_ids": [
        "443"
      ],
      "partners": [
        "Google Cloud"
      ],
      "photo_url": "https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/https://coursera-course-photos.s3.amazonaws.com/c5/e1dc34a146454fad3d65ce2304cb2b/Logo-Imag...",
      "slug": "googlecloud-getting-started-with-the-vertex-ai-gemini-1-5-pro-model-i43mr",
      "url": "https://www.coursera.org/learn/googlecloud-getting-started-with-the-vertex-ai-gemini-1-5-pro-model-i43mr",
      "workload": "1 hour 30 minutes"
    }
  ],
  "next_start": 20,
  "source_url": "https://api.coursera.org/api/courses.v1?start=0&limit=20&fields=name%2Cslug%2Cdescription%2Cworkload%2CpartnerIds%2CdomainTypes%2CphotoUrl%2CcourseType%2Cpri...",
  "start": 0,
  "total": 27041
}
```

### Response fields

| Field | Meaning |
|---|---|
| `courses[].id` | Unique alphanumeric identifier for the course. |
| `courses[].name` | Full title of the course. |
| `courses[].slug` | URL-friendly string identifier for the course. |
| `courses[].partners[]` | Name of the offering partner institution or organization. |
| `courses[].domains[]` | Subject category and subcategory classifications, formatted as category/subcategory. |
| `courses[].languages[]` | Language code for the course content, such as 'en'. |
| `courses[].workload` | Estimated completion time as a descriptive string, or null if unspecified. |
| `next_start` | The offset value to pass into the 'start' parameter for the next page of results. |
| `total` | Total number of courses available in the catalog. |

### Notes

- Pagination uses 0-based indexing via 'start' and supports a 'limit' between 1 and 100 (default is 20).
- Use the returned 'next_start' property to advance through paginated results.
- Individual course IDs can be used with [coursera/get-course](get-course.md) to retrieve full course details, and partner IDs can be looked up using [coursera/get-partner](get-partner.md).
- Data comes from Coursera and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coursera/list-courses.json`](../../../catalog/models/coursera/list-courses.json) · Store page: https://www.sandbase.ai/model/coursera/list-courses
