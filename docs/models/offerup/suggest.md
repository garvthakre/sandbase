# OfferUp Suggest API: pricing, parameters and code examples

`offerup/suggest` · data API · OfferUp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/offerup.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=offerup%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a partial or ambiguous phrase into the search terms OfferUp itself proposes before calling `search_listings`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "offerup/suggest", "prefix": "table ten"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('offerup/suggest', {'prefix': 'table ten'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("offerup/suggest", {
  "prefix": "table ten"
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
	result, err := c.Run(ctx, "offerup/suggest", sandbase.Params{
		"prefix": "table ten",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/offerup/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prefix` | string | yes | Text typed so far, e.g. `table ten`.  |

## Details

The OfferUp Suggest API returns search autocomplete recommendations based on a partial text input. It requires a single `prefix` parameter containing the text typed so far. Each returned suggestion includes the query string, display label, suggestion type, and target search URL.

### Use cases

- Populate real-time autocomplete dropdowns in search interfaces as users type.
- Resolve vague or misspelled keywords into standardized search terms before querying listings.
- Identify high-intent product terms and trending keyword variations around a product category.
- Generate direct OfferUp search URLs for recommended terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/offerup/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "table ten"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | Yes | Text typed so far, e.g. `table ten`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "observed_at_ms": 1798474078354,
  "prefix": "table ten",
  "suggestions": [
    {
      "action_path": "/search/?q=table+tennis&source=autocomplete",
      "label": "table tennis",
      "query": "table tennis",
      "sub_label": null,
      "type": "search",
      "url": "https://offerup.com/search/?q=table+tennis&source=autocomplete"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of suggestions returned in the array. |
| `observed_at_ms` | Epoch timestamp in milliseconds recording when the suggestion response was generated. |
| `prefix` | The input text prefix provided in the request. |
| `suggestions[].action_path` | Relative OfferUp search path associated with the suggestion. |
| `suggestions[].label` | Human-readable display text for the autocomplete item. |
| `suggestions[].query` | The extracted search query string intended for use in listing queries. |
| `suggestions[].sub_label` | Optional secondary label text, or null if no secondary label exists. |
| `suggestions[].type` | Category or interaction type of the recommendation, such as "search". |
| `suggestions[].url` | Full OfferUp destination URL corresponding to the suggestion. |

### Notes

- The `prefix` parameter accepts partial keywords and phrases; short or incomplete strings yield broad suggestions.
- Output queries from `suggestions[].query` can be passed directly to [offerup/search-listings](search-listings.md) to fetch matching items.
- If no autocomplete recommendations exist for the provided prefix, `suggestions` returns an empty array and `count` will be 0.
- Data comes from OfferUp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/offerup/suggest.json`](../../../catalog/models/offerup/suggest.json) · Store page: https://www.sandbase.ai/model/offerup/suggest
