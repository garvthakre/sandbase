# Twitter Account Status Lookup API: pricing, parameters and code examples

`twitter/account-status` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Faccount-status#inspect)

**Price:** variable (reference: $0.00049) · **Modes:** sync

Look up the status of an X (Twitter) username to verify if the account is active, suspended, protected, or nonexistent.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.00049**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Faccount-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Faccount-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/account-status", "username": "nasa"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/account-status', {'username': 'nasa'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/account-status", {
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
	result, err := c.Run(ctx, "twitter/account-status", sandbase.Params{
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

Same call via the path form: `POST /v1/api/twitter/account-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `username` | string | yes | The X (Twitter) username, without the @ prefix (e.g. nasa).  |

## Details

This endpoint inspects an X (Twitter) profile handle and returns its current availability and privacy state. It reports whether the handle exists, if the account is active or suspended, and whether its posts are protected. Provide an account handle without the @ prefix as the query input.

### Use cases

- Verify whether a target handle is available or claimed by an existing profile.
- Filter out suspended or deactivated profiles prior to running analytics workflows.
- Identify whether an active account is private before attempting to retrieve public posts.
- Check handle validity across user databases to flag invalid or renamed accounts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/account-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "nasa"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | The X (Twitter) username, without the @ prefix (e.g. nasa). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "id": null,
    "protected": false,
    "status": "active",
    "username": "nasa"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether an account was located for the requested handle. |
| `data` | Contains status details and profile metadata for the account. |
| `data.id` | The unique numerical identifier of the account, or null if not resolved. |
| `data.protected` | A boolean flag indicating whether the account posts are private to approved followers. |
| `data.status` | The standing of the account, such as active or suspended. |
| `data.username` | The normalized handle associated with the query. |

### Notes

- The username parameter must be provided without the leading @ symbol.
- If a handle has never been registered, has been deactivated, or was changed, found returns false.
- The id field may return null depending on the standing and resolution of the profile.

### Pricing

Billed at the data source's reported cost for the call, at most $0.00049 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/account-status.json`](../../../catalog/models/twitter/account-status.json) · Store page: https://www.sandbase.ai/model/twitter/account-status
