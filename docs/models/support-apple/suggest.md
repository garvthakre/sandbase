# Apple Support Suggest API: pricing, parameters and code examples

`support-apple/suggest` · data API · Apple Support · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-support.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=support-apple%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Cheap query expansion before `search`; quick links often point straight at the relevant article or repair page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "support-apple/suggest", "query": "iphone fast charging"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('support-apple/suggest', {'query': 'iphone fast charging'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("support-apple/suggest", {
  "query": "iphone fast charging"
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
	result, err := c.Run(ctx, "support-apple/suggest", sandbase.Params{
		"query": "iphone fast charging",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/support-apple/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Query.  |
| `locale` | string |  | Pattern: ^[a-z]{2,3}-[a-z]{2}$.  |

## Details

The Apple Support Suggest API returns search autocomplete suggestions and direct quick links based on a provided search prefix. It requires a text query and an optional locale code to customize the results.

### Use cases

- Populate real-time autocomplete dropdowns in an internal IT helpdesk portal.
- Expand user search terms prior to calling the full search endpoint.
- Direct users immediately to official support or repair pages via quick links.
- Map common hardware troubleshooting queries to standardized support topics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/support-apple/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "iphone fast charging"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Pattern: ^[a-z]{2,3}-[a-z]{2}$. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "locale": "en_US",
  "observed_at_ms": 1798474318383,
  "query": "iphone fast charging",
  "quick_links": [],
  "suggestions": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `locale` | The resolved locale for the suggestions, formatted as a language and country code (e.g., en_US). |
| `observed_at_ms` | The Unix timestamp in milliseconds when the autocomplete response was retrieved. |
| `query` | The original input search string submitted in the request. |
| `quick_links` | A list of direct URLs pointing to specific Apple documentation or repair workflows. |
| `suggestions` | A list of recommended complete search phrases matching the input query. |

### Notes

- The `locale` parameter must match the regex pattern `^[a-z]{2,3}-[a-z]{2}$` (e.g., `en-us`).
- Both `quick_links` and `suggestions` return empty arrays if no matches are found for the input query.
- Use this API for query expansion before calling [support-apple/search](search.md) for comprehensive results.
- Data comes from Apple Support and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/support-apple/suggest.json`](../../../catalog/models/support-apple/suggest.json) · Store page: https://www.sandbase.ai/model/support-apple/suggest
