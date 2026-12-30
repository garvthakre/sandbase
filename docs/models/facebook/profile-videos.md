# Facebook Profile Uploaded Videos API: pricing, parameters and code examples

`facebook/profile-videos` · data API · Facebook · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/facebook.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=facebook%2Fprofile-videos#inspect)

**Price:** $0.028571 per call · **Modes:** sync

List uploaded videos from a Facebook profile using a profile ID and cursor pagination.

## Pricing

- **$0.028571 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fprofile-videos#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fprofile-videos#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "facebook/profile-videos", "profileId": "100044541544829"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('facebook/profile-videos', {'profileId': '100044541544829'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("facebook/profile-videos", {
  "profileId": "100044541544829"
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
	result, err := c.Run(ctx, "facebook/profile-videos", sandbase.Params{
		"profileId": "100044541544829",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/facebook/profile-videos` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | The end_cursor from the previous response at data.data.node.uploaded_videos.page_info. Omit for the first page.  |
| `profileId` | string | yes | The Facebook profile ID.  |

## Details

This endpoint returns the uploaded video history for a given Facebook profile ID. It requires the profile identifier and accepts an optional cursor string to navigate through multi-page results. Responses contain video entries, total counts, and pagination state details.

### Use cases

- Audit video activity and posting frequency for individual creator profiles.
- Archive metadata for historical video uploads linked to a specific user.
- Track changes in total uploaded video counts on monitored accounts.
- Ingest public video post logs for media research and engagement analytics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/facebook/profile-videos" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"profileId": "100044541544829"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `profileId` | string | Yes | The Facebook profile ID. |
| `cursor` | string | No | The end_cursor from the previous response at data.data.node.uploaded_videos.page_info. Omit for the first page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "node": {
      "__typename": "User",
      "id": "100044541544829",
      "strong_id__": "100044541544829",
      "uploaded_videos": {
        "count": 0,
        "nodes": [],
        "page_info": {
          "end_cursor": null,
          "has_next_page": false,
          "has_previous_page": false,
          "start_cursor": null
        }
      }
    }
  },
  "extensions": {
    "is_final": true,
    "server_metadata": {
      "request_start_time_ms": 1798524495274,
      "time_at_flush_ms": 1798524495369
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.node.id` | The unique numeric identifier of the Facebook profile. |
| `data.node.__typename` | The schema type of the returned entity, such as User. |
| `data.node.uploaded_videos.count` | The total count of uploaded videos associated with the profile. |
| `data.node.uploaded_videos.nodes` | The list of uploaded video objects for the current page. |
| `data.node.uploaded_videos.page_info.end_cursor` | The cursor string to pass in the next request for subsequent results. |
| `data.node.uploaded_videos.page_info.has_next_page` | Indicates whether additional pages of uploaded videos are available. |
| `data.node.uploaded_videos.page_info.start_cursor` | The cursor string marking the start of the current result set. |
| `extensions.is_final` | Indicates whether the response payload from the server is complete. |

### Notes

- Supply a numeric Facebook profile ID in profileId.
- Omit the cursor parameter on the initial request, then pass page_info.end_cursor to retrieve subsequent pages.
- Profiles with no uploaded videos return an empty nodes array and a count of 0.

### Pricing

$0.028571 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/facebook/profile-videos.json`](../../../catalog/models/facebook/profile-videos.json) · Store page: https://www.sandbase.ai/model/facebook/profile-videos
