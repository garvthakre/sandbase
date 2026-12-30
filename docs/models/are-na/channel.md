# Are.na Channel API: pricing, parameters and code examples

`are-na/channel` · data API · Are.na · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/are-na.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=are-na%2Fchannel#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a channel id/slug from search, channel_contents, block_connections or user_channels and want its metadata; use channel_contents for the blocks inside it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fchannel#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fchannel#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "are-na/channel", "channel": "brutalist-architecture-1524748625"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('are-na/channel', {'channel': 'brutalist-architecture-1524748625'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("are-na/channel", {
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
	result, err := c.Run(ctx, "are-na/channel", sandbase.Params{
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

Same call via the path form: `POST /v1/api/are-na/channel` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Channel page URL https://www.are.na/{owner_slug}/{channel_slug}. Provide either channel or url. Pattern: ^https?://(www\.)?are\.na/[^/?#]+/[^/?#]+.  |
| `channel` | string |  | Numeric channel id (185484) or slug (brutalist-architecture-1524748625). Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$.  |

## Details

This API retrieves metadata for a single Are.na channel, including its title, description, owner details, item counts, and visibility status. It accepts either a numeric channel ID, a channel slug, or a full Are.na channel URL. It returns channel-level attributes rather than the individual items contained inside the channel.

### Use cases

- Displaying channel summary cards with the title, description, and author profile.
- Checking total item counts before fetching the contents of a channel.
- Verifying channel visibility and status before linking to it in an application.
- Tracking channel modification dates to determine if new items have been added.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/are-na/channel" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"channel": "brutalist-architecture-1524748625"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `channel` | string | No | Numeric channel id (185484) or slug (brutalist-architecture-1524748625). Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$. |
| `url` | string | No | Channel page URL https://www.are.na/{owner_slug}/{channel_slug}. Provide either channel or url. Pattern: ^https?://(www\.)?are\.na/[^/?#]+/[^/?#]+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://api.are.na/v3/channels/brutalist-architecture-1524748625",
  "counts": {
    "blocks": 3,
    "channels": 1,
    "collaborators": 0,
    "contents": 4
  },
  "created_at": "2018-04-26T13:17:05Z",
  "description": {
    "html": "<p>Brutalist architecture as compiled by Innuendo by Nguyen Do</p>",
    "markdown": "Brutalist architecture as compiled by Innuendo by Nguyen Do",
    "plain": "Brutalist architecture as compiled by Innuendo by Nguyen Do"
  },
  "id": 185484,
  "observed_at_ms": 1798476424035,
  "owner": {
    "avatar": "https://static.avatars.are.na/53459/large_fba8819e761c9c85f81b351fd9b84b5d.jpg?1698158947",
    "id": 53459,
    "name": "Innuendo by Nguyen Do",
    "slug": "innuendo-by-nguyen-do",
    "type": "User",
    "url": "https://www.are.na/innuendo-by-nguyen-do",
    "username": "innuendo-by-nguyen-do"
  },
  "slug": "brutalist-architecture-1524748625",
  "state": "available",
  "title": "BRUTALIST ARCHITECTURE",
  "updated_at": "2026-07-21T10:16:35Z",
  "url": "https://www.are.na/innuendo-by-nguyen-do/brutalist-architecture-1524748625",
  "visibility": "public"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique integer identifier for the channel. |
| `title` | Title of the channel as a string. |
| `slug` | URL-safe slug string identifying the channel. |
| `visibility` | Visibility setting of the channel, such as 'public'. |
| `counts.contents` | Total integer count of items contained in the channel, combining blocks and nested channels. |
| `description.plain` | Channel description formatted as plain text. |
| `owner.username` | Username string of the user who owns the channel. |
| `created_at` | ISO 8601 UTC timestamp indicating when the channel was created. |
| `updated_at` | ISO 8601 UTC timestamp indicating when the channel was last updated. |

### Notes

- Requests require either the `channel` parameter (numeric ID or slug) or the `url` parameter (full Are.na URL).
- Private channels cannot be accessed without proper authorization and return a not_found error.
- This endpoint provides metadata only; to fetch the individual items inside the channel, use [are-na/channel-contents](channel-contents.md).
- Data comes from Are.na and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/are-na/channel.json`](../../../catalog/models/are-na/channel.json) · Store page: https://www.sandbase.ai/model/are-na/channel
