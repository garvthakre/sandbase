# Cars & Bids User Profile API: pricing, parameters and code examples

`carsandbids/user-profile` · data API · Cars & Bids · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cars-bids.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsandbids%2Fuser-profile#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Seller or bidder background for a `seller_username` from `search_auctions` / `auction` or a `username` from `auction_comments`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fuser-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fuser-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsandbids/user-profile", "username": "Vipergtsta"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsandbids/user-profile', {'username': 'Vipergtsta'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsandbids/user-profile", {
  "username": "Vipergtsta"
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
	result, err := c.Run(ctx, "carsandbids/user-profile", sandbase.Params{
		"username": "Vipergtsta",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsandbids/user-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Profile URL https://carsandbids.com/user/{username}; alternative to `username`.  |
| `section` | string |  | Optional history section to fetch in the same call.  |
| `username` | string |  | Member username as shown on the site (case as displayed), e.g. `E39silverm5`. Pattern: ^[A-Za-z0-9_.-]+$.  |

## Details

This API retrieves Cars & Bids member profile details including reputation scores, verification flags, bio text, creation dates, and follower metrics. Requests require either a member's username or full profile URL. An optional section parameter allows appending the user's auction history, bid history, or recent comments to the response.

### Use cases

- Verify seller reputation and certified seller status before bidding on an active listing.
- Analyze the bidding history and auction win counts of competing bidders.
- Check account creation dates to assess whether a bidder or commenter is newly registered.
- Retrieve past comments left by a user to review their community feedback and engagement.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsandbids/user-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "Vipergtsta"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `section` | string | No | Optional history section to fetch in the same call. |
| `url` | string | No | Profile URL https://carsandbids.com/user/{username}; alternative to `username`. |
| `username` | string | No | Member username as shown on the site (case as displayed), e.g. `E39silverm5`. Pattern: ^[A-Za-z0-9_.-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "observed_at_ms": 1798477425439,
  "profile": {
    "bio": "",
    "created_at": "2026-11-10T00:08:55.962620+00:00",
    "followers_count": 1,
    "following_count": 0,
    "id": "9Aq4PMyP",
    "is_certified_seller": false,
    "is_verified": false,
    "region": null,
    "reputation": 5,
    "url": "https://carsandbids.com/user/Vipergtsta",
    "username": "Vipergtsta"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter ISO currency code associated with user account listings and bids, such as USD. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the profile snapshot was captured. |
| `profile.id` | Unique alphanumeric identifier assigned to the Cars & Bids user account. |
| `profile.username` | Member display username on the platform. |
| `profile.created_at` | ISO 8601 timestamp with UTC offset indicating when the user joined the platform. |
| `profile.reputation` | Integer reputation score earned through platform activities like bidding, selling, and commenting. |
| `profile.is_certified_seller` | Boolean flag indicating whether the member is recognized as a certified seller by Cars & Bids. |
| `profile.is_verified` | Boolean flag indicating whether the member's identity has been verified. |
| `profile.followers_count` | Total count of other members following this profile. |
| `profile.url` | Canonical web URL pointing to the public member profile page. |

### Notes

- Lookups accept either a case-sensitive `username` or the full canonical profile `url`.
- Use the `section` parameter with values `auction_history`, `bid_history`, or `comments` to fetch specific activity logs alongside profile data.
- Usernames can be identified from auction listings in [carsandbids/auction](auction.md) or discussion threads in [carsandbids/auction-comments](auction-comments.md).
- Data comes from Cars & Bids and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsandbids/user-profile.json`](../../../catalog/models/carsandbids/user-profile.json) · Store page: https://www.sandbase.ai/model/carsandbids/user-profile
