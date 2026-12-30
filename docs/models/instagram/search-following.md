# Instagram User Following Search API: pricing, parameters and code examples

`instagram/search-following` · data API · Instagram · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/instagram.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=instagram%2Fsearch-following#inspect)

**Price:** variable (reference: $0.0022) · **Modes:** sync

Search the accounts followed by a public Instagram user using a name or username query. Returns matching profile identifiers, names, verification statuses, and avatar images.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0022**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=instagram%2Fsearch-following#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=instagram%2Fsearch-following#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "instagram/search-following", "username": "moogooskincare", "query": "skin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('instagram/search-following', {'username': 'moogooskincare', 'query': 'skin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("instagram/search-following", {
  "username": "moogooskincare",
  "query": "skin"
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
	result, err := c.Run(ctx, "instagram/search-following", sandbase.Params{
		"username": "moogooskincare",
		"query": "skin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/instagram/search-following` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Name or username text to look for among the accounts this user follows (e.g. skin). Instagram matches loosely, so close matches are returned too.  |
| `username` | string | yes | The Instagram username whose following list to search, without the leading @ (e.g. moogooskincare).  |

## Details

This API looks through the following list of a target public Instagram account based on a keyword query. It returns account details including usernames, display names, profile URLs, and verification flags. You supply the target username and the search term.

### Use cases

- Check if an influencer follows specific brand accounts or competitors.
- Locate niche-relevant connections within an account's followed users.
- Verify professional affiliations by searching for specific agency or business names.
- Audit an organization's followed accounts for compliance or partnership tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/instagram/search-following" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "skin", "username": "moogooskincare"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | The Instagram username whose following list to search, without the leading @ (e.g. moogooskincare). |
| `query` | string | Yes | Name or username text to look for among the accounts this user follows (e.g. skin). Instagram matches loosely, so close matches are returned too. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "handle": "ctrl.skin",
        "id": "46169112436",
        "image": "https://scontent-iad3-2.cdninstagram.com/v/t51.2885-19/271431151_1348118605613893_3805872851866737178_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_cat=100&_nc_map=urlg...",
        "name": "Jordan",
        "private": false,
        "url": "https://www.instagram.com/ctrl.skin/",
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
| `found` | Indicates whether the query returned results for the target user. |
| `data.items[].handle` | The Instagram username of the followed account. |
| `data.items[].id` | The unique numeric identifier of the followed account. |
| `data.items[].image` | Direct URL to the followed user's profile picture. |
| `data.items[].name` | The display name set on the followed profile. |
| `data.items[].private` | Whether the followed profile is set to private. |
| `data.items[].url` | The full web URL to the followed account's profile page. |
| `data.items[].verified` | Whether the followed account has a verified badge. |

### Notes

- Provide the target username without the leading @ symbol.
- Search matching is loose, meaning results may include close variations rather than exact string matches.
- The target account must be public to access its following list.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0022 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/instagram/search-following.json`](../../../catalog/models/instagram/search-following.json) · Store page: https://www.sandbase.ai/model/instagram/search-following
