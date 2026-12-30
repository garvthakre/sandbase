# Instagram Follower Search API: pricing, parameters and code examples

`instagram/search-followers` · data API · Instagram · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/instagram.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=instagram%2Fsearch-followers#inspect)

**Price:** variable (reference: $0.0022) · **Modes:** sync

Search the follower list of a public Instagram account using a name or handle keyword. Returns matching user profiles including handles, display names, profile image links, and account status flags.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0022**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=instagram%2Fsearch-followers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=instagram%2Fsearch-followers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "instagram/search-followers", "username": "nysmuseums", "query": "museum"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('instagram/search-followers', {'username': 'nysmuseums', 'query': 'museum'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("instagram/search-followers", {
  "username": "nysmuseums",
  "query": "museum"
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
	result, err := c.Run(ctx, "instagram/search-followers", sandbase.Params{
		"username": "nysmuseums",
		"query": "museum",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/instagram/search-followers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Name or username text to look for among this account's followers (e.g. museum). Instagram matches loosely, and on large accounts it does not search followers at all, so the most recent followers come back instead.  |
| `username` | string | yes | The Instagram username whose followers to search, without the leading @ (e.g. nysmuseums).  |

## Details

This endpoint returns user profiles found within a public Instagram account's follower base. It requires the target account username and a text query matching names or handles. For accounts with large follower counts, the endpoint supplies the most recent followers instead of filtered keyword results.

### Use cases

- Check whether a specific individual or brand account follows a target profile.
- Locate niche audience members by searching for job titles or keywords in follower names.
- Monitor incoming audiences by inspecting recently added followers on high-traffic accounts.
- Collect verified accounts and public profile links from an organization's follower community.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/instagram/search-followers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "museum", "username": "nysmuseums"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | The Instagram username whose followers to search, without the leading @ (e.g. nysmuseums). |
| `query` | string | Yes | Name or username text to look for among this account's followers (e.g. museum). Instagram matches loosely, and on large accounts it does not search followers at all, so the most recent followers come back instead. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "handle": "finathecardboardlady",
        "id": "78047548979",
        "image": "https://scontent-bog2-1.cdninstagram.com/v/t51.82787-19/862979970_17904345567604980_3175202054708527111_n.jpg?_nc_gt=1798506096684&stp=dst-webp_s240x240&_nc_...",
        "name": "Fina The Cardboard Lady",
        "private": false,
        "url": "https://www.instagram.com/finathecardboardlady/",
        "verified": false
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the account was located and follower data was retrieved. |
| `data.items[]` | List of follower profiles matching the query or recent follower records. |
| `data.items[].handle` | The Instagram username of the follower. |
| `data.items[].id` | The unique numerical identifier of the follower account. |
| `data.items[].image` | URL pointing to the follower's current profile picture. |
| `data.items[].name` | The full display name shown on the follower's profile. |
| `data.items[].private` | Indicates whether the follower's account visibility is restricted to approved users. |
| `data.items[].url` | The full web address of the follower's Instagram profile. |
| `data.items[].verified` | Indicates whether the follower account has a verified badge. |

### Notes

- Provide the username without a leading @ symbol.
- On large accounts, keyword filtering is ignored by the platform, returning the account's most recent followers instead.
- When no matching followers exist or the user has no followers, data.items returns an empty list.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0022 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/instagram/search-followers.json`](../../../catalog/models/instagram/search-followers.json) · Store page: https://www.sandbase.ai/model/instagram/search-followers
