# Steam Community Workshop and discussions Get Item API: pricing, parameters and code examples

`steamcommunity/get-item` · data API · Steam Community Workshop and discussions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steam-community-workshop-and-discussions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steamcommunity%2Fget-item#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use with a published file id from search_items or a pasted steamcommunity.com/sharedfiles/filedetails/?id=<id> link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steamcommunity%2Fget-item#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steamcommunity%2Fget-item#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steamcommunity/get-item", "published_file_id": "2023507013"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steamcommunity/get-item', {'published_file_id': '2023507013'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steamcommunity/get-item", {
  "published_file_id": "2023507013"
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
	result, err := c.Run(ctx, "steamcommunity/get-item", sandbase.Params{
		"published_file_id": "2023507013",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steamcommunity/get-item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Workshop item page, e.g. https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077. Use this or published_file_id.  |
| `published_file_id` | string |  | Steam Workshop published file id, e.g. "2009463077". Use this or url. Pattern: ^[1-9][0-9]{0,19}$.  |

## Details

This endpoint returns metadata for a single public Steam Workshop item, including its title, full description, associated game, engagement metrics, tags, and required dependencies. It accepts either a numeric workshop published file ID or a full Steam Workshop item URL.

### Use cases

- Resolving prerequisite mod dependencies automatically inside custom game launchers or mod managers.
- Displaying workshop item overviews, preview images, and tags within community dashboard tools.
- Tracking item popularity metrics such as active subscriptions, lifetime favorites, and view counts.
- Inspecting mod update timestamps and file sizes to detect when local installations are out of date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steamcommunity/get-item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"published_file_id": "2023507013"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `published_file_id` | string | No | Steam Workshop published file id, e.g. "2009463077". Use this or url. Pattern: ^[1-9][0-9]{0,19}$. |
| `url` | string | No | Workshop item page, e.g. https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077. Use this or published_file_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item": {
    "app_id": 294100,
    "app_name": "RimWorld",
    "created_at": "2020-03-15T17:43:43Z",
    "description": "[img]https://i.imgur.com/7S9O9bk.png[/img]\r\nThe Vanilla Expanded Framework (VEF) is a core modding library required by many of the Vanilla Expanded mods. It ...",
    "favorited": 94225,
    "file_size_bytes": 21608520,
    "lifetime_favorited": 106682,
    "lifetime_subscriptions": 2795848,
    "preview_image_url": "https://images.steamusercontent.com/ugc/12020737992790215255/AF2BD062EC30FF90D6CDC18D1B592548A01646BC/",
    "published_file_id": "2023507013",
    "required_items": [
      {
        "published_file_id": "2009463077",
        "title": "Harmony",
        "url": "https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077"
      }
    ],
    "subscriptions": 2074487,
    "tags": [
      "Mod"
    ],
    "time_created": 1584294223,
    "time_updated": 1798459013,
    "title": "Vanilla Expanded Framework",
    "updated_at": "2026-12-28T11:56:53Z",
    "url": "https://steamcommunity.com/sharedfiles/filedetails/?id=2023507013",
    "views": 1915437,
    "visibility": "public"
  },
  "observed_at_ms": 1798478111314
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item.app_id` | Steam application identifier for the game associated with the workshop item. |
| `item.title` | Title of the workshop item. |
| `item.description` | Full text description of the item, including Steam BBCode formatting. |
| `item.file_size_bytes` | File size of the workshop item in bytes. |
| `item.subscriptions` | Current number of active subscribers. |
| `item.required_items[].published_file_id` | Published file identifier of a required prerequisite item. |
| `item.tags[]` | Category and version labels assigned to the workshop item. |
| `item.updated_at` | Timestamp of the last item update in ISO 8601 format. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the record was observed. |

### Notes

- Supply either `published_file_id` as a numeric string or `url`; only one parameter is needed.
- Identifiers can be found via [steamcommunity/search-items](search-items.md).
- The endpoint only resolves standard workshop items; guides, collections, and screenshots will return not found.
- Comments, changelogs, creator profile details, and direct file downloads are not included in the response.
- Data comes from Steam Community Workshop and discussions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steamcommunity/get-item.json`](../../../catalog/models/steamcommunity/get-item.json) · Store page: https://www.sandbase.ai/model/steamcommunity/get-item
