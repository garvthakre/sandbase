# Are.na Block API: pricing, parameters and code examples

`are-na/block` · data API · Are.na · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/are-na.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=are-na%2Fblock#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a block id from search or channel_contents and want the full record (all image sizes, text in markdown/html/plain).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fblock#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fblock#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "are-na/block", "id": "48086818"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('are-na/block', {'id': '48086818'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("are-na/block", {
  "id": "48086818"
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
	result, err := c.Run(ctx, "are-na/block", sandbase.Params{
		"id": "48086818",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/are-na/block` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Numeric block id, e.g. 48086818. Pattern: ^[0-9]{1,12}$.  |
| `url` | string |  | Block page URL https://www.are.na/block/{id}. Provide either id or url. Pattern: ^https?://(www\.)?are\.na/block/[0-9]+.  |

## Details

Returns complete metadata for a single Are.na block using either its numeric ID or block page URL. The response includes the block's type, title, descriptions in multiple text formats, image sizes, original source links, attachments or embeds, and creator details.

### Use cases

- Fetching image renditions and pixel dimensions for a block discovered via search or channel listings.
- Extracting plain text, HTML, or Markdown descriptions attached to a saved block.
- Accessing external source metadata such as provider names and target URLs for link-type blocks.
- Retrieving author attribution and creation timestamps for a specific block record.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/are-na/block" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "48086818"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Numeric block id, e.g. 48086818. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | Block page URL https://www.are.na/block/{id}. Provide either id or url. Pattern: ^https?://(www\.)?are\.na/block/[0-9]+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "block": {
    "api_url": "https://api.are.na/v3/blocks/48086818",
    "attachment": null,
    "comment_count": 0,
    "content": null,
    "created_at": "2026-07-21T09:59:01Z",
    "description": {
      "html": "<p>An independent guide to Belgrade’s post-war modernist heritage</p>",
      "markdown": "An independent guide to Belgrade’s post-war modernist heritage",
      "plain": "An independent guide to Belgrade’s post-war modernist heritage"
    },
    "embed": null,
    "id": 48086818,
    "image": {
      "alt_text": null,
      "content_type": "image/png",
      "height": 2560,
      "large": "https://images.are.na/eyJidWNrZXQiOiJhcmVuYV9pbWFnZXMiLCJrZXkiOiI0ODA4NjgxOC9vcmlnaW5hbF9kNTk1NDhlMDZlYzVlZGE1Zjg3NGVjMzIyMjQxN2RjZS5wbmciLCJlZGl0cyI6eyJyZXN...",
      "medium": "https://images.are.na/eyJidWNrZXQiOiJhcmVuYV9pbWFnZXMiLCJrZXkiOiI0ODA4NjgxOC9vcmlnaW5hbF9kNTk1NDhlMDZlYzVlZGE1Zjg3NGVjMzIyMjQxN2RjZS5wbmciLCJlZGl0cyI6eyJyZXN...",
      "small": "https://images.are.na/eyJidWNrZXQiOiJhcmVuYV9pbWFnZXMiLCJrZXkiOiI0ODA4NjgxOC9vcmlnaW5hbF9kNTk1NDhlMDZlYzVlZGE1Zjg3NGVjMzIyMjQxN2RjZS5wbmciLCJlZGl0cyI6eyJyZXN...",
      "square": "https://images.are.na/eyJidWNrZXQiOiJhcmVuYV9pbWFnZXMiLCJrZXkiOiI0ODA4NjgxOC9vcmlnaW5hbF9kNTk1NDhlMDZlYzVlZGE1Zjg3NGVjMzIyMjQxN2RjZS5wbmciLCJlZGl0cyI6eyJyZXN...",
      "src": "https://d2w9rnfcy7mm78.cloudfront.net/48086818/original_d59548e06ec5eda5f874ec3222417dce.png?1784627951",
      "width": 2560
    },
    "source": {
      "provider_name": "belgrade.klmln.com",
      "provider_url": "https://belgrade.klmln.com",
      "title": "Architecture of Socialist-Era Belgrade",
      "url": "https://belgrade.klmln.com/"
    },
    "state": "available",
    "title": "Architecture of Socialist-Era Belgrade",
    "type": "Link",
    "updated_at": "2026-12-27T00:13:21Z",
    "url": "https://www.are.na/block/48086818",
    "user": {
      "avatar": "https://static.avatars.are.na/81520/large_4bc0c217db233428e1eadfd4eed12874.jpg?1547480570",
      "id": 81520,
      "name": "Ilnur Kalimullin",
      "slug": "ilnur-kalimullin",
      "type": "User",
      "url": "https://www.are.na/ilnur-kalimullin",
      "username": "ilnur-kalimullin"
    },
    "visibility": "public"
  },
  "observed_at_ms": 1798476421990
}
```

### Response fields

| Field | Meaning |
|---|---|
| `block.id` | Unique numeric identifier for the block. |
| `block.type` | The format or kind of block, such as Link, Image, Text, or Attachment. |
| `block.description.markdown` | The block description formatted as Markdown text. |
| `block.image.src` | URL pointing to the original uploaded image file. |
| `block.image.width` | Width of the source image in pixels. |
| `block.source.url` | The destination URL for external links and web clippings. |
| `block.user.username` | Username of the user who added or created the block. |
| `block.created_at` | ISO 8601 UTC timestamp indicating when the block was created. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the block data was fetched. |

### Notes

- You must provide either an 'id' (1 to 12 digits) or a 'url' matching 'https://www.are.na/block/{id}'.
- Depending on the block's 'type', fields such as 'attachment', 'embed', 'content', and 'image' may be null.
- To view the channels that include this block, use [are-na/block-connections](block-connections.md).
- Data comes from Are.na and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/are-na/block.json`](../../../catalog/models/are-na/block.json) · Store page: https://www.sandbase.ai/model/are-na/block
