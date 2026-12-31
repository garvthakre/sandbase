# Kickstarter Categories API: pricing, parameters and code examples

`kickstarter/list-categories` · data API · Kickstarter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kickstarter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kickstarter%2Flist-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find category ids and tag slugs for search_projects.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kickstarter%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kickstarter%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kickstarter/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kickstarter/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kickstarter/list-categories", {});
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
	result, err := c.Run(ctx, "kickstarter/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kickstarter/list-categories` with the body above minus `model`.

## Details

This endpoint returns Kickstarter's complete category taxonomy, featured tag groupings, and platform-wide funding metrics. It requires no input parameters and delivers a hierarchical tree of top-level categories and subcategories.

### Use cases

- Look up category and subcategory IDs to filter queries in project search endpoints.
- Retrieve active campaign tags such as open calls and spotlights for targeted project discovery.
- Build category navigation menus or filtering interfaces for Kickstarter analytics tools.
- Track platform-level aggregate metrics including total dollars pledged and total projects.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kickstarter/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "id": 1,
      "name": "Art",
      "slug": "art",
      "subcategories": [
        {
          "id": 287,
          "name": "Ceramics",
          "parent_id": 1,
          "slug": "ceramics",
          "url": "https://www.kickstarter.com/discover/categories/art/ceramics"
        }
      ],
      "url": "https://www.kickstarter.com/discover/categories/art"
    }
  ],
  "category_count": 15,
  "metrics": {
    "number_of_pledges": 113722244,
    "number_of_projects": 312093,
    "total_dollars_pledged": 10494428227
  },
  "observed_at_ms": 1797196962721,
  "source_url": "https://www.kickstarter.com/",
  "subcategory_count": 153,
  "tags": {
    "on_our_radar": [
      {
        "id": 699,
        "name": "Collectibles",
        "slug": "collectibles",
        "url": "https://www.kickstarter.com/discover/tags/collectibles"
      }
    ],
    "open_calls": [
      {
        "id": 218,
        "name": "Make 100",
        "slug": "make-100",
        "url": "https://www.kickstarter.com/discover/tags/make-100"
      }
    ],
    "spotlights": [
      {
        "id": 637,
        "name": "AANHPI Creators",
        "slug": "spotlight-on-aanhpi-creators",
        "url": "https://www.kickstarter.com/discover/tags/spotlight-on-aanhpi-creators"
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].id` | Unique integer identifier for the top-level category. |
| `categories[].name` | Display name of the top-level category. |
| `categories[].subcategories[].id` | Unique integer identifier for the subcategory, used as a category_id filter. |
| `categories[].subcategories[].parent_id` | Integer ID of the parent top-level category. |
| `categories[].subcategories[].url` | Full discover URL on Kickstarter for the subcategory. |
| `metrics.total_dollars_pledged` | Total platform-wide pledge amount summed across all projects, in US dollars. |
| `metrics.number_of_projects` | Total count of projects launched on Kickstarter. |
| `tags.open_calls[].slug` | URL-friendly string slug for featured open call tags, usable in search tag filters. |
| `tags.spotlights[].name` | Display name of the featured creator spotlight tag. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data snapshot was captured. |

### Notes

- The endpoint takes no parameters and returns the full category tree in a single response without pagination.
- Category IDs and subcategory IDs obtained here can be passed directly to [kickstarter/search-projects](search-projects.md) to filter results.
- Tag slugs under open_calls, spotlights, and on_our_radar can be used with the tag filter in [kickstarter/search-projects](search-projects.md).
- Data comes from Kickstarter and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kickstarter/list-categories.json`](../../../catalog/models/kickstarter/list-categories.json) · Store page: https://www.sandbase.ai/model/kickstarter/list-categories
