# Spreaker User Profile API: pricing, parameters and code examples

`spreaker/get-user` · data API · Spreaker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spreaker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spreaker%2Fget-user#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a user_id (author_id on shows/episodes) or a spreaker.com/user/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Fget-user#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Fget-user#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spreaker/get-user", "user_id": 17859931}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spreaker/get-user', {'user_id': 17859931})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spreaker/get-user", {
  "user_id": 17859931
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
	result, err := c.Run(ctx, "spreaker/get-user", sandbase.Params{
		"user_id": 17859931,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spreaker/get-user` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.spreaker.com/user/{slug}--{user_id} URL (the id after the final `--` is used).  |
| `user_id` | number |  | Spreaker user id (author_id on shows and episodes).  |

## Details

This API retrieves public profile metadata for a Spreaker publishing account, including the creator's name, profile images, subscription tier, and content counts. Requests accept either a numeric Spreaker user ID or a canonical user profile URL.

### Use cases

- Resolve author IDs from show or episode metadata into readable creator profiles.
- Display author avatars and display names on podcast directory pages.
- Determine a publisher's account plan and total number of published shows.
- Audit follower and following counts across creator accounts on Spreaker.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spreaker/get-user" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 17859931}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | No | A www.spreaker.com/user/{slug}--{user_id} URL (the id after the final `--` is used). |
| `user_id` | number | No | Spreaker user id (author_id on shows and episodes). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": null,
  "followers_count": 0,
  "followings_count": 0,
  "fullname": "The Podcast Network",
  "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/943e3354de093dbff21a19c351099b63.jpg",
  "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/943e3354de093dbff21a19c351099b63.jpg",
  "kind": "producer",
  "observed_at_ms": 1798478140451,
  "plan": "prime",
  "shows_count": 500,
  "site_url": "https://www.spreaker.com/user/the-podcast-network--17859931",
  "user_id": 17859931,
  "username": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `user_id` | Unique numeric identifier for the Spreaker account. |
| `fullname` | Display name configured on the user's public profile. |
| `kind` | Account role category on the platform, such as "producer". |
| `plan` | Publishing subscription tier assigned to the account, such as "prime". |
| `shows_count` | Total count of podcast shows created under this account. |
| `followers_count` | Total number of accounts following this user. |
| `image_url` | Direct URL to the resized square profile image. |
| `site_url` | Web URL pointing to the creator's public profile on spreaker.com. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when this profile data was retrieved. |

### Notes

- You can query by either `user_id` or `url`; when providing a URL, the numeric ID following the final `--` segment is extracted.
- Optional profile fields such as `description` and `username` return `null` when unset by the user.
- Use [spreaker/list-user-shows](list-user-shows.md) with the returned `user_id` to retrieve the shows associated with this account.
- Data comes from Spreaker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spreaker/get-user.json`](../../../catalog/models/spreaker/get-user.json) · Store page: https://www.sandbase.ai/model/spreaker/get-user
