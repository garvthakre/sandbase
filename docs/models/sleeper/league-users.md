# Sleeper League Users API: pricing, parameters and code examples

`sleeper/league-users` · data API · Sleeper · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sleeper.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sleeper%2Fleague-users#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Map a manager's name to their roster.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fleague-users#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fleague-users#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sleeper/league-users", "league_id": "1383225688680583168"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sleeper/league-users', {'league_id': '1383225688680583168'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sleeper/league-users", {
  "league_id": "1383225688680583168"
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
	result, err := c.Run(ctx, "sleeper/league-users", sandbase.Params{
		"league_id": "1383225688680583168",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sleeper/league-users` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `league_id` | string | yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$.  |

## Details

This API returns the list of members and managers in a Sleeper fantasy league along with their user IDs, display names, team names, and ownership roles. It requires a single numeric `league_id` string as input.

### Use cases

- Map display names and custom team names to rosters retrieved from other league endpoints.
- Identify which managers have commissioner privileges via the league owner status.
- Display a member directory showing usernames and custom team names for a league dashboard.
- Filter out automated bot accounts from real human managers across league rosters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sleeper/league-users" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "1383225688680583168"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league_id` | string | Yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "league_id": "1383225688680583168",
  "observed_at_ms": 1798475953146,
  "users": [
    {
      "display_name": "JPeekFF",
      "is_bot": false,
      "is_owner": true,
      "team_name": null,
      "user_id": "452692167064809472"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `league_id` | The unique numeric identifier of the Sleeper league as a string. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was retrieved. |
| `users[]` | List of manager accounts and members participating in the league. |
| `users[].display_name` | The account username or public display name of the manager. |
| `users[].is_bot` | Boolean flag indicating whether the account is an automated bot. |
| `users[].is_owner` | Boolean flag indicating whether the user is a league commissioner or primary owner. |
| `users[].team_name` | Custom name assigned to the manager's team, or null if not set. |
| `users[].user_id` | The unique numeric identifier string for the individual Sleeper account. |

### Notes

- The `league_id` must be a string containing between 6 and 20 digits, matching the ID found in Sleeper league URLs.
- An unrecognized or invalid `league_id` will return a `not_found` error response.
- Join `users[].user_id` with the `owner_id` field in [sleeper/league-rosters](league-rosters.md) to pair manager profiles with their active players and scores.
- Data comes from Sleeper and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sleeper/league-users.json`](../../../catalog/models/sleeper/league-users.json) · Store page: https://www.sandbase.ai/model/sleeper/league-users
