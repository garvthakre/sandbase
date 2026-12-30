# itch.io Autocomplete API: pricing, parameters and code examples

`itch/autocomplete` · data API · itch.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/itch-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=itch%2Fautocomplete#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a partial name to project ids and canonical URLs cheaply before calling get_project.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=itch%2Fautocomplete#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=itch%2Fautocomplete#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "itch/autocomplete", "query": "furniture"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('itch/autocomplete', {'query': 'furniture'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("itch/autocomplete", {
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
	result, err := c.Run(ctx, "itch/autocomplete", sandbase.Params{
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

Same call via the path form: `POST /v1/api/itch/autocomplete` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Query.  |

## Details

This API returns search-box autocomplete suggestions from itch.io, including matching projects, tags, bundles, and jams. It requires a single search query string to generate matching results.

### Use cases

- Populate a live search dropdown as a user types into an itch.io search field.
- Resolve a partial game title into a canonical project ID and URL before requesting detailed metadata.
- Discover featured taxonomy tags related to a specific keyword or asset category.
- Quickly check whether a specific game or bundle name exists on itch.io.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/itch/autocomplete" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "furniture"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bundles": [],
  "games": [
    {
      "contributors": [
        "Kay Lousberg"
      ],
      "cover": "https://img.itch.zone/aW1nLzM0MTI2MTkzLnBuZw==/30x30%23c/%2Fh9q4z.png",
      "game_id": "2212926",
      "name": "KayKit : Furniture Bits",
      "type": "games",
      "url": "https://kaylousberg.itch.io/furniture-bits"
    }
  ],
  "generated_on": "2026-12-28 16:08:47",
  "jams": [],
  "observed_at_ms": 1798474127884,
  "query": "furniture",
  "source_url": "https://itch.io/autocomplete?query=furniture",
  "tags": [
    {
      "default_classification": "assets",
      "id": 648,
      "name": "Furniture",
      "stats": {
        "count": 2022,
        "count_recent": 271
      },
      "type": "featured_tags",
      "url": "/game-assets/tag-furniture"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `games[].game_id` | Unique numeric identifier for the matched project as a string. |
| `games[].name` | Full display title of the matched game or asset. |
| `games[].url` | Direct URL to the project's itch.io page. |
| `games[].cover` | URL to the project's small square thumbnail image. |
| `games[].contributors[]` | Name of a creator or studio credited on the project. |
| `tags[].id` | Numeric identifier for the featured tag. |
| `tags[].name` | Display name of the tag. |
| `tags[].stats.count` | Total count of items categorized under this tag. |
| `tags[].stats.count_recent` | Count of recently updated or published items using this tag. |
| `query` | The search term used to generate the autocomplete suggestions. |

### Notes

- Result categories such as `bundles` and `jams` return empty arrays if no matches are found for the provided query string.
- Use project IDs obtained from `games[].game_id` with [itch/get-project](get-project.md) to retrieve complete project details.
- For comprehensive multi-page search results rather than short autocomplete suggestions, use [itch/search-projects](search-projects.md).
- Data comes from itch.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/itch/autocomplete.json`](../../../catalog/models/itch/autocomplete.json) · Store page: https://www.sandbase.ai/model/itch/autocomplete
