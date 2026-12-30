# Twitter List Details API: pricing, parameters and code examples

`twitter/list` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Flist#inspect)

**Price:** variable (reference: $0.0007) · **Modes:** sync

Get metadata, ownership details, and follower counts for a public X (Twitter) list using its numeric ID.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0007**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Flist#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Flist#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/list", "listId": "1585430245762441216"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/list', {'listId': '1585430245762441216'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/list", {
  "listId": "1585430245762441216"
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
	result, err := c.Run(ctx, "twitter/list", sandbase.Params{
		"listId": "1585430245762441216",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `listId` | string | yes | Numeric X list id, the number at the end of https://x.com/i/lists/<id> (e.g. 1585430245762441216).  |

## Details

This endpoint returns key information about a specified X (Twitter) list, including its title, description, owner handle, and member metrics. It requires a single numeric list ID as an input string. The response also indicates whether the list exists and whether it is marked private.

### Use cases

- Verify list ownership and fetch the creator's username.
- Monitor subscriber and member counts for curated community lists.
- Inspect list descriptions and names for content categorization pipelines.
- Check if an X list is set to private before querying its members.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listId": "1585430245762441216"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listId` | string | Yes | Numeric X list id, the number at the end of https://x.com/i/lists/<id> (e.g. 1585430245762441216). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "createdUtc": 1666831001,
    "description": "AI twitter accounts that are high signal",
    "followerCount": 8087,
    "id": "1585430245762441216",
    "memberCount": 626,
    "name": "AI High Signal",
    "ownerId": "33521530",
    "ownerUsername": "swyx",
    "private": false
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the requested list was located. |
| `data.id` | The numeric identifier of the list. |
| `data.name` | The title of the list. |
| `data.description` | The description text provided for the list. |
| `data.ownerUsername` | The handle of the account that manages the list. |
| `data.ownerId` | The numeric identifier of the list owner. |
| `data.memberCount` | The total number of accounts included in the list. |
| `data.followerCount` | The total number of users following the list. |
| `data.createdUtc` | The Unix timestamp in seconds marking when the list was established. |
| `data.private` | Indicates whether the list is private to the owner. |

### Notes

- The listId parameter must be a string consisting of the numeric ID found at the end of an X list URL.
- If the ID does not correspond to an existing list, the found field returns false.
- Timestamps are returned as Unix epoch time in seconds.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0007 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/list.json`](../../../catalog/models/twitter/list.json) · Store page: https://www.sandbase.ai/model/twitter/list
