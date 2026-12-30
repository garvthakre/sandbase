# Instagram Comment Likers API: pricing, parameters and code examples

`instagram/comment-likers` · data API · Instagram · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/instagram.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=instagram%2Fcomment-likers#inspect)

**Price:** variable (reference: $0.0011) · **Modes:** sync

List user accounts that liked a specific Instagram comment using its numeric comment ID.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0011**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=instagram%2Fcomment-likers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=instagram%2Fcomment-likers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "instagram/comment-likers", "commentId": "18094024946698045"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('instagram/comment-likers', {'commentId': '18094024946698045'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("instagram/comment-likers", {
  "commentId": "18094024946698045"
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
	result, err := c.Run(ctx, "instagram/comment-likers", sandbase.Params{
		"commentId": "18094024946698045",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/instagram/comment-likers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Pagination cursor from a previous response's nextCursor.  |
| `commentId` | string | yes | Instagram's numeric comment id, as instagram.post_comments returns it in a comment's id. An id that is not a number is refused as invalid input, with no charge.  |

## Details

This API retrieves the accounts that liked a designated Instagram comment. It requires a numeric comment ID and supports cursor-based pagination for additional results. Each record includes the user's handle, display name, account ID, avatar URL, and privacy and verification flags.

### Use cases

- Identify highly engaged accounts interacting with specific comment threads.
- Detect automated bot accounts liking promotional or controversial comments.
- Analyze community agreement by inspecting users who like key responses.
- Audit audience quality by checking verified and private status among comment likers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/instagram/comment-likers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"commentId": "18094024946698045"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `commentId` | string | Yes | Instagram's numeric comment id, as instagram.post_comments returns it in a comment's id. An id that is not a number is refused as invalid input, with no charge. |
| `cursor` | string | No | Pagination cursor from a previous response's nextCursor. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "likers": [
      {
        "avatarUrl": "https://scontent-lga3-1.cdninstagram.com/v/t51.82787-19/556294328_18527134228014148_1675203003272274636_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_cat=103&_nc_map=ur...",
        "displayName": "Kristi Mullins",
        "private": true,
        "userId": "580494147",
        "username": "renoodle.cat",
        "verified": false
      }
    ],
    "nextCursor": "cur_1zFjPfTQDhd-F6zQA9ulyw"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the requested comment exists and was located. |
| `data.likers[]` | List of user accounts that liked the specified comment. |
| `data.likers[].userId` | Unique numeric identifier for the user account. |
| `data.likers[].username` | Instagram handle of the account that liked the comment. |
| `data.likers[].displayName` | Full name displayed on the user profile. |
| `data.likers[].avatarUrl` | URL pointing to the user's profile picture. |
| `data.likers[].private` | True if the account is private, otherwise false. |
| `data.likers[].verified` | True if the account has a verified badge, otherwise false. |
| `data.nextCursor` | Opaque string token to supply in the cursor parameter for the next page of results. |

### Notes

- The commentId parameter requires a numeric string; non-numeric values are rejected as invalid input.
- Each request returns up to 50 likers per page.
- To retrieve subsequent results, pass the returned data.nextCursor into the cursor parameter of the next request.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0011 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/instagram/comment-likers.json`](../../../catalog/models/instagram/comment-likers.json) · Store page: https://www.sandbase.ai/model/instagram/comment-likers
