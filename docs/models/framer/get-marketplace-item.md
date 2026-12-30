# Framer Marketplace Templates & Plugins Get Marketplace Item API: pricing, parameters and code examples

`framer/get-marketplace-item` · data API · Framer Marketplace Templates & Plugins · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/framer-marketplace-templates-plugins.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=framer%2Fget-marketplace-item#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting details of a specific Framer template, plugin, or component by URL or kind + slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=framer%2Fget-marketplace-item#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=framer%2Fget-marketplace-item#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "framer/get-marketplace-item", "url": "https://www.framer.com/marketplace/templates/rec/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('framer/get-marketplace-item', {'url': 'https://www.framer.com/marketplace/templates/rec/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("framer/get-marketplace-item", {
  "url": "https://www.framer.com/marketplace/templates/rec/"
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
	result, err := c.Run(ctx, "framer/get-marketplace-item", sandbase.Params{
		"url": "https://www.framer.com/marketplace/templates/rec/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/framer/get-marketplace-item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full https://www.framer.com/marketplace/<kind>/<slug>/ URL or path like 'templates/rec' or 'plugins/mcp'.  |

## Details

This API returns detailed metadata for a specific Framer template, plugin, or component, including creator information, category, pricing, and preview assets. It requires an item identifier passed either as a complete Framer Marketplace URL or as a relative path containing the item kind and slug.

### Use cases

- Displaying detailed preview cards for Framer templates or plugins inside custom directories.
- Checking whether a specific Framer marketplace item is free or paid before linking to it.
- Retrieving the primary preview image and short description to construct dynamic link unfurls.
- Auditing creator attribution and profile links across saved Framer marketplace assets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/framer/get-marketplace-item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.framer.com/marketplace/templates/rec/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full https://www.framer.com/marketplace/<kind>/<slug>/ URL or path like 'templates/rec' or 'plugins/mcp'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "Photography",
  "creator_name": "Mickael zimmer",
  "creator_url": "https://www.framer.com/@mickael-zimmer/",
  "currency": "USD",
  "description": "Minimalist Portfolio Template",
  "image_url": "https://y4pdgnepgswqffpt.public.blob.vercel-storage.com/media/f262e31d-c4ea-42ed-b7b3-de6184206e4d/ecx6anh5",
  "kind": "templates",
  "name": "Rec",
  "price": "0",
  "slug": "rec",
  "source_url": "https://www.framer.com/marketplace/templates/rec/",
  "url": "https://www.framer.com/marketplace/templates/rec/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The title or display name of the marketplace item. |
| `kind` | The type of marketplace item, such as templates or plugins. |
| `slug` | The unique URL slug identifying the item within its marketplace section. |
| `category` | The primary category assigned to the item, such as Photography. |
| `description` | The summary text or tagline describing the item. |
| `price` | The cost of the item represented as a string, where 0 indicates a free item. |
| `currency` | The ISO currency code for the item price, such as USD. |
| `creator_name` | The name of the user or agency that authored the item. |
| `creator_url` | The full URL to the creator's profile page on Framer. |
| `image_url` | The direct public URL to the main preview image asset. |

### Notes

- The url input accepts either a full Framer marketplace URL or a relative path such as 'templates/rec' or 'plugins/mcp'.
- Prices are returned as string representations of numbers rather than raw integers or floats.
- To obtain valid slugs and URLs to query, use [framer/list-templates](list-templates.md) or [framer/list-plugins](list-plugins.md).
- Data comes from Framer Marketplace Templates & Plugins and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/framer/get-marketplace-item.json`](../../../catalog/models/framer/get-marketplace-item.json) · Store page: https://www.sandbase.ai/model/framer/get-marketplace-item
