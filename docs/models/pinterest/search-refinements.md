# Pinterest Keyword Search Refinements API: pricing, parameters and code examples

`pinterest/search-refinements` · data API · Pinterest · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pinterest.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pinterest%2Fsearch-refinements#inspect)

**Price:** $0.002396 per run in this example (actual price may vary) · **Modes:** sync

Get suggested search guide filters, attribute categories, and related search phrases for a specified keyword on Pinterest.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.002396 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.002396)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pinterest%2Fsearch-refinements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pinterest%2Fsearch-refinements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pinterest/search-refinements", "keyword": "sofa"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pinterest/search-refinements', {'keyword': 'sofa'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pinterest/search-refinements", {
  "keyword": "sofa"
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
	result, err := c.Run(ctx, "pinterest/search-refinements", sandbase.Params{
		"keyword": "sofa",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pinterest/search-refinements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `scope` | string |  | pins (default) for refinements of a Pin search, or products for refinements of a product search, which also return brands, retailers and a price range.  |
| `keyword` | string | yes | A search phrase, up to 100 characters. Returns the refinements Pinterest shows for it.  |

## Details

This API returns search refinement suggestions, categorized guide options, and related queries displayed by Pinterest for a search phrase. It requires a query keyword up to 100 characters and accepts an optional scope parameter for standard pin searches or product searches. The returned data outlines how Pinterest organizes and expands queries across styles, materials, and related topics.

### Use cases

- Discover niche subtopics and descriptive attributes connected to a root search term.
- Collect related keyword variations to expand search query coverage.
- Identify how Pinterest groups query refinements into categories such as style and material.
- Compare search refinement differences between general pin searches and product searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pinterest/search-refinements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "sofa"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | A search phrase, up to 100 characters. Returns the refinements Pinterest shows for it. |
| `scope` | string | No | pins (default) for refinements of a Pin search, or products for refinements of a product search, which also return brands, retailers and a price range. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_refinements",
  "platform": "pinterest",
  "results": {
    "collected_at": "2026-12-27T18:14:54+00:00",
    "guides": [
      {
        "name": "Style",
        "options": [
          {
            "keyword": "simple sofa",
            "label": "Simple"
          }
        ]
      }
    ],
    "keyword": "sofa",
    "platform": "pinterest",
    "related_searches": [
      {
        "image_url": "https://i.pinimg.com/60x60/50/e2/49/50e2497afda16a3d33e8171cb1830cbb.jpg",
        "keyword": "sofa design living rooms",
        "label": "Design living rooms"
      }
    ],
    "scope": "pins"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results.collected_at` | Timestamp indicating when the search refinement data was retrieved. |
| `results.keyword` | The search term used to fetch refinements. |
| `results.scope` | The search category scope applied to the query, such as pins or products. |
| `results.guides[].name` | The category title for a group of search refinement filters. |
| `results.guides[].options[].label` | The display label for a specific refinement button. |
| `results.guides[].options[].keyword` | The full search phrase generated when combining the base query with the refinement option. |
| `results.related_searches[].label` | The display text for an alternative related search suggestion. |
| `results.related_searches[].keyword` | The search query string for the related search suggestion. |
| `results.related_searches[].image_url` | URL for the thumbnail image displayed alongside the related search suggestion. |

### Notes

- The keyword parameter accepts search phrases up to 100 characters.
- The scope parameter defaults to pins, while setting it to products returns shopping filters like retailers and brands.
- Results include both categorized guide filters and standalone related searches with thumbnail image links.

### Pricing

$0.002396 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pinterest/search-refinements.json`](../../../catalog/models/pinterest/search-refinements.json) · Store page: https://www.sandbase.ai/model/pinterest/search-refinements
