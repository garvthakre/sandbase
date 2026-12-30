# Twitter User Lists API: pricing, parameters and code examples

`twitter/user-lists` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fuser-lists#inspect)

**Price:** variable (reference: $0.0012) · **Modes:** sync

Retrieve public lists owned by an X (Twitter) user or lists where the account is included as a member.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0012**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fuser-lists#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fuser-lists#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/user-lists", "username": "swyx"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/user-lists', {'username': 'swyx'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/user-lists", {
  "username": "swyx"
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
	result, err := c.Run(ctx, "twitter/user-lists", sandbase.Params{
		"username": "swyx",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/user-lists` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | owned returns the lists the account created; memberships returns the lists other accounts have added it to. one of: `owned`, `memberships`; default `"owned"` |
| `cursor` | string |  | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page.  |
| `username` | string | yes | The X (Twitter) username, without the @ prefix (e.g. swyx).  |

## Details

Returns public X (Twitter) lists associated with a specific user profile. The endpoint accepts a username without the @ symbol and an optional type selector to choose between owned lists and memberships. Results include list metadata, member counts, follower metrics, and pagination cursors.

### Use cases

- Discover curated topic directories maintained by a target user.
- Audit which public community lists have added a specific profile as a member.
- Gather member and follower metrics across lists for audience research.
- Catalog niche subject feeds maintained by domain experts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/user-lists" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"type": "owned", "username": "swyx"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | The X (Twitter) username, without the @ prefix (e.g. swyx). |
| `type` | string | No | owned returns the lists the account created; memberships returns the lists other accounts have added it to. |
| `cursor` | string | No | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "createdUtc": 1789899584,
        "description": "Useful niche and occasional AI contributors, curation and adjacent technical voices.",
        "followerCount": 37,
        "id": "2101617295705751963",
        "memberCount": 893,
        "name": "AI High Signal: Misc",
        "ownerId": "33521530",
        "ownerUsername": "swyx",
        "private": false
      }
    ],
    "nextCursor": "cur__TzN7Q6wuVqH4of3qLGTfw"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.items[].id` | Unique identifier of the list. |
| `data.items[].name` | Title or display name of the list. |
| `data.items[].description` | Detailed text description of the list. |
| `data.items[].followerCount` | Number of users following the list. |
| `data.items[].memberCount` | Total number of accounts included in the list. |
| `data.items[].ownerUsername` | Handle of the user who owns the list. |
| `data.items[].createdUtc` | Unix timestamp in seconds indicating when the list was established. |
| `data.items[].private` | Boolean flag indicating whether the list is restricted from public view. |
| `data.nextCursor` | Pagination token used to fetch the subsequent page of results. |
| `found` | Boolean indicating whether the target account exists. |

### Notes

- Provide the username parameter without a leading @ symbol.
- Set the type parameter to owned for lists held by the user, or memberships for lists that contain the user.
- Pass the value of nextCursor into the cursor parameter to navigate through subsequent pages.
- Leave the cursor parameter empty when requesting the first page.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0012 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/user-lists.json`](../../../catalog/models/twitter/user-lists.json) · Store page: https://www.sandbase.ai/model/twitter/user-lists
