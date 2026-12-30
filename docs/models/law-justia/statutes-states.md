# Justia Law Statutes States API: pricing, parameters and code examples

`law-justia/statutes-states` · data API · Justia Law · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/justia-law.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-justia%2Fstatutes-states#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

List the jurisdictions this workflow can read statutes for: all 50 states, DC, Puerto Rico, Guam and the U.S.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-justia%2Fstatutes-states#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-justia%2Fstatutes-states#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-justia/statutes-states"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-justia/statutes-states', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-justia/statutes-states", {});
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
	result, err := c.Run(ctx, "law-justia/statutes-states", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-justia/statutes-states` with the body above minus `model`.

## Details

Returns a list of all 54 supported jurisdictions for statutory research, including all 50 U.S. states, the District of Columbia, Puerto Rico, Guam, and the U.S. Virgin Islands. Each record includes the jurisdiction's name, two-letter postal code, URL slug, and direct code index URL. This endpoint requires no request parameters and resolves instantly from local data.

### Use cases

- Populate state selection menus or filters in legal research applications.
- Map standard two-letter postal abbreviations to the URL slugs required by statute search workflows.
- Validate jurisdiction codes before sending requests to downstream statutory code endpoints.
- Generate direct links to external state statutory code index pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-justia/statutes-states" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 54,
  "observed_at_ms": 1798437407647,
  "source_url": "https://law.justia.com/codes/",
  "states": [
    {
      "code": "AL",
      "name": "Alabama",
      "slug": "alabama",
      "source_url": "https://law.justia.com/codes/alabama/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of jurisdictions returned in the dataset. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the jurisdiction index was recorded. |
| `source_url` | URL to the main Justia statutory codes index page. |
| `states[]` | List of supported states, districts, and territories. |
| `states[].code` | Two-letter USPS postal abbreviation for the jurisdiction. |
| `states[].name` | Full English name of the jurisdiction. |
| `states[].slug` | URL-safe lowercase identifier for the jurisdiction. |
| `states[].source_url` | URL to the jurisdiction's specific statutory code index page on Justia. |

### Notes

- This endpoint accepts an empty JSON object `{}` and requires no parameters.
- The full list of 54 jurisdictions is returned in a single unpaginated response.
- Use the `states[].slug` value as the state identifier when querying [law-justia/statutes-statute-browse](statutes-statute-browse.md) or [law-justia/statutes-statute-section](statutes-statute-section.md).
- Data comes from Justia Law and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-justia/statutes-states.json`](../../../catalog/models/law-justia/statutes-states.json) · Store page: https://www.sandbase.ai/model/law-justia/statutes-states
