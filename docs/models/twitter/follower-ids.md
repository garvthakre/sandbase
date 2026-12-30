# Twitter Follower IDs API: pricing, parameters and code examples

`twitter/follower-ids` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Ffollower-ids#inspect)

**Price:** variable (reference: $0.0012) · **Modes:** sync

List numeric account IDs for users following a specified public X (Twitter) account using their username.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0012**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Ffollower-ids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Ffollower-ids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/follower-ids", "username": "nasa"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/follower-ids', {'username': 'nasa'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/follower-ids", {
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
	result, err := c.Run(ctx, "twitter/follower-ids", sandbase.Params{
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

Same call via the path form: `POST /v1/api/twitter/follower-ids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page.  |
| `username` | string | yes | The X (Twitter) username, without the @ prefix (e.g. nasa).  |

## Details

This endpoint returns a list of numeric user IDs representing accounts that follow a target public profile. It requires an X username without the leading @ symbol and accepts an optional cursor for pagination. Each response can contain up to 5,000 follower IDs.

### Use cases

- Map audience overlap between competing brands by collecting follower ID sets.
- Identify shared followers across multiple industry leaders for network graph analysis.
- Track follower churn and audience expansion over time by archiving user ID snapshots.
- Gather raw follower ID batches to feed into downstream profile lookup tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/follower-ids" \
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
      "1985517113906540544"
    ],
    "nextCursor": "cur_LExWISs56WHCwSUtc91D-Q"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the specified user profile was located. |
| `data` | The root object containing follower IDs and pagination metadata. |
| `data.ids` | The array of numeric account IDs for users following the specified profile. |
| `data.ids[]` | An individual numeric user ID of a follower. |
| `data.nextCursor` | An opaque token passed to the cursor parameter to fetch the next page of results. |

### Notes

- Supply the username without the @ prefix.
- Pass the nextCursor value into the cursor parameter to retrieve subsequent pages.
- Each page returns up to 5,000 follower IDs.
- If nextCursor is absent or null, the final page of followers has been reached.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0012 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/follower-ids.json`](../../../catalog/models/twitter/follower-ids.json) · Store page: https://www.sandbase.ai/model/twitter/follower-ids
