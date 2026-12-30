# Kenney game assets Get Asset API: pricing, parameters and code examples

`kenney-nl/get-asset` · data API · Kenney game assets · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kenney-game-assets.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kenney-nl%2Fget-asset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get details for a Kenney game asset pack using its slug or page URL. Retrieve metadata, preview images, license info, and direct zip download links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kenney-nl%2Fget-asset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kenney-nl%2Fget-asset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kenney-nl/get-asset", "slug": "brick-kit"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kenney-nl/get-asset', {'slug': 'brick-kit'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kenney-nl/get-asset", {
  "slug": "brick-kit"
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
	result, err := c.Run(ctx, "kenney-nl/get-asset", sandbase.Params{
		"slug": "brick-kit",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kenney-nl/get-asset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Asset page URL, https://kenney.nl/assets/{slug}; www. and http:// are accepted.  |
| `slug` | string |  | Pack slug as in https://kenney.nl/assets/{slug}. Pattern: ^[a-z0-9][a-z0-9-]{0,79}$.  |

## Details

This API retrieves full details for a single Kenney game asset pack using its URL slug or page URL. It returns metadata including pack names, categories, tags, file counts, license details, preview images, version history, and direct zip download URLs. Use identifiers retrieved from list endpoints like [kenney-nl/search-assets](search-assets.md) to request complete asset records.

### Use cases

- Retrieve temporary direct download URLs to automate game asset ingestion into build pipelines.
- Display detailed pack previews, sample images, and license information inside asset management tools.
- Track updates to specific asset packs by comparing the latest version against historical release entries.
- Suggest relevant complementary game assets to users using the recommended related packs list.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kenney-nl/get-asset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "brick-kit"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Pack slug as in https://kenney.nl/assets/{slug}. Pattern: ^[a-z0-9][a-z0-9-]{0,79}$. |
| `url` | string | No | Asset page URL, https://kenney.nl/assets/{slug}; www. and http:// are accepted. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "3D",
  "download_url": "https://kenney.nl/download/6173736574732f627269636b2d6b6974/164b0530003a6bfa34c8c4a5b970eacfc5df1e570e226bf9e138da5878b6f024?expires=1798478477",
  "features": [
    "Animated"
  ],
  "file_count": 300,
  "latest_version": "1.2",
  "license": {
    "name": "CC0 License",
    "url": "https://creativecommons.org/publicdomain/zero/1.0/"
  },
  "name": "Brick Kit",
  "observed_at_ms": 1798478177222,
  "preview_image_url": "https://kenney.nl/media/pages/assets/brick-kit/39fa9865b3-1798455163/preview.png",
  "related": [
    {
      "category": "2D",
      "name": "Brick Pack",
      "series": null,
      "slug": "brick-pack",
      "thumbnail_url": "https://kenney.nl/media/pages/assets/brick-pack/9cebe2fff0-1797791441/sample-400x-q86.webp",
      "url": "https://kenney.nl/assets/brick-pack"
    }
  ],
  "release_year": 2024,
  "sample_image_urls": [
    "https://kenney.nl/media/pages/assets/brick-kit/9127eb4267-1798455169/sample.png"
  ],
  "series": null,
  "slug": "brick-kit",
  "tags": [
    "brick"
  ],
  "url": "https://kenney.nl/assets/brick-kit",
  "versions": [
    {
      "date": "2026-12-28",
      "note": null,
      "version": "1.2"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `download_url` | The direct zip archive download URL, which contains a signed expiration timestamp query parameter. |
| `file_count` | The total count of individual files included within the asset pack. |
| `license.name` | The legal name of the license under which the assets are distributed, such as CC0 License. |
| `preview_image_url` | The absolute URL pointing to the primary preview image representing the asset pack. |
| `sample_image_urls[]` | Absolute URLs pointing to secondary sample and showcase images for the asset pack. |
| `related[].slug` | The URL slug identifier for an asset pack recommended as related content. |
| `versions[].date` | The release date for a specific version iteration, formatted as YYYY-MM-DD. |
| `versions[].version` | The semantic version identifier for an update release, such as 1.2. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds indicating when the asset data was captured. |

### Notes

- You must provide either a `slug` matching `^[a-z0-9][a-z0-9-]{0,79}$` or the full Kenney asset `url`; unlisted slugs return a not found response.
- The `download_url` is a time-limited signed link; download the asset immediately after making this request rather than storing the URL.
- You can discover valid slugs and URLs by querying [kenney-nl/search-assets](search-assets.md) or [kenney-nl/latest-assets](latest-assets.md).
- Data comes from Kenney game assets and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kenney-nl/get-asset.json`](../../../catalog/models/kenney-nl/get-asset.json) · Store page: https://www.sandbase.ai/model/kenney-nl/get-asset
