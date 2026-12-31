# Unsplash User Profile API: pricing, parameters and code examples

`unsplash/get-user` · data API · Unsplash · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/unsplash.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=unsplash%2Fget-user#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Creator details for attribution or to check whether a photographer is for hire.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Fget-user#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Fget-user#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "unsplash/get-user", "username": "timmossholder"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('unsplash/get-user', {'username': 'timmossholder'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("unsplash/get-user", {
  "username": "timmossholder"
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
	result, err := c.Run(ctx, "unsplash/get-user", sandbase.Params{
		"username": "timmossholder",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/unsplash/get-user` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `username` | string | yes | Username (budsilva or @budsilva) or https://unsplash.com/@{username} URL.  |

## Details

This API retrieves a creator's public Unsplash profile, including biographical information, social media links, availability for hire, and content statistics. It requires a single parameter containing the user's handle or profile URL.

### Use cases

- Display photographer attribution, avatars, and portfolio links alongside imported Unsplash images.
- Verify whether a photographer is available for hire before contacting them for commercial assignments.
- Monitor creator statistics such as total uploads, promoted photos, and collection counts.
- Map Unsplash creators to their associated Instagram and Twitter accounts for cross-platform matching.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/unsplash/get-user" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "timmossholder"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | Username (budsilva or @budsilva) or https://unsplash.com/@{username} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "downloads": 0,
  "first_name": "Tim",
  "for_hire": true,
  "id": "PvjW2sBV594",
  "instagram_username": "timmossholder",
  "last_name": "Mossholder",
  "location": "Santa Maria, California",
  "name": "Tim Mossholder",
  "observed_at_ms": 1798333052763,
  "portfolio_url": "http://timmossholder.com",
  "profile_image": {
    "large": "https://images.unsplash.com/profile-1770439285364-57d514c38e94image?ixlib=rb-4.1.0&crop=faces&fit=crop&w=128&h=128",
    "medium": "https://images.unsplash.com/profile-1770439285364-57d514c38e94image?ixlib=rb-4.1.0&crop=faces&fit=crop&w=64&h=64",
    "small": "https://images.unsplash.com/profile-1770439285364-57d514c38e94image?ixlib=rb-4.1.0&crop=faces&fit=crop&w=32&h=32"
  },
  "tags": {
    "aggregated": [
      "abstract"
    ],
    "custom": [
      "random things that capture my attention"
    ]
  },
  "total_collections": 41,
  "total_free_photos": 2823,
  "total_illustrations": 0,
  "total_likes": 5227,
  "total_photos": 2860,
  "total_promoted_photos": 813,
  "twitter_username": "timmossholder",
  "url": "https://unsplash.com/@timmossholder",
  "username": "timmossholder"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique alphanumeric identifier for the Unsplash user account. |
| `for_hire` | Boolean flag indicating if the creator is publicly open to work or freelance hire. |
| `location` | Self-reported geographic location string of the user. |
| `portfolio_url` | Web address of the creator's personal website or external portfolio. |
| `profile_image.large` | Direct URL to the user's profile image rendered at 128x128 pixels. |
| `tags.aggregated[]` | Platform-aggregated topical keyword describing the themes found in the creator's work. |
| `total_photos` | Total count of all photos uploaded by the user. |
| `total_promoted_photos` | Total count of the user's photos that were selected for editorial promotion. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the profile data was captured. |

### Notes

- The `username` parameter accepts a raw handle (e.g., `timmossholder`), an `@`-prefixed handle (`@timmossholder`), or a complete profile URL (`https://unsplash.com/@timmossholder`).
- This endpoint returns aggregate content metrics only; it does not return photo lists or image assets directly.
- To inspect individual images created by a user, retrieve the specific image ID and query [unsplash/get-photo](get-photo.md).
- Data comes from Unsplash and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/unsplash/get-user.json`](../../../catalog/models/unsplash/get-user.json) · Store page: https://www.sandbase.ai/model/unsplash/get-user
