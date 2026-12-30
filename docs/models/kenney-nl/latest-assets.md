# Kenney game assets Latest Assets API: pricing, parameters and code examples

`kenney-nl/latest-assets` · data API · Kenney game assets · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kenney-game-assets.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kenney-nl%2Flatest-assets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One cheap request to see what is new; feed items carry the slug for get_asset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kenney-nl%2Flatest-assets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kenney-nl%2Flatest-assets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kenney-nl/latest-assets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kenney-nl/latest-assets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kenney-nl/latest-assets", {});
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
	result, err := c.Run(ctx, "kenney-nl/latest-assets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kenney-nl/latest-assets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return only the first N feed items (newest first). Omit for the whole feed.  |

## Details

This API returns the 25 most recently released or updated game asset packs from Kenney. It accepts an optional limit parameter to restrict the number of returned items. Each item includes metadata such as the asset pack name, category, publication date, file count, and identifier slug.

### Use cases

- Displaying a feed of newly published game assets on a developer dashboard.
- Polling for recently updated packs to trigger asset download pipelines.
- Retrieving asset slugs to pass directly into detailed asset lookup endpoints.
- Monitoring tags and categories of new releases to notify users of specific asset types.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kenney-nl/latest-assets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the first N feed items (newest first). Omit for the whole feed. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "items": [
    {
      "category": "3D",
      "description": "This 3D pack contains 300 files. It is tagged as: brick, toy, plastic, building",
      "file_count": 300,
      "name": "Brick Kit",
      "preview_image_url": "https://kenney.nl/media/pages/assets/brick-kit/39fa9865b3-1798455163/preview.png",
      "published_at": "2026-12-28T00:00:00Z",
      "series": null,
      "slug": "brick-kit",
      "tags": [
        "brick"
      ],
      "url": "https://kenney.nl/assets/brick-kit"
    }
  ],
  "observed_at_ms": 1798475648292,
  "source_url": "https://kenney.nl/feed",
  "updated_at": "2026-12-28T00:00:00Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of asset pack items returned in the response array. |
| `items[].slug` | The URL-friendly unique identifier for the asset pack. |
| `items[].name` | The display title of the asset pack. |
| `items[].category` | The format or style classification of the assets, such as 3D. |
| `items[].file_count` | The total number of individual asset files included in the pack. |
| `items[].published_at` | The release or update timestamp in UTC ISO 8601 format. |
| `items[].preview_image_url` | Direct URL to the preview image PNG for the asset pack. |
| `items[].tags[]` | Keyword strings associated with the content and style of the asset pack. |
| `items[].series` | The name of the collection the pack belongs to, or null if it is standalone. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the feed was retrieved. |

### Notes

- Use the optional `limit` numeric parameter to restrict the result set to fewer than the default 25 items.
- Asset slugs from `items[].slug` can be passed to [kenney-nl/get-asset](get-asset.md) to fetch full asset details.
- To retrieve older asset releases beyond the feed's 25 items, query [kenney-nl/search-assets](search-assets.md) sorted by release or change date.
- Data comes from Kenney game assets and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kenney-nl/latest-assets.json`](../../../catalog/models/kenney-nl/latest-assets.json) · Store page: https://www.sandbase.ai/model/kenney-nl/latest-assets
