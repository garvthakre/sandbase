# itch.io Project Details API: pricing, parameters and code examples

`itch/get-project` · data API · itch.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/itch-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=itch%2Fget-project#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After browse_projects, search_projects or autocomplete returned a project URL, or when the caller pastes one.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=itch%2Fget-project#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=itch%2Fget-project#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "itch/get-project", "url": "https://kaylousberg.itch.io/furniture-bits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('itch/get-project', {'url': 'https://kaylousberg.itch.io/furniture-bits'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("itch/get-project", {
  "url": "https://kaylousberg.itch.io/furniture-bits"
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
	result, err := c.Run(ctx, "itch/get-project", sandbase.Params{
		"url": "https://kaylousberg.itch.io/furniture-bits",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/itch/get-project` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Project URL, https://{creator}.itch.io/{slug}. Pattern: `^https?://[a-z0-9]([a-z0-9-]*[a-z0-9])?\.itch\.io/[A-Za-z0-9_-]+/?(\?.*)?$`.  |

## Details

This endpoint retrieves full public details for a single itch.io project page using its canonical project URL. Returned data includes project metadata, pricing structures, download tiers, licenses, ratings, and author information.

### Use cases

- Verify the licensing terms and AI-content disclosure for an asset pack before integrating it into a commercial game.
- Check minimum pricing and per-file cost thresholds for titles found via search or browse endpoints.
- Inspect platform compatibility and file download sizes before presenting options to a desktop client.
- Extract creator profile links, social accounts, and project descriptions to enrich game catalog databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/itch/get-project" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://kaylousberg.itch.io/furniture-bits"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Project URL, https://{creator}.itch.io/{slug}. Pattern: `^https?://[a-z0-9]([a-z0-9-]*[a-z0-9])?\.itch\.io/[A-Za-z0-9_-]+/?(\?.*)?$`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asset_license": {
    "name": "Creative Commons Zero v1.0 Universal",
    "url": "https://itch.io/game-assets/assets-cc0"
  },
  "authors": [
    {
      "text": "Kay Lousberg",
      "url": "https://kaylousberg.itch.io"
    }
  ],
  "classification": "Game assets",
  "content_notes": [
    "No generative AI was used"
  ],
  "creator": {
    "name": "Kay Lousberg",
    "url": "https://kaylousberg.itch.io"
  },
  "description_text": "Get this and 5 other asset packs in the bundle and save 25%!\n\nKayKit : Furniture Bits\n\nThis pack has a bunch of furniture game assets for decorating rooms, d...",
  "description_truncated": false,
  "devlog": [],
  "game_id": "2212926",
  "genres": [
    "Role Playing"
  ],
  "info": [
    {
      "label": "Updated",
      "values": [
        {
          "text": "10 days ago",
          "url": null
        }
      ]
    }
  ],
  "kind": "A downloadable asset pack",
  "links": [
    {
      "text": "Patreon",
      "url": "https://www.patreon.com/kaylousberg"
    }
  ],
  "made_with": [
    "Unity"
  ],
  "observed_at_ms": 1798474127920,
  "platforms": [],
  "pricing": {
    "actual_price_cents": 0,
    "button_note": "Name your own price",
    "button_text": "Download Now",
    "currency": null,
    "min_price_cents": 0,
    "model": "pay_what_you_want",
    "price_text": null
  },
  "rating": {
    "count": 48,
    "value": 5
  },
  "screenshots": [
    "https://img.itch.zone/aW1hZ2UvMjIxMjkyNi8xMzA4ODQzNy5wbmc=/original/BdHfFU.png"
  ],
  "short_description": "Low poly 3D furniture game assets for building interiors and rooms",
  "status": "Released",
  "tags": [
    {
      "name": "3D",
      "slug": "3d"
    }
  ],
  "title": "KayKit : Furniture Bits",
  "uploads": [
    {
      "min_price_text": null,
      "name": "Free",
      "platforms": [],
      "size_text": "3.6 MB"
    }
  ],
  "uploads_note": "Click download now to get access to the following files:",
  "url": "https://kaylousberg.itch.io/furniture-bits"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pricing.model` | Pricing strategy applied to the project, such as pay_what_you_want. |
| `pricing.min_price_cents` | Minimum required payment to download the base project, expressed in integer cents. |
| `asset_license.name` | Formal name of the license governing the project's assets, such as Creative Commons Zero v1.0 Universal. |
| `uploads[].min_price_text` | Minimum payment string required to access a specific downloadable file tier, or null if free. |
| `uploads[].size_text` | Human-readable file size string for a download item, including units like MB. |
| `rating.value` | Average user rating score on a scale up to 5. |
| `content_notes[]` | Author-supplied disclaimers regarding project contents, such as disclosures about generative AI use. |
| `observed_at_ms` | Unix timestamp in milliseconds marking when the project page was scraped. |

### Notes

- The url parameter must match the itch.io subdomain format: https://{creator}.itch.io/{slug}.
- You can obtain valid project URLs using [itch/search-projects](search-projects.md) or [itch/browse-projects](browse-projects.md).
- The uploads array specifies file-level purchase requirements, which can differ from the top-level project minimum price.
- Data comes from itch.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/itch/get-project.json`](../../../catalog/models/itch/get-project.json) · Store page: https://www.sandbase.ai/model/itch/get-project
