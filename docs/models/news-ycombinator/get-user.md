# Hacker News User Profiles API: pricing, parameters and code examples

`news-ycombinator/get-user` · data API · Hacker News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hacker-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=news-ycombinator%2Fget-user#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who a username is and what they submitted; pass ids to get_item, or use search with `author` for their stories/comments with text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fget-user#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=news-ycombinator%2Fget-user#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "news-ycombinator/get-user", "username": "hellcow"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('news-ycombinator/get-user', {'username': 'hellcow'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("news-ycombinator/get-user", {
  "username": "hellcow"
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
	result, err := c.Run(ctx, "news-ycombinator/get-user", sandbase.Params{
		"username": "hellcow",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/news-ycombinator/get-user` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternative to `username`: https://news.ycombinator.com/user?id=<username>  |
| `username` | string |  | HN username, case-sensitive Pattern: ^[A-Za-z0-9_-]{2,15}$.  |

## Details

This API returns a public Hacker News user profile, including account creation time, karma score, bio text, and submitted item IDs. It requires either a case-sensitive `username` or a full user profile `url`. If the username does not exist, the API returns a not found response.

### Use cases

- Verify a user's account age and karma score to evaluate profile credibility.
- Retrieve an account's bio and external links from the about field.
- Fetch recent submission IDs to retrieve full comment and story details using [news-ycombinator/get-item](get-item.md).
- Monitor total lifetime submission counts across individual contributor accounts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/news-ycombinator/get-user" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "hellcow"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | No | Alternative to `username`: https://news.ycombinator.com/user?id=<username> |
| `username` | string | No | HN username, case-sensitive Pattern: ^[A-Za-z0-9_-]{2,15}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "about": "Founder of Easel, the AGPL ecommerce platform. https:&#x2F;&#x2F;www.easel.engineering",
  "created": 1327984614,
  "created_iso": "2012-01-31T04:36:54Z",
  "hn_url": "https://news.ycombinator.com/user?id=hellcow",
  "karma": 3897,
  "observed_at_ms": 1798476370258,
  "source_url": "https://hacker-news.firebaseio.com/v0/user/hellcow.json",
  "submitted": [
    51087508
  ],
  "submitted_count": 723,
  "submitted_truncated": true,
  "username": "hellcow"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `username` | The case-sensitive Hacker News handle. |
| `created` | Account creation timestamp in Unix epoch seconds. |
| `created_iso` | Account creation timestamp formatted as an ISO 8601 UTC string. |
| `karma` | The user's current total karma points as an integer. |
| `about` | The user's self-description containing plain text or escaped HTML entities. |
| `submitted[]` | Numeric IDs of stories, comments, and polls created by the user, ordered newest first. |
| `submitted_count` | The total number of items submitted by the user over the lifetime of the account. |
| `submitted_truncated` | Boolean flag set to true when the `submitted` array is capped at the first 100 IDs. |

### Notes

- You must supply either `username` (2 to 15 characters matching `^[A-Za-z0-9_-]{2,15}$`) or a `url` pointing to `https://news.ycombinator.com/user?id=<username>`.
- The `submitted` array includes up to 100 of the newest item IDs; inspect `submitted_truncated` to verify if older submissions exist.
- To retrieve the text and metadata for submitted IDs, pass them to [news-ycombinator/get-item](get-item.md), or query [news-ycombinator/search](search.md) by author.
- Data comes from Hacker News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/news-ycombinator/get-user.json`](../../../catalog/models/news-ycombinator/get-user.json) · Store page: https://www.sandbase.ai/model/news-ycombinator/get-user
