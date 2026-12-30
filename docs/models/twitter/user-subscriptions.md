# Twitter Subscribed Accounts API: pricing, parameters and code examples

`twitter/user-subscriptions` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fuser-subscriptions#inspect)

**Price:** variable (reference: $0.0012) · **Modes:** sync

List the accounts that a public X (Twitter) user subscribes to by providing their username.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0012**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fuser-subscriptions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fuser-subscriptions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/user-subscriptions", "username": "BillyM2k"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/user-subscriptions', {'username': 'BillyM2k'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/user-subscriptions", {
  "username": "BillyM2k"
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
	result, err := c.Run(ctx, "twitter/user-subscriptions", sandbase.Params{
		"username": "BillyM2k",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/user-subscriptions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page.  |
| `username` | string | yes | The X (Twitter) username, without the @ prefix (e.g. nasa).  |

## Details

This endpoint returns the list of accounts that a given X (Twitter) user subscribes to. It requires a public username and accepts an optional pagination cursor. If the target account does not subscribe to anyone, the result contains an empty list.

### Use cases

- Analyze which accounts an industry influencer actively subscribes to.
- Map subscription connections between prominent public figures and other profiles.
- Identify niche accounts supported by key community leaders.
- Track changes in an account's active subscriptions over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/user-subscriptions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "BillyM2k"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | The X (Twitter) username, without the @ prefix (e.g. nasa). |
| `cursor` | string | No | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "avatarUrl": "https://pbs.twimg.com/profile_images/2122777771839504385/osVABzvo_normal.jpg",
        "bio": "Lil/Human• I have a smorgasbord of interest • Advancement of humanity 🚀• Abundance 🫶🏼☀️ ☕️ http://buymeacoffee.com/lilhumansbw",
        "id": "2961936246",
        "name": "LilHumansBigImpact",
        "username": "BigImpactHumans",
        "verified": true
      }
    ],
    "nextCursor": null
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the requested account exists and data was returned. |
| `data.items[]` | List of accounts that the target user subscribes to. |
| `data.items[].id` | The unique numerical identifier of the subscribed account. |
| `data.items[].name` | The display name of the subscribed account. |
| `data.items[].username` | The handle or username of the subscribed account. |
| `data.items[].bio` | The profile biography text of the subscribed account. |
| `data.items[].avatarUrl` | The direct image link to the profile avatar of the subscribed account. |
| `data.items[].verified` | Indicates whether the subscribed account has verified badge status. |
| `data.nextCursor` | Pagination string used to fetch the next page of results, or null when no further pages exist. |

### Notes

- Supply the username without the leading @ symbol.
- Pass nextCursor into the cursor request parameter to retrieve subsequent pages.
- Accounts with zero subscriptions return an empty items list with found set to true.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0012 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/user-subscriptions.json`](../../../catalog/models/twitter/user-subscriptions.json) · Store page: https://www.sandbase.ai/model/twitter/user-subscriptions
