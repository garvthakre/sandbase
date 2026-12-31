# Are.na Content Search API: pricing, parameters and code examples

`are-na/search` · data API · Are.na · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/are-na.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=are-na%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find channels and blocks on a topic; chain the returned ids/slugs into channel, channel_contents, block, block_connections, user and user_channels.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "are-na/search", "query": "brutalist architecture"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('are-na/search', {'query': 'brutalist architecture'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("are-na/search", {
  "query": "brutalist architecture"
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
	result, err := c.Run(ctx, "are-na/search", sandbase.Params{
		"query": "brutalist architecture",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/are-na/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `per` | number |  | Results per page.  |
| `page` | number |  | Page.  |
| `query` | string | yes | Search term, e.g. "brutalist architecture".  |
| `scope` | string |  | all: channels + blocks + users in one ranked list (the only way to get blocks; the site's block-only scope is WAF-blocked); channels: channels only; users: users only.  |

## Details

Searches Are.na for channels, blocks, and users matching a query string. It requires a text query and accepts optional filters for result scope and pagination. Results can be filtered to specific entity types or returned as a combined ranked list.

### Use cases

- Find relevant channels on a topic to fetch their items with the channel contents endpoint.
- Locate specific media blocks such as images or text snippets by keyword.
- Search for Are.na user profiles by name to inspect their public collections.
- Index popular channels and blocks across the platform for research or curation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/are-na/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "brutalist architecture"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `per` | number | No | Results per page. |
| `query` | string | Yes | Search term, e.g. "brutalist architecture". |
| `scope` | string | No | all: channels + blocks + users in one ranked list (the only way to get blocks; the site's block-only scope is WAF-blocked); channels: channels only; users: users only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "blocks": [
    {
      "comment_count": 0,
      "content": null,
      "created_at": "2020-01-23T11:23:40.723Z",
      "description": "Fritz Gerhard Mayr / Fritz Wotruba, Vienna; Austria: 1974–1976\n\nhttps://www.schoolhouse.com/blogs/conversations/brutalist-architecture",
      "id": 5976150,
      "image": {
        "content_type": "image/jpeg",
        "display": "https://images.are.na/eyJidWNrZXQiOiJhcmVuYV9pbWFnZXMiLCJrZXkiOiI1OTc2MTUwL29yaWdpbmFsX2I1NTZmMTUyNjlhMDRmNjA1OTQ4MDg4MjAzYTQ2MmQ0LmpwZyIsImVkaXRzIjp7InJlc2l...",
        "original": "https://d2w9rnfcy7mm78.cloudfront.net/5976150/original_b556f15269a04f605948088203a462d4.jpg?1579778623?bc=0",
        "thumb": "https://images.are.na/eyJidWNrZXQiOiJhcmVuYV9pbWFnZXMiLCJrZXkiOiI1OTc2MTUwL29yaWdpbmFsX2I1NTZmMTUyNjlhMDRmNjA1OTQ4MDg4MjAzYTQ2MmQ0LmpwZyIsImVkaXRzIjp7InJlc2l..."
      },
      "source": {
        "provider_name": "https://cdn.shopify.com",
        "provider_url": "https://cdn.shopify.com",
        "title": "00_2015.01.18_kra2343_printd800.jpg.2802674.jpg?v=1555696705",
        "url": "https://cdn.shopify.com/s/files/1/1159/3118/files/00_2015.01.18_KRA2343_printD800.jpg.2802674.jpg?v=1555696705"
      },
      "title": "Brutalist Architecture",
      "type": "Image",
      "updated_at": "2026-11-29T04:46:45.416Z",
      "url": "https://www.are.na/block/5976150",
      "user": {
        "id": 123522,
        "name": "sarah palacat",
        "slug": "sarah-palacat"
      },
      "visibility": "public"
    }
  ],
  "channels": [
    {
      "contents_count": 14,
      "created_at": "2021-10-11T18:09:30.815Z",
      "description": null,
      "follower_count": 9,
      "id": 1252275,
      "owner": {
        "id": 232639,
        "name": "Ran Luo",
        "slug": "ran-luo",
        "type": "User"
      },
      "slug": "brutalist-architecture-vbf91p8b5vm",
      "title": "Brutalist Architecture",
      "updated_at": "2026-12-11T12:04:45.725Z",
      "url": "https://www.are.na/ran-luo/brutalist-architecture-vbf91p8b5vm",
      "visibility": "closed"
    }
  ],
  "count": 24,
  "next_page": 2,
  "observed_at_ms": 1798473004361,
  "page": 1,
  "per": 24,
  "query": "brutalist architecture",
  "scope": "all",
  "total_pages": 295,
  "users": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `blocks[].id` | Unique integer identifier for the block. |
| `blocks[].type` | Classification of the block content, such as Image, Text, or Link. |
| `blocks[].image.display` | URL to the resized display version of the block image. |
| `channels[].slug` | URL-safe string identifier for the channel. |
| `channels[].contents_count` | Total count of blocks and connections contained in the channel. |
| `channels[].owner.slug` | URL-safe slug for the user who owns the channel. |
| `next_page` | Integer indicating the next page index, or null if on the last page. |
| `total_pages` | Total number of result pages available for the given query and page size. |

### Notes

- Setting `scope` to `all` is the only way to return blocks; `channels` and `users` scopes return only their respective entities.
- Pagination is controlled by `page` and `per`, with `next_page` returning `null` when no further results exist.
- Identifiers and slugs from the results can be passed directly to [are-na/channel](channel.md) or [are-na/block](block.md) for full details.
- Data comes from Are.na and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/are-na/search.json`](../../../catalog/models/are-na/search.json) · Store page: https://www.sandbase.ai/model/are-na/search
