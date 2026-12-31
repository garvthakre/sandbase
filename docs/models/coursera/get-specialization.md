# Coursera Specialization Details API: pricing, parameters and code examples

`coursera/get-specialization` · data API · Coursera · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coursera.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coursera%2Fget-specialization#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting a Coursera Specialization or Professional Certificate credential and its constituent course IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coursera%2Fget-specialization#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coursera%2Fget-specialization#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coursera/get-specialization", "specialization": "deep-learning"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coursera/get-specialization', {'specialization': 'deep-learning'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coursera/get-specialization", {
  "specialization": "deep-learning"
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
	result, err := c.Run(ctx, "coursera/get-specialization", sandbase.Params{
		"specialization": "deep-learning",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coursera/get-specialization` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `specialization` | string | yes | Coursera specialization slug (e.g. deep-learning) or URL (https://www.coursera.org/specializations/deep-learning).  |

## Details

This API returns metadata for a Coursera Specialization or multi-course credential. It requires either a specialization slug or a full Coursera specialization URL as an input parameter. The response provides program titles, constituent course identifiers, offering partners, topic domains, and URLs.

### Use cases

- Retrieve the sequence of constituent course IDs to fetch individual course details.
- Display specialization summaries, partner branding, and logos in an internal training catalog.
- Map multi-course certifications to subject domains and taxonomy categories.
- Resolve Coursera specialization web URLs to internal platform IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coursera/get-specialization" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"specialization": "deep-learning"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `specialization` | string | Yes | Coursera specialization slug (e.g. deep-learning) or URL (https://www.coursera.org/specializations/deep-learning). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "course_ids": [
    "W_mOXCrdEeeNPQ68_4aPpA"
  ],
  "description": "The Deep Learning Specialization is a foundational program that will help you understand the capabilities, challenges, and consequences of deep learning and ...",
  "domains": [
    "data-science/machine-learning"
  ],
  "id": "W62RsyrdEeeFQQqyuQaohA",
  "logo": "https://d15cw65ipctsrr.cloudfront.net/37/968b10549f4d20a2be729e202a0f21/BC-5768_VisMerch-Phase-3-Assets_Youtube_DeepLearning.png",
  "name": "Deep Learning",
  "partner_ids": [
    "475"
  ],
  "partners": [
    "DeepLearning.AI"
  ],
  "slug": "deep-learning",
  "source_url": "https://api.coursera.org/api/onDemandSpecializations.v1?q=slug&slug=deep-learning&fields=name%2Cslug%2Cdescription%2CpartnerIds%2CcourseIds%2CdomainTypes%2Ct...",
  "tagline": "Become a Machine Learning expert",
  "url": "https://www.coursera.org/specializations/deep-learning"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Internal unique identifier string for the Coursera specialization. |
| `name` | Display title of the specialization. |
| `slug` | URL-safe identifier string for the specialization. |
| `tagline` | Short marketing headline or subtitle summarizing the specialization. |
| `description` | Full text overview describing the content, goals, and outcomes of the program. |
| `course_ids[]` | Array of unique identifier strings for each member course included in the specialization. |
| `partners[]` | Names of the academic institutions or corporate partners offering the program. |
| `partner_ids[]` | Internal ID strings corresponding to the institutions offering the specialization. |
| `domains[]` | Category and subcategory paths assigned to the specialization, formatted as category/subcategory. |
| `logo` | HTTPS URL pointing to the specialization image or banner asset. |

### Notes

- The specialization parameter accepts either a simple slug like 'deep-learning' or a full URL like 'https://www.coursera.org/specializations/deep-learning'.
- Individual course identifiers from course_ids[] can be queried directly with [coursera/get-course](get-course.md).
- Institution identifiers returned in partner_ids[] correspond to records accessible via [coursera/get-partner](get-partner.md).
- Data comes from Coursera and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coursera/get-specialization.json`](../../../catalog/models/coursera/get-specialization.json) · Store page: https://www.sandbase.ai/model/coursera/get-specialization
