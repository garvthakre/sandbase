# Are.na Channel Contents API: pricing, parameters and code examples

`are-na/channel-contents` · data API · Are.na · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/are-na.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=are-na%2Fchannel-contents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After channel or search: list what a channel contains.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fchannel-contents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fchannel-contents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "are-na/channel-contents", "channel": "brutalist-architecture-1524748625"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('are-na/channel-contents', {'channel': 'brutalist-architecture-1524748625'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("are-na/channel-contents", {
  "channel": "brutalist-architecture-1524748625"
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
	result, err := c.Run(ctx, "are-na/channel-contents", sandbase.Params{
		"channel": "brutalist-architecture-1524748625",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/are-na/channel-contents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `per` | number |  | Per.  |
| `page` | number |  | Page.  |
| `sort` | string |  | position_* is the channel's manual order (the web app shows position_desc: newest connection first).  |
| `channel` | string | yes | Numeric channel id or slug. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$.  |

## Details

This API retrieves a paginated list of blocks and sub-channels connected to a specified Are.na channel. It requires a channel ID or slug, and supports optional parameters for pagination and sorting.

### Use cases

- Rendering media grids and lists from a curated Are.na channel.
- Traversing nested channel hierarchies to discover related sub-channels.
- Extracting source URLs and full-resolution image assets linked in a channel.
- Syncing channel contents and connection timestamps to an external database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/are-na/channel-contents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"channel": "brutalist-architecture-1524748625"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `channel` | string | Yes | Numeric channel id or slug. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$. |
| `page` | number | No | Page. |
| `per` | number | No | Per. |
| `sort` | string | No | position_* is the channel's manual order (the web app shows position_desc: newest connection first). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "channel": "brutalist-architecture-1524748625",
  "items": [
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
      "channel": null,
      "connection": {
        "connected_at": "2026-07-21T10:16:35Z",
        "connected_by": {
          "avatar": "https://static.avatars.are.na/81520/large_4bc0c217db233428e1eadfd4eed12874.jpg?1547480570",
          "id": 81520,
          "name": "Ilnur Kalimullin",
          "slug": "ilnur-kalimullin",
          "type": "User",
          "url": "https://www.are.na/ilnur-kalimullin",
          "username": "ilnur-kalimullin"
        },
        "id": 101363336,
        "pinned": false,
        "position": 4
      },
      "kind": "block"
    }
  ],
  "next_page": null,
  "observed_at_ms": 1798472999133,
  "page": 1,
  "per": 24,
  "sort": "position_desc",
  "total_count": 4,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].kind` | The classification of the connected item, returned as either 'block' or 'channel'. |
| `items[].block.id` | Unique numeric identifier for the block. |
| `items[].block.type` | Type of block, such as 'Link', 'Image', 'Text', 'Attachment', or 'Embed'. |
| `items[].block.image.src` | URL to the original full-size image file. |
| `items[].channel.slug` | URL-safe slug identifier for a connected sub-channel. |
| `items[].connection.id` | Unique numeric identifier for the connection relationship. |
| `items[].connection.position` | Integer indicating the manual display order of the item within the channel. |
| `items[].connection.connected_at` | ISO 8601 timestamp showing when the item was connected to the channel. |
| `next_page` | The integer number for the subsequent page, or null if no further pages exist. |
| `total_count` | Total number of connected items in the channel across all pages. |

### Notes

- The channel parameter accepts either a numeric channel ID or a slug string matching the pattern ^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$.
- Paginate through results by incrementing page until next_page returns null.
- To retrieve channel-level metadata and collaborator counts instead of individual items, use [are-na/channel](channel.md).
- Individual block attributes can be inspected in detail using [are-na/block](block.md).
- Data comes from Are.na and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/are-na/channel-contents.json`](../../../catalog/models/are-na/channel-contents.json) · Store page: https://www.sandbase.ai/model/are-na/channel-contents
