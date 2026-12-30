# Thorlabs Categories API: pricing, parameters and code examples

`thorlabs/categories` · data API · Thorlabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/thorlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=thorlabs%2Fcategories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to discover the catalogue structure; feed child slugs of kind 'category' back into categories and slugs of kind 'family' into family.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=thorlabs%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=thorlabs%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "thorlabs/categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('thorlabs/categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("thorlabs/categories", {});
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
	result, err := c.Run(ctx, "thorlabs/categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/thorlabs/categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted thorlabs.com category page URL, e.g. https://www.thorlabs.com/manual-stages. Use instead of slug.  |
| `slug` | string |  | Category page slug, e.g. manual-stages or motion-control. Defaults to main-visual-navigation (the root). Pattern: ^/?[A-Za-z0-9][A-Za-z0-9._-]{0,200}$.  |

## Details

This API retrieves a single category node from the Thorlabs product taxonomy, including its breadcrumb path and list of child navigation tiles. It accepts either a category slug or a full Thorlabs category page URL. Omitting both parameters defaults to the root 'All Products' category node.

### Use cases

- Traverse the top-level Thorlabs taxonomy to map out all parent product categories.
- Identify whether a given category tile leads to a sub-category or a leaf product family.
- Collect category image URLs and titles to build custom navigation menus.
- Extract product family slugs to query the family details API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/thorlabs/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Category page slug, e.g. manual-stages or motion-control. Defaults to main-visual-navigation (the root). Pattern: ^/?[A-Za-z0-9][A-Za-z0-9._-]{0,200}$. |
| `url` | string | No | A pasted thorlabs.com category page URL, e.g. https://www.thorlabs.com/manual-stages. Use instead of slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumb": [
    {
      "name": "All Products",
      "url": "https://www.thorlabs.com/main-visual-navigation"
    }
  ],
  "child_count": 40,
  "children": [
    {
      "content_id": 441224,
      "guide_id": 2189,
      "image_url": "https://thorlabsdrawingfiles.blob.core.windows.net/photonsupportdocs/V18/g2189_imagingsystems9_mvn.jpg",
      "kind": "category",
      "name": "Imaging Systems",
      "object_group_id": null,
      "slug": "imaging-systems",
      "url": "https://www.thorlabs.com/imaging-systems"
    }
  ],
  "content_id": 441223,
  "guide_id": 1,
  "image_url": null,
  "name": "All Products",
  "observed_at_ms": 1798474375968,
  "overview_html": null,
  "parent_url": "https://www.thorlabs.com/en",
  "slug": "main-visual-navigation",
  "url": "https://www.thorlabs.com/main-visual-navigation"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The display name of the current category node. |
| `slug` | The URL slug identifier for the current category node. |
| `child_count` | Total count of child tiles available under this category. |
| `breadcrumb[].name` | Display name of an ancestor category in the hierarchical path. |
| `breadcrumb[].url` | Full web URL to the ancestor category page. |
| `children[].name` | Display title of the child tile. |
| `children[].slug` | URL slug of the child item, used to query subsequent category or family endpoints. |
| `children[].kind` | Classification of the child tile, typically 'category' for intermediate nodes or 'family' for product groups. |
| `children[].image_url` | Direct link to the preview image associated with the child tile. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the category node data was collected. |

### Notes

- You can query by either `slug` or `url`; if neither is supplied, the API returns the root category with slug `main-visual-navigation`.
- Slugs from items where `children[].kind` is 'category' can be queried back into this endpoint, while items of kind 'family' should be passed to [thorlabs/family](family.md).
- Fields such as `overview_html` and `image_url` can be `null` on higher-level taxonomy nodes.
- Data comes from Thorlabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/thorlabs/categories.json`](../../../catalog/models/thorlabs/categories.json) · Store page: https://www.sandbase.ai/model/thorlabs/categories
