# Visor Shopper Query Filters API: pricing, parameters and code examples

`visor/search-understand` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Fsearch-understand#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Parse shopper text such as awd hybrid suv under 40k near 43017 into listing filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fsearch-understand#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fsearch-understand#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

Replace `<q>` with your own values before running any example. Keep the surrounding JSON structure.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/search-understand", "q": "<q>"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/search-understand', {'q': '<q>'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/search-understand", {
  "q": "<q>"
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
	result, err := c.Run(ctx, "visor/search-understand", sandbase.Params{
		"q": "<q>",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/search-understand` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Search text.  |
| `postal_code` | string |  | US ZIP code; ranks dealers and places nearest first.  |

## Details

This API parses freeform vehicle search text into structured query filters and token-level semantic roles. It requires a search query string and accepts an optional US postal code to bias location attributes. It does not return inventory directly, but outputs structured queries formatted for vehicle listing lookups.

### Use cases

- Convert natural language queries like 'awd hybrid suv under 40k' into structured vehicle attributes.
- Generate structured query parameters to pass directly to inventory search endpoints.
- Detect misspelled, unrecognized, or unsupported search terms using the list of unexplained words.
- Tag and highlight parsed entity spans such as make, model, price, or body style in a search user interface.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/search-understand" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "<q>"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Search text. |
| `postal_code` | string | No | US ZIP code; ranks dealers and places nearest first. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "dealer_groups": [],
    "dealers": [],
    "filters": {},
    "interpretations": [],
    "listings": [],
    "places": [],
    "q": "<q>",
    "tokens": [
      {
        "end": 3,
        "listings_query": null,
        "role": "unknown",
        "start": 0,
        "text": "<q>"
      }
    ],
    "unexplained_words": [
      "<q>"
    ],
    "vehicles": []
  },
  "meta": {
    "location": {
      "postal_code": null
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.q` | The original search query string sent in the request. |
| `data.interpretations` | A list of up to five possible structured readings of the query, each providing a pre-built listings query. |
| `data.tokens[].text` | The substring slice of the search query represented by the token. |
| `data.tokens[].role` | The categorized semantic role assigned to the word, such as an entity type or 'unknown'. |
| `data.tokens[].start` | The zero-based starting character index of the token within the query string. |
| `data.tokens[].end` | The zero-based ending character index of the token within the query string. |
| `data.tokens[].listings_query` | The specific filter criteria generated by this token, or null if no filter was derived. |
| `data.unexplained_words[]` | Individual words from the query that did not match any recognized vehicle attribute, dealer, or location. |
| `meta.location.postal_code` | The US ZIP code applied to rank geographic entities, or null if none was provided. |

### Notes

- This endpoint only parses search text; pass the resulting `listings_query` objects to [visor/listings-search](listings-search.md) to retrieve inventory.
- The `interpretations` array returns a maximum of five distinct query interpretations.
- The optional `postal_code` parameter must be a standard US ZIP code string.
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/search-understand.json`](../../../catalog/models/visor/search-understand.json) · Store page: https://www.sandbase.ai/model/visor/search-understand
