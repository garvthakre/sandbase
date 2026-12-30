# Amazon Turkey Suggestions API: pricing, parameters and code examples

`amazon-com-tr/suggestions` · data API · Amazon Turkey · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-turkey.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-tr%2Fsuggestions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand or correct a query before search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fsuggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fsuggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-tr/suggestions", "prefix": "usb c dac"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-tr/suggestions', {'prefix': 'usb c dac'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-tr/suggestions", {
  "prefix": "usb c dac"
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
	result, err := c.Run(ctx, "amazon-com-tr/suggestions", sandbase.Params{
		"prefix": "usb c dac",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-tr/suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `alias` | string |  | Search alias, default aps (all departments). Pattern: ^[a-z0-9-]{1,64}$.  |
| `prefix` | string | yes | Prefix.  |

## Details

This API returns search autocomplete suggestions from Amazon Turkey (amazon.com.tr) for a given search prefix. It requires a prefix string and accepts an optional department alias parameter to scope suggestions to specific product categories.

### Use cases

- Populate real-time autocomplete dropdowns in e-commerce search interfaces targeting Turkish shoppers.
- Identify popular search phrases and long-tail keywords for product catalog optimization on Amazon Turkey.
- Auto-correct or expand user input before dispatching queries to a product search API.
- Track trending search queries and keyword variations across specific department aliases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-tr/suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "usb c dac"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `alias` | string | No | Search alias, default aps (all departments). Pattern: ^[a-z0-9-]{1,64}$. |
| `prefix` | string | Yes | Prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alias": "aps",
  "count": 10,
  "country": "TR",
  "observed_at_ms": 1798474063646,
  "prefix": "usb c dac",
  "suggestions": [
    {
      "ref_tag": "nb_sb_ss_mvt-t11-ranker_1_9",
      "type": "KEYWORD",
      "value": "usb c dac"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `alias` | The search department alias queried, defaulting to 'aps' for all departments. |
| `count` | The number of suggestion entries returned in the response. |
| `country` | Two-letter ISO country code of the marketplace, which is 'TR'. |
| `observed_at_ms` | Unix timestamp in milliseconds when the suggestions were generated. |
| `prefix` | The input prefix string submitted in the request. |
| `suggestions[]` | Array of keyword suggestion objects matching the provided prefix. |
| `suggestions[].ref_tag` | Amazon referral tag identifier associated with the suggestion item. |
| `suggestions[].type` | The type of autocomplete result, typically 'KEYWORD'. |
| `suggestions[].value` | The suggested search query string. |

### Notes

- The 'alias' parameter defaults to 'aps' (all departments) and accepts lowercase alphanumeric strings and hyphens up to 64 characters.
- Suggested keywords can be submitted directly to [amazon-com-tr/search](search.md) to retrieve matching product results.
- Responses return an empty 'suggestions' list if no search terms match the provided prefix.
- Data comes from Amazon Turkey and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-tr/suggestions.json`](../../../catalog/models/amazon-com-tr/suggestions.json) · Store page: https://www.sandbase.ai/model/amazon-com-tr/suggestions
