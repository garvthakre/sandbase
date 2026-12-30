# Are.na User Channels API: pricing, parameters and code examples

`are-na/user-channels` · data API · Are.na · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/are-na.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=are-na%2Fuser-channels#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After user or a search hit on a person: list their channels, then channel_contents for each.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fuser-channels#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fuser-channels#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "are-na/user-channels", "user": "innuendo-by-nguyen-do"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('are-na/user-channels', {'user': 'innuendo-by-nguyen-do'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("are-na/user-channels", {
  "user": "innuendo-by-nguyen-do"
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
	result, err := c.Run(ctx, "are-na/user-channels", sandbase.Params{
		"user": "innuendo-by-nguyen-do",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/are-na/user-channels` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `per` | number |  | Per.  |
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `user` | string | yes | Numeric user id or slug. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$.  |

## Details

Returns a paginated list of Are.na channels owned by a specific user. It requires a numeric user ID or user slug, and accepts optional parameters for page number, items per page, and sort order. Each entry includes channel metadata, descriptions, counts, and owner profile information.

### Use cases

- List all public channels created by a user after finding their profile via search.
- Fetch a creator's channel slugs to queue up detailed content requests.
- Display an index of an author's research topics sorted by their latest update.
- Monitor newly created channels for a specific Are.na user.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/are-na/user-channels" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user": "innuendo-by-nguyen-do"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `per` | number | No | Per. |
| `sort` | string | No | Sort. |
| `user` | string | Yes | Numeric user id or slug. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "channels": [
    {
      "api_url": "https://api.are.na/v3/channels/jean-luc-godard-1524180259",
      "counts": {
        "blocks": 0,
        "channels": 0,
        "collaborators": 0,
        "contents": 0
      },
      "created_at": "2018-04-19T23:24:19Z",
      "description": {
        "html": "<p>The works and influences of director and screenwriter Monsieur Jean-Luc Godard. Compiled by Innuendo by Nguyen Do</p>",
        "markdown": "The works and influences of director and screenwriter Monsieur Jean-Luc Godard. Compiled by Innuendo by Nguyen Do",
        "plain": "The works and influences of director and screenwriter Monsieur Jean-Luc Godard. Compiled by Innuendo by Nguyen Do"
      },
      "id": 182467,
      "owner": {
        "avatar": "https://static.avatars.are.na/53459/large_fba8819e761c9c85f81b351fd9b84b5d.jpg?1698158947",
        "id": 53459,
        "name": "Innuendo by Nguyen Do",
        "slug": "innuendo-by-nguyen-do",
        "type": "User",
        "url": "https://www.are.na/innuendo-by-nguyen-do",
        "username": "innuendo-by-nguyen-do"
      },
      "slug": "jean-luc-godard-1524180259",
      "state": "available",
      "title": "JEAN-LUC GODARD",
      "updated_at": "2018-04-21T23:40:59Z",
      "url": "https://www.are.na/innuendo-by-nguyen-do/jean-luc-godard-1524180259",
      "visibility": "public"
    }
  ],
  "next_page": null,
  "observed_at_ms": 1798473005613,
  "page": 1,
  "per": 24,
  "sort": "updated_at_desc",
  "total_count": 15,
  "total_pages": 1,
  "user": "innuendo-by-nguyen-do"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `channels[].id` | Unique integer identifier for the channel. |
| `channels[].title` | Display title of the channel. |
| `channels[].slug` | URL-safe string identifier for the channel. |
| `channels[].visibility` | Access level of the channel, such as public. |
| `channels[].counts.contents` | Total count of items contained inside the channel. |
| `channels[].description.plain` | Channel description rendered as plain text without formatting. |
| `channels[].updated_at` | Timestamp indicating when the channel was last modified, in ISO 8601 UTC format. |
| `page` | Current page number of the returned results. |
| `total_count` | Total number of channels matching the query across all pages. |
| `next_page` | Next page number, or null if there are no additional pages. |

### Notes

- Identify the user using either their numeric ID or handle slug matching the pattern `^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$`.
- Navigate multi-page results using `page` and `per`, checking `next_page` to confirm if more results exist.
- To retrieve the blocks and sub-channels within any listed channel, pass its slug or ID to [are-na/channel-contents](channel-contents.md).
- Data comes from Are.na and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/are-na/user-channels.json`](../../../catalog/models/are-na/user-channels.json) · Store page: https://www.sandbase.ai/model/are-na/user-channels
