# Arizona Registrar of Contractors Classification Codes API: pricing, parameters and code examples

`azroc-my-site/list-classifications` · data API · Arizona Registrar of Contractors · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arizona-registrar-of-contractors.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azroc-my-site%2Flist-classifications#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To pick the exact classification spelling before a filtered search_contractors call.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azroc-my-site%2Flist-classifications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azroc-my-site%2Flist-classifications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azroc-my-site/list-classifications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azroc-my-site/list-classifications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azroc-my-site/list-classifications", {});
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
	result, err := c.Run(ctx, "azroc-my-site/list-classifications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azroc-my-site/list-classifications` with the body above minus `model`.

## Details

This endpoint returns the complete list of license classifications recognized by the Arizona Registrar of Contractors (ROC). It requires no request parameters. Each entry contains the trade code, full trade title, and the exact string format accepted by search filters.

### Use cases

- Populate classification dropdown menus or autocomplete fields in contractor search forms.
- Retrieve exact classification string values to pass into the classifications filter of the contractor search endpoint.
- Map Arizona contractor trade codes (such as 'A-4') to their formal trade descriptions.
- Audit all active commercial, residential, dual, and engineering license categories defined by the state.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azroc-my-site/list-classifications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "classifications": [
    {
      "code": "A",
      "name": "General Engineering",
      "value": "A General Engineering"
    }
  ],
  "count": 165,
  "observed_at_ms": 1798437749895,
  "source_url": "https://azroc.my.site.com/AZRoc/s/contractor-search"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `classifications[]` | List of all available contractor license classification entries. |
| `classifications[].code` | The license classification code prefix or identifier (e.g., 'A' or 'A-4'). |
| `classifications[].name` | The formal trade or specialty name associated with the classification code. |
| `classifications[].value` | The combined code and name string required when filtering by classification in search requests. |
| `count` | The total number of license classifications returned in the list. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the classification list was retrieved. |
| `source_url` | The URL of the Arizona ROC contractor search portal providing these picklist values. |

### Notes

- The request body is an empty JSON object with no required or optional parameters.
- The endpoint returns the entire classification set in a single response with no pagination.
- Pass the exact string from `classifications[].value` to the `classifications` parameter when querying [azroc-my-site/search-contractors](search-contractors.md).
- To retrieve the formal scope of work and statutory requirements for a specific trade code, call [azroc-my-site/get-classification-description](get-classification-description.md).
- Data comes from Arizona Registrar of Contractors and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azroc-my-site/list-classifications.json`](../../../catalog/models/azroc-my-site/list-classifications.json) · Store page: https://www.sandbase.ai/model/azroc-my-site/list-classifications
