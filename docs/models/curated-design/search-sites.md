# Curated Search Sites API: pricing, parameters and code examples

`curated-design/search-sites` · data API · Curated · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/curated.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=curated-design%2Fsearch-sites#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding a specific featured site by name or topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Fsearch-sites#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Fsearch-sites#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "curated-design/search-sites", "query": "basement"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('curated-design/search-sites', {'query': 'basement'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("curated-design/search-sites", {
  "query": "basement"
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
	result, err := c.Run(ctx, "curated-design/search-sites", sandbase.Params{
		"query": "basement",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/curated-design/search-sites` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Keyword(s).  |
| `scope` | string |  | Which groups to return; `site` (default) is websites only.  |

## Details

The Curated Search Sites API runs keyword searches across Curated's catalog of featured websites, site sections, and Framer templates. It takes a required search query string and an optional scope parameter to filter results by group. Results are returned as grouped suggestions with item counts and preview metadata.

### Use cases

- Quickly locate a specific studio or portfolio site by brand name.
- Power an autocomplete or typeahead search input for web design inspiration.
- Discover templates and site sections related to a specific topic or visual style.
- Retrieve Curated site identifiers to fetch full site details with the get-site endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/curated-design/search-sites" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "basement"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Keyword(s). |
| `scope` | string | No | Which groups to return; `site` (default) is websites only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "capped": {
    "section": false,
    "site": false,
    "template": false
  },
  "counts": {
    "section": 7,
    "site": 8,
    "template": 0
  },
  "groups": [
    {
      "items": [
        {
          "badge": "Assets",
          "id": 2703,
          "key": "site:2703",
          "kind": "site",
          "locked": false,
          "subtitle": "Dark type foundry webpage for Basement Foundry listing typefaces like Basteleur and ADISIGN beside a large red and black",
          "thumbnail": "https://curated-images.b-cdn.net/objects/5bfa425dcc4f8a7d691f41202c1e5b8d67a5683ebe6860cff05ae444dc5a417a/705f36a139cc3ea65da5ceb5a5ed7f7817193358ba124644230...",
          "title": "BASEMENT FOUNDRY",
          "url": "https://curated.design/sites/s/2703/"
        }
      ],
      "kind": "site",
      "label": "Websites",
      "total": 8
    }
  ],
  "observed_at_ms": 1798475672250,
  "query": "basement",
  "scope": "site",
  "source_url": "https://curated.design/api/search.json?q=basement&scope=site"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search terms submitted in the request. |
| `scope` | The target entity filter applied to the search, such as `site`. |
| `counts.site` | The total number of website matches found for the query. |
| `capped.site` | A boolean indicating whether the website result count was capped at 24. |
| `groups[].kind` | The type of entity grouped in this section, such as `site`, `section`, or `template`. |
| `groups[].total` | The total number of matched items available in this group. |
| `groups[].items[].id` | The unique integer identifier of the matched item. |
| `groups[].items[].title` | The display title or name of the matched entity. |
| `groups[].items[].locked` | A boolean indicating if the item requires a paid Pro subscription to view. |
| `groups[].items[].thumbnail` | A direct URL to a preview thumbnail image hosted on a CDN. |

### Notes

- This endpoint is designed for suggestion search and caps results at around 14 items per group; for exhaustive listings, use [curated-design/list-sites](list-sites.md) or [curated-design/list-shelf-sites](list-shelf-sites.md).
- Set `scope` to `site` (default) to limit results to websites, or leave broader to include sections and templates.
- The `capped` object fields turn `true` whenever matched counts exceed Curated's search truncation limit of 24.
- Detailed metadata for a site can be retrieved by passing `groups[].items[].id` to [curated-design/get-site](get-site.md).
- Data comes from Curated and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/curated-design/search-sites.json`](../../../catalog/models/curated-design/search-sites.json) · Store page: https://www.sandbase.ai/model/curated-design/search-sites
