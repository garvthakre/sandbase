# crates.io Crate Owners API: pricing, parameters and code examples

`crates/get-owners` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Fget-owners#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find who can post a crate; the ids feed `search_crates.user_id` / `team_id` and the login feeds `get_user`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-owners#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-owners#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/get-owners", "name": "syn"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/get-owners', {'name': 'syn'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/get-owners", {
  "name": "syn"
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
	result, err := c.Run(ctx, "crates/get-owners", sandbase.Params{
		"name": "syn",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crates/get-owners` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Pattern: ^[A-Za-z0-9_-]+$.  |

## Details

This API returns the list of authorized owners—including individual users and GitHub teams—for a specified crate on crates.io. It requires a single parameter: the exact, case-sensitive crate name. Each owner record includes identifiers, names, GitHub handles, profile URLs, and avatars.

### Use cases

- Verify which maintainers and GitHub teams hold publishing authority for a dependency.
- Extract owner IDs to query other packages by the same maintainer using crates/search-crates.
- Pass owner login handles directly into crates/get-user to view complete maintainer profiles.
- Audit crate ownership changes to identify potential supply-chain security risks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/get-owners" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "syn"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Pattern: ^[A-Za-z0-9_-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "crate": "syn",
  "observed_at_ms": 1798477965373,
  "owners": [
    {
      "avatar": "https://avatars.githubusercontent.com/u/1940490?v=4",
      "id": 3618,
      "kind": "user",
      "login": "dtolnay",
      "name": "David Tolnay",
      "url": "https://github.com/dtolnay"
    }
  ],
  "source_url": "https://crates.io/api/v1/crates/syn/owners"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `crate` | The exact name of the requested crate. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the record was observed. |
| `owners[]` | List of user and team accounts that hold ownership rights over the crate. |
| `owners[].avatar` | URL pointing to the owner's GitHub avatar image. |
| `owners[].id` | The unique internal crates.io numeric identifier for the owner. |
| `owners[].kind` | The owner entity type, such as user or team. |
| `owners[].login` | The GitHub username or team handle for the owner. |
| `owners[].name` | The display name of the owner, or null if unset. |
| `owners[].url` | The URL to the owner's GitHub profile page. |
| `source_url` | The canonical upstream crates.io endpoint used to fetch the data. |

### Notes

- The crate `name` is case-sensitive, treats hyphens (`-`) and underscores (`_`) as distinct characters, and must match the pattern `^[A-Za-z0-9_-]+$`.
- The returned `owners[].id` can be used to filter packages by publisher in [crates/search-crates](search-crates.md).
- Individual user logins can be queried against [crates/get-user](get-user.md) to inspect maintainer metadata.
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/get-owners.json`](../../../catalog/models/crates/get-owners.json) · Store page: https://www.sandbase.ai/model/crates/get-owners
