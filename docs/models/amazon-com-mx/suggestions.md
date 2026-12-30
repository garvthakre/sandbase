# Amazon México Suggestions API: pricing, parameters and code examples

`amazon-com-mx/suggestions` · data API · Amazon México · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-m-xico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-mx%2Fsuggestions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand or correct a query before search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fsuggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fsuggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-mx/suggestions", "query": "licuadora"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-mx/suggestions', {'query': 'licuadora'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-mx/suggestions", {
  "query": "licuadora"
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
	result, err := c.Run(ctx, "amazon-com-mx/suggestions", sandbase.Params{
		"query": "licuadora",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-mx/suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `count` | number |  | Count.  |
| `query` | string | yes | Query.  |

## Details

This API returns search autocomplete suggestions from Amazon.com.mx for a given keyword prefix. It requires a query string and accepts an optional count parameter to specify the maximum number of recommendations. Responses include suggested search terms tailored to the Mexican marketplace.

### Use cases

- Populating real-time autocomplete dropdowns in search bars.
- Expanding root product queries with popular brand and model modifiers.
- Correcting incomplete or mistyped product keywords before sending them to a search endpoint.
- Analyzing popular search phrases and consumer demand trends on Amazon Mexico.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-mx/suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "licuadora"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | number | No | Count. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "MX",
  "observed_at_ms": 1798473982181,
  "query": "licuadora",
  "suggestions": [
    "licuadora"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The maximum number of suggestions requested or returned. |
| `country` | Two-letter ISO country code of the marketplace, which is MX. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the suggestions were captured. |
| `query` | The input prefix string submitted in the request. |
| `suggestions` | List of autocomplete keyword strings matching the input query. |
| `suggestions[]` | A single suggested search phrase. |

### Notes

- The API returns up to 10 suggestions per request.
- An unknown or overly specific query prefix legitimately returns an empty suggestions array.
- Use the returned terms with the [amazon-com-mx/search](search.md) API to fetch product search results.
- Data comes from Amazon México and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-mx/suggestions.json`](../../../catalog/models/amazon-com-mx/suggestions.json) · Store page: https://www.sandbase.ai/model/amazon-com-mx/suggestions
