# Twitter Following User IDs API: pricing, parameters and code examples

`twitter/following-ids` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Ffollowing-ids#inspect)

**Price:** variable (reference: $0.0012) · **Modes:** sync

List the numeric user IDs of accounts followed by a public X (Twitter) profile. Accepts a username and returns up to 5,000 IDs per page with pagination support.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0012**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Ffollowing-ids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Ffollowing-ids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/following-ids", "username": "nasa"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/following-ids', {'username': 'nasa'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/following-ids", {
  "username": "nasa"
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
	result, err := c.Run(ctx, "twitter/following-ids", sandbase.Params{
		"username": "nasa",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/following-ids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page.  |
| `username` | string | yes | The X (Twitter) username, without the @ prefix (e.g. nasa).  |

## Details

This API retrieves the numeric user IDs of accounts followed by a designated public X (Twitter) user. Requests require a target username without the leading @ symbol and accept an optional cursor for pagination. It returns ID arrays instead of full profile metadata to allow efficient retrieval of large follow lists.

### Use cases

- Map follow graph connections between public accounts for social network analysis.
- Identify overlapping followings across multiple industry or competitor profiles.
- Detect newly followed accounts by comparing follow ID snapshots over time.
- Screen target user IDs against an account's follow list to verify connections.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/following-ids" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "nasa"}'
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
    "ids": [
      "2054998853900775424"
    ],
    "nextCursor": null
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the requested account was located. |
| `data` | Container object holding the ID list and pagination details. |
| `data.ids` | Array of numeric user IDs followed by the specified account. |
| `data.ids[]` | Unique numeric string identifier for a followed account. |
| `data.nextCursor` | Pagination string to retrieve the next page of results, or null if no further pages remain. |

### Notes

- Provide the username without the leading @ symbol.
- Pass the nextCursor string into the cursor parameter to view subsequent pages.
- Each response page returns up to 5,000 numeric IDs.
- The found attribute returns false if the target username does not exist.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0012 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/following-ids.json`](../../../catalog/models/twitter/following-ids.json) · Store page: https://www.sandbase.ai/model/twitter/following-ids
