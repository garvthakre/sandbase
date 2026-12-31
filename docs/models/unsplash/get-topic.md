# Unsplash Topic Details API: pricing, parameters and code examples

`unsplash/get-topic` · data API · Unsplash · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/unsplash.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=unsplash%2Fget-topic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading a pasted https://unsplash.com/t/{slug} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Fget-topic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Fget-topic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "unsplash/get-topic", "topic": "wallpapers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('unsplash/get-topic', {'topic': 'wallpapers'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("unsplash/get-topic", {
  "topic": "wallpapers"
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
	result, err := c.Run(ctx, "unsplash/get-topic", sandbase.Params{
		"topic": "wallpapers",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/unsplash/get-topic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `topic` | string | yes | Topic slug (wallpapers) or https://unsplash.com/t/{slug} URL.  |

## Details

Returns metadata for a single Unsplash topic, including its title, description, status, photo counts, curated owners, and cover photo details. It accepts either an Unsplash topic slug or a full topic page URL.

### Use cases

- Displaying topic headers and descriptions when a user pastes an Unsplash topic link.
- Checking whether a specific Unsplash topic is currently open, featured, or active.
- Retrieving the official cover photo and dominant color palette for a topic banner.
- Fetching total photo counts and owner profile links for topic landing pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/unsplash/get-topic" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"topic": "wallpapers"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `topic` | string | Yes | Topic slug (wallpapers) or https://unsplash.com/t/{slug} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cover_photo": {
    "alt_description": "Frost-covered heathland with a narrow dirt path under a pale morning sky",
    "asset_type": "photo",
    "color": "#d9d9d9",
    "created_at": "2026-11-21T08:45:48Z",
    "description": null,
    "download_page": "https://unsplash.com/photos/cEajkREO5Yg/download",
    "height": 4500,
    "id": "cEajkREO5Yg",
    "license": {
      "name": "Unsplash+ License",
      "url": "https://unsplash.com/plus/license"
    },
    "likes": 0,
    "plus": true,
    "premium": true,
    "promoted_at": null,
    "sponsorship": null,
    "url": "https://unsplash.com/photos/frosty-heathland-with-narrow-dirt-path-cEajkREO5Yg",
    "urls": {
      "full": "https://plus.unsplash.com/premium_photo-1795250635413-d025c300d40e?ixlib=rb-4.1.0&q=85&fm=jpg&crop=entropy&cs=srgb",
      "raw": "https://plus.unsplash.com/premium_photo-1795250635413-d025c300d40e?ixlib=rb-4.1.0",
      "regular": "https://plus.unsplash.com/premium_photo-1795250635413-d025c300d40e?ixlib=rb-4.1.0&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=1080&fit=max",
      "small": "https://plus.unsplash.com/premium_photo-1795250635413-d025c300d40e?ixlib=rb-4.1.0&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=400&fit=max"
    },
    "user": {
      "for_hire": false,
      "id": "IFcEhJqem0Q",
      "name": "Annie Spratt",
      "portfolio_url": "https://www.anniespratt.com",
      "total_photos": 50856,
      "url": "https://unsplash.com/@anniespratt",
      "username": "anniespratt"
    },
    "width": 6000
  },
  "description": "From epic drone shots to inspiring moments in nature — enjoy the best background for your desktop or mobile.\r\n\r\n",
  "ends_at": null,
  "featured": true,
  "id": "bo8jQKTaE0Y",
  "media_types": [
    "photo"
  ],
  "observed_at_ms": 1798333052899,
  "owners": [
    {
      "for_hire": false,
      "id": "QV5S1rtoUJ0",
      "name": "Unsplash",
      "portfolio_url": "https://www.threads.net/@unsplash",
      "total_photos": 29,
      "url": "https://unsplash.com/@unsplash",
      "username": "unsplash"
    }
  ],
  "published_at": "2020-04-17T02:31:04Z",
  "slug": "wallpapers",
  "starts_at": "2020-04-15T00:00:00Z",
  "status": "open",
  "title": "Wallpapers",
  "total_photos": 18801,
  "url": "https://unsplash.com/t/wallpapers",
  "visibility": "featured"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The display name of the topic. |
| `slug` | The URL-safe identifier for the topic. |
| `description` | The plain-text summary and guidelines describing the topic. |
| `total_photos` | The total number of submitted photos associated with this topic. |
| `status` | The submission status of the topic, such as 'open'. |
| `owners[].username` | The Unsplash username of the account managing or curating the topic. |
| `cover_photo.id` | The unique alphanumeric identifier for the topic's featured cover image. |
| `cover_photo.urls.regular` | Direct URL to the regular-sized image file for the topic cover photo. |
| `published_at` | The ISO 8601 timestamp when the topic was originally published. |

### Notes

- The `topic` parameter accepts either a short slug (such as `wallpapers`) or a full URL (`https://unsplash.com/t/wallpapers`).
- This endpoint returns only the topic metadata and its single cover photo; it does not return the list or grid of photos within the topic.
- To discover available topic slugs across Unsplash, use [unsplash/list-topics](list-topics.md).
- Data comes from Unsplash and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/unsplash/get-topic.json`](../../../catalog/models/unsplash/get-topic.json) · Store page: https://www.sandbase.ai/model/unsplash/get-topic
