# Spreaker Get Show API: pricing, parameters and code examples

`spreaker/get-show` · data API · Spreaker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spreaker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spreaker%2Fget-show#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a show_id or a spreaker.com/podcast/ URL and need the show's metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Fget-show#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Fget-show#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spreaker/get-show", "show_id": 6292482}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spreaker/get-show', {'show_id': 6292482})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spreaker/get-show", {
  "show_id": 6292482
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
	result, err := c.Run(ctx, "spreaker/get-show", sandbase.Params{
		"show_id": 6292482,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spreaker/get-show` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.spreaker.com/podcast/{slug}--{show_id} URL (the id after the final `--` is used).  |
| `show_id` | number |  | Spreaker show id.  |

## Details

The Spreaker Get Show API retrieves the public profile and metadata for a single podcast show on Spreaker. It returns information such as the title, description, category, cover artwork, author profile, and the timestamp of the most recent episode. The request accepts either a numeric Spreaker show ID or a full Spreaker podcast URL.

### Use cases

- Displaying detailed podcast metadata such as artwork and descriptions within a media directory.
- Checking the last publication date to determine if a podcast is actively releasing new episodes.
- Extracting the show ID and author account ID from a public Spreaker web link.
- Categorizing podcasts based on their assigned Spreaker genre and language settings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spreaker/get-show" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"show_id": 6292482}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `show_id` | number | No | Spreaker show id. |
| `url` | string | No | A www.spreaker.com/podcast/{slug}--{show_id} URL (the id after the final `--` is used). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ai_generated": false,
  "author": {
    "description": null,
    "fullname": "Bloomberg",
    "image_original_url": null,
    "image_url": null,
    "kind": "producer",
    "plan": "external",
    "site_url": "https://www.spreaker.com/user/bloomberg--17978507",
    "user_id": 17978507,
    "username": null
  },
  "author_id": 17978507,
  "author_name": null,
  "category": {
    "category_id": 147,
    "level": 2,
    "name": "Business News",
    "permalink": "news-business-news"
  },
  "category_2": null,
  "category_2_id": null,
  "category_3": null,
  "category_3_id": null,
  "category_id": 147,
  "copyright": null,
  "description": "Listen for the latest in finance, economics and investment. Jonathan Ferro, Lisa Abramowicz and Annmarie Hordern bring you interviews from Bloomberg Surveill...",
  "description_html": "Listen for the latest in finance, economics and investment. <br /><br />Jonathan Ferro, Lisa Abramowicz and Annmarie Hordern bring you interviews from Bloomb...",
  "episodes_sorting": "newest",
  "explicit": false,
  "facebook_url": null,
  "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/ef48eeae71a31b6293138910e3c2d311.jpg",
  "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/ef48eeae71a31b6293138910e3c2d311.jpg",
  "itunes_url": null,
  "language": "en",
  "last_episode_at": "2026-12-28T13:27:59Z",
  "observed_at_ms": 1798478140542,
  "owner_name": null,
  "permalink": null,
  "show_id": 6292482,
  "site_url": "https://www.spreaker.com/podcast/bloomberg-surveillance--6292482",
  "slug": "bloomberg-surveillance",
  "title": "Bloomberg Surveillance",
  "twitter_name": null,
  "website_url": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `show_id` | Unique numeric identifier for the show on Spreaker. |
| `title` | The public display title of the podcast show. |
| `description` | Plain text summary and overview of the podcast. |
| `author.user_id` | Numeric identifier of the user or producer account that owns the show. |
| `category.name` | Name of the primary content category assigned to the show. |
| `image_original_url` | Direct URL to the full-resolution cover image file. |
| `language` | Two-letter ISO language code for the show's primary spoken language. |
| `last_episode_at` | UTC timestamp of the most recent episode release in ISO 8601 format. |
| `explicit` | Boolean flag indicating whether the podcast contains explicit content. |

### Notes

- You must provide either `show_id` directly or a valid `url` ending with `--{show_id}`; if using `url`, the endpoint extracts the ID following the trailing `--` delimiter.
- Optional external links such as `facebook_url`, `itunes_url`, and `website_url` return `null` when not configured by the publisher.
- To retrieve individual episodes published by this show, pass the `show_id` to [spreaker/list-show-episodes](list-show-episodes.md).
- Data comes from Spreaker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spreaker/get-show.json`](../../../catalog/models/spreaker/get-show.json) · Store page: https://www.sandbase.ai/model/spreaker/get-show
