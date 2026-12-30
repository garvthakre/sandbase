# Are.na User API: pricing, parameters and code examples

`are-na/user` · data API · Are.na · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/are-na.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=are-na%2Fuser#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a user id/slug (channel owner, block author, search result) and want the profile; use user_channels for their channels.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fuser#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=are-na%2Fuser#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "are-na/user", "user": "innuendo-by-nguyen-do"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('are-na/user', {'user': 'innuendo-by-nguyen-do'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("are-na/user", {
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
	result, err := c.Run(ctx, "are-na/user", sandbase.Params{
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

Same call via the path form: `POST /v1/api/are-na/user` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `user` | string | yes | Numeric user id (53459) or slug (innuendo-by-nguyen-do). Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$.  |

## Details

The Are.na User API returns a single user profile containing details such as display name, bio, avatar URL, account tier, and channel and follower metrics. It accepts a single request parameter with either a numeric user ID or an account slug.

### Use cases

- Display author details and social metrics alongside channel or block data.
- Resolve a text-based username slug into a stable numeric user ID.
- Render a user biography using preformatted HTML, Markdown, or plain text.
- Check an account's subscription tier and creation timestamp for auditing or moderation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/are-na/user" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user": "innuendo-by-nguyen-do"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `user` | string | Yes | Numeric user id (53459) or slug (innuendo-by-nguyen-do). Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,254}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://api.are.na/v3/users/innuendo-by-nguyen-do",
  "avatar": "https://static.avatars.are.na/53459/large_fba8819e761c9c85f81b351fd9b84b5d.jpg?1698158947",
  "badge": null,
  "bio": {
    "html": "<p>Innuendo by Nguyen Do was conceived in 2010 to provide creative, strategy, and production consultation for the moving image. In 2015, award losing founder...",
    "markdown": "Innuendo by Nguyen Do was conceived in 2010 to provide creative, strategy, and production consultation for the moving image. In 2015, award losing founder, c...",
    "plain": "Innuendo by Nguyen Do was conceived in 2010 to provide creative, strategy, and production consultation for the moving image. In 2015, award losing founder, c..."
  },
  "counts": {
    "channels": 15,
    "followers": 12,
    "following": 23
  },
  "created_at": "2018-04-15T02:41:44Z",
  "id": 53459,
  "initials": "IbND",
  "name": "Innuendo by Nguyen Do",
  "observed_at_ms": 1798473004078,
  "slug": "innuendo-by-nguyen-do",
  "tier": "free",
  "updated_at": "2024-07-09T19:31:01Z",
  "url": "https://www.are.na/innuendo-by-nguyen-do",
  "username": "innuendo-by-nguyen-do"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the user account. |
| `slug` | URL-safe username string used in web paths. |
| `name` | Public display name of the user. |
| `avatar` | Direct URL to the user profile avatar image. |
| `bio.plain` | Plain text version of the user biography. |
| `counts.channels` | Total count of channels created by the user. |
| `counts.followers` | Total count of accounts following this user. |
| `tier` | Membership level of the user, such as "free". |
| `created_at` | ISO 8601 timestamp of when the account was registered. |

### Notes

- The `user` parameter accepts either an integer string like "53459" or a slug of up to 255 alphanumeric characters, underscores, and hyphens.
- Biographies are provided simultaneously in `html`, `markdown`, and `plain` formats.
- This endpoint only returns profile metadata and counts; use [are-na/user-channels](user-channels.md) to fetch the user's actual channels.
- Data comes from Are.na and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/are-na/user.json`](../../../catalog/models/are-na/user.json) · Store page: https://www.sandbase.ai/model/are-na/user
