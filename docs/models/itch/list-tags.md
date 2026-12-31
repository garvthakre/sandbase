# itch.io Tag Directory API: pricing, parameters and code examples

`itch/list-tags` · data API · itch.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/itch-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=itch%2Flist-tags#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the exact tag slug to pass to browse_projects.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=itch%2Flist-tags#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=itch%2Flist-tags#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "itch/list-tags", "classification": "assets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('itch/list-tags', {'classification': 'assets'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("itch/list-tags", {
  "classification": "assets"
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
	result, err := c.Run(ctx, "itch/list-tags", sandbase.Params{
		"classification": "assets",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/itch/list-tags` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive substring to match against tag names and slugs.  |
| `classification` | string | yes | assets for game assets, games for games.  |

## Details

This API returns the curated directory of browse tags for an itch.io classification, such as games or assets. It requires a classification parameter and accepts an optional query string to filter results by tag name or slug. Each result provides tag metadata including the display name, slug, relative browse path, and primary status.

### Use cases

- Look up exact tag slugs to pass as filters into [itch/browse-projects](browse-projects.md).
- Populate tag selection dropdowns or search autocomplete menus for game assets and games.
- Filter available tags by substring to locate specific topics or visual styles.
- Identify which tags are flagged as primary classification categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/itch/list-tags" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"classification": "assets"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `classification` | string | Yes | assets for game assets, games for games. |
| `query` | string | No | Optional case-insensitive substring to match against tag names and slugs. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "classification": "assets",
  "count": 707,
  "observed_at_ms": 1798474129174,
  "query": null,
  "source_url": "https://itch.io/tags.json?classification=assets&format=browse",
  "tags": [
    {
      "kind": "tag",
      "name": "128x128",
      "path": "/tag-128x128",
      "primary": true,
      "slug": "128x128"
    }
  ],
  "total": 707
}
```

### Response fields

| Field | Meaning |
|---|---|
| `classification` | The classification category queried, such as assets or games. |
| `count` | The number of tags returned in the current response. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the data was retrieved. |
| `query` | The filter substring applied to tag names and slugs, or null if no query was provided. |
| `tags[].name` | The display name of the tag. |
| `tags[].slug` | The URL-safe string identifier for the tag. |
| `tags[].path` | The relative web path for browsing projects under this tag on itch.io. |
| `tags[].primary` | True if the tag is marked as a primary browse category; otherwise false. |
| `total` | The total number of tags matching the requested classification and query. |

### Notes

- The classification parameter expects values such as assets or games.
- Setting query filters tags using a case-insensitive substring match against both tag names and slugs.
- This list contains curated browse tags; [itch/browse-projects](browse-projects.md) also accepts valid tag slugs that do not appear in this directory.
- Data comes from itch.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/itch/list-tags.json`](../../../catalog/models/itch/list-tags.json) · Store page: https://www.sandbase.ai/model/itch/list-tags
