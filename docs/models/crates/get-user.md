# crates.io User Profile API: pricing, parameters and code examples

`crates/get-user` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Fget-user#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Profile a crate owner; the id feeds `search_crates.user_id` to list their crates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-user#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-user#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/get-user", "login": "dtolnay"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/get-user', {'login': 'dtolnay'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/get-user", {
  "login": "dtolnay"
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
	result, err := c.Run(ctx, "crates/get-user", sandbase.Params{
		"login": "dtolnay",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crates/get-user` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `login` | string | yes | crates.io login (the GitHub login). Pattern: ^[A-Za-z0-9_.-]+$.  |

## Details

This API retrieves profile details and aggregate crate download metrics for a crates.io user. It requires a single input, `login`, matching the user's GitHub username. The response includes the user's internal ID, display name, avatar URL, creation timestamp, and total downloads across all crates they maintain.

### Use cases

- Fetch a maintainer's internal user ID to list all their published packages via crates/search-crates.
- Display author profile cards including avatar and GitHub links inside developer tools.
- Evaluate maintainer reach by checking cumulative download counts across all owned crates.
- Verify external account linkages and account registration dates for security audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/get-user" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"login": "dtolnay"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `login` | string | Yes | crates.io login (the GitHub login). Pattern: ^[A-Za-z0-9_.-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "avatar": "https://avatars.githubusercontent.com/u/1940490?v=4",
  "created_at": "2012-07-09T03:55:40Z",
  "id": 3618,
  "linked_accounts": [
    {
      "login": "dtolnay",
      "provider": "github"
    }
  ],
  "login": "dtolnay",
  "name": "David Tolnay",
  "observed_at_ms": 1798475263649,
  "profile_url": "https://crates.io/users/dtolnay",
  "source_url": "https://crates.io/api/v1/users/dtolnay?include=linked_accounts",
  "total_downloads": 40811631279,
  "url": "https://github.com/dtolnay"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier for the user on crates.io. |
| `login` | The user's crates.io handle, corresponding to their GitHub username. |
| `name` | The display name configured by the user, or null if not provided. |
| `avatar` | The URL pointing to the user's profile avatar image. |
| `url` | The URL pointing to the user's external profile page on GitHub. |
| `created_at` | The ISO 8601 timestamp indicating when the user account was created. |
| `total_downloads` | The cumulative number of downloads across all crates owned by this user. |
| `linked_accounts[].provider` | The authentication provider name for the linked external account, such as 'github'. |

### Notes

- The `login` parameter must match the pattern `^[A-Za-z0-9_.-]+$`.
- Pass the returned `id` value into the `user_id` parameter of [crates/search-crates](search-crates.md) to retrieve all crates owned by this account.
- The `total_downloads` metric represents an aggregate count across all versions of all crates currently owned by the user.
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/get-user.json`](../../../catalog/models/crates/get-user.json) · Store page: https://www.sandbase.ai/model/crates/get-user
