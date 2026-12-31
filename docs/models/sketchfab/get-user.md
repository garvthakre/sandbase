# Sketchfab User Profile API: pricing, parameters and code examples

`sketchfab/get-user` · data API · Sketchfab · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sketchfab.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sketchfab%2Fget-user#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull Sketchfab creator profiles, bios, account tiers, and model, collection, and follower counts using a username or profile URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sketchfab%2Fget-user#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sketchfab%2Fget-user#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sketchfab/get-user", "username": "Smithsonian"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sketchfab/get-user', {'username': 'Smithsonian'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sketchfab/get-user", {
  "username": "Smithsonian"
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
	result, err := c.Run(ctx, "sketchfab/get-user", sandbase.Params{
		"username": "Smithsonian",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sketchfab/get-user` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | https://sketchfab.com/{username}; used when username is absent.  |
| `username` | string |  | Sketchfab username, e.g. Smithsonian (a profile URL is accepted too).  |

## Details

This API retrieves public profile information and activity statistics for a Sketchfab creator or organization. It requires either a Sketchfab username or a complete profile URL. The response includes biographical details, account tier, contact links, and aggregate counts for models, followers, and collections.

### Use cases

- Verify the identity, bio, and external website of a 3D asset creator.
- Evaluate an artist's or institution's catalog size using total model and collection counts.
- Display author metadata alongside 3D assets in a digital asset management system.
- Track community reach and engagement metrics such as follower counts over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sketchfab/get-user" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "Smithsonian"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | No | https://sketchfab.com/{username}; used when username is absent. |
| `username` | string | No | Sketchfab username, e.g. Smithsonian (a profile URL is accepted too). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "account": "prem",
  "avatar_url": "https://media.sketchfab.com/avatars/109093e6abba4781a75084e1dc91c376/c82e2b497da1474da172b359c070e517.png",
  "biography": "The 3D Program is a small group of technologists working within the Smithsonian Institution's Digitization Program Office. We focus on using 3D digitization ...",
  "city": "Washington",
  "collection_count": 2,
  "country": "DC",
  "date_joined": "2019-07-02T13:07:09.229542",
  "display_name": "The Smithsonian Institution",
  "follower_count": 4394,
  "following_count": 2,
  "like_count": 0,
  "model_count": 172,
  "observed_at_ms": 1798333201173,
  "profile_url": "https://sketchfab.com/Smithsonian",
  "source_url": "https://api.sketchfab.com/v3/users/27357ad36f1b4038aa95f6290e6e39be",
  "tagline": "Now you can download, remix, reuse and share our CC0 content, for free, for any purpose! Send examples of remixes on twitter: @smithsonian3d",
  "uid": "27357ad36f1b4038aa95f6290e6e39be",
  "username": "Smithsonian",
  "website": "http://3d.si.edu"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `account` | The subscription tier or account type of the user, such as 'prem'. |
| `display_name` | The public display name configured on the user profile. |
| `uid` | The unique internal identifier string for the Sketchfab user account. |
| `date_joined` | The UTC creation timestamp of the account in ISO 8601 format. |
| `model_count` | The total number of 3D models published by the account. |
| `follower_count` | The total number of users following this account. |
| `website` | The external website URL linked in the user's profile. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the profile data was captured. |

### Notes

- You can supply either the raw `username` or a full profile link in `url` (e.g., 'https://sketchfab.com/Smithsonian').
- To list and inspect individual 3D assets published by this creator, pass the username to [sketchfab/search-models](search-models.md).
- Location values like `city` and `country` are user-provided free-text strings and may be blank or contain abbreviations.
- Data comes from Sketchfab and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sketchfab/get-user.json`](../../../catalog/models/sketchfab/get-user.json) · Store page: https://www.sandbase.ai/model/sketchfab/get-user
