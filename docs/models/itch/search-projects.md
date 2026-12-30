# itch.io Search Projects API: pricing, parameters and code examples

`itch/search-projects` · data API · itch.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/itch-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=itch%2Fsearch-projects#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find projects by name or keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=itch%2Fsearch-projects#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=itch%2Fsearch-projects#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "itch/search-projects", "query": "furniture"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('itch/search-projects', {'query': 'furniture'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("itch/search-projects", {
  "query": "furniture"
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
	result, err := c.Run(ctx, "itch/search-projects", sandbase.Params{
		"query": "furniture",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/itch/search-projects` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `facet` | string |  | Optional single facet as itch.io names it: m.free, m.paid, m.demo, or p.windows, p.osx, p.linux, p.android, p.ios, p.web.  |
| `query` | string | yes | Search terms.  |

## Details

The itch.io Search Projects API returns a list of games, assets, and tools matching a text search query. It requires a search keyword and accepts an optional single facet to narrow results by pricing model or operating system platform. It returns a single batch of up to 54 matching projects.

### Use cases

- Search for game assets or tools by specific keyword like 3D models or plugins.
- Find itch.io games matching a title query filtered by platform compatibility.
- Discover free or discounted indie games under specific themes or tags.
- Locate a specific creator's project when only the title or topic is known.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/itch/search-projects" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "furniture"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facet` | string | No | Optional single facet as itch.io names it: m.free, m.paid, m.demo, or p.windows, p.osx, p.linux, p.android, p.ios, p.web. |
| `query` | string | Yes | Search terms. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 54,
  "facet": null,
  "observed_at_ms": 1798474129290,
  "projects": [
    {
      "creator": {
        "name": "Kay Lousberg",
        "url": "https://kaylousberg.itch.io",
        "user_id": "779955"
      },
      "game_id": "2212926",
      "genre": null,
      "has_gif": false,
      "platforms": [],
      "price_note": "Pay $0 or more for this asset pack",
      "price_text": null,
      "rating": {
        "count": 48,
        "value": 4.98
      },
      "sale_tag": "-50%",
      "sale_url": "https://itch.io/s/239195/winter-sale-2026",
      "short_text": "Low poly 3D furniture game assets for building interiors and rooms",
      "thumbnail": "https://img.itch.zone/aW1nLzM0MTI2MTkzLnBuZw==/315x250%23c/s2twR7.png",
      "title": "KayKit : Furniture Bits",
      "url": "https://kaylousberg.itch.io/furniture-bits"
    }
  ],
  "query": "furniture",
  "source_url": "https://itch.io/search?q=furniture",
  "total_matches": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of project items returned in the current response list. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the search results were fetched. |
| `projects[].game_id` | The unique itch.io identifier string for the project. |
| `projects[].title` | The display title of the itch.io project. |
| `projects[].creator.name` | The username or display name of the project's creator. |
| `projects[].rating.value` | The average user review score for the project on a 5-point scale. |
| `projects[].sale_tag` | The discount percentage string applied to the project during an active sale, or null. |
| `source_url` | The full itch.io web search URL that corresponds to the executed search request. |

### Notes

- The search interface returns a single page capped at 54 results and does not support pagination parameters.
- The facet parameter only accepts a single predefined itch.io filter code, such as pricing filters (m.free, m.paid, m.demo) or platform filters (p.windows, p.osx, p.linux, p.android, p.ios, p.web).
- For paginated category browsing rather than keyword search, use [itch/browse-projects](browse-projects.md).
- To retrieve detailed metadata and download configurations for a specific project returned in the list, pass the project URL or ID to [itch/get-project](get-project.md).
- Data comes from itch.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/itch/search-projects.json`](../../../catalog/models/itch/search-projects.json) · Store page: https://www.sandbase.ai/model/itch/search-projects
