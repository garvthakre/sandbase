# Path of Exile 2 Patch Notes Details API: pricing, parameters and code examples

`pathofexile2/get-patch-notes` · data API · Path of Exile 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/path-of-exile-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pathofexile2%2Fget-patch-notes#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use with a thread_id from list_patch_notes or list_announcements to read the full patch notes text and bullet points.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pathofexile2%2Fget-patch-notes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pathofexile2%2Fget-patch-notes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pathofexile2/get-patch-notes", "thread_id": "4016665"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pathofexile2/get-patch-notes', {'thread_id': '4016665'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pathofexile2/get-patch-notes", {
  "thread_id": "4016665"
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
	result, err := c.Run(ctx, "pathofexile2/get-patch-notes", sandbase.Params{
		"thread_id": "4016665",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pathofexile2/get-patch-notes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `thread_id` | string | yes | Numeric forum thread ID (e.g. '4016665') or full pathofexile.com/forum/view-thread/... URL. Only threads in the Path of Exile 2 patch notes, announcements and press forums are returned; Path of Exile 1 threads fail…  |

## Details

This API retrieves the complete content and parsed bullet points of an official Path of Exile 2 patch notes or announcement thread. It accepts either a numeric forum thread ID or a complete forum thread URL as its input parameter. The response includes post metadata, full text, and individual changelog entries.

### Use cases

- Displaying formatted patch changelogs inside a dedicated game companion app or community website.
- Fetching the full text of new announcements discovered via thread listing endpoints.
- Extracting specific bug fixes or balance bullet points to notify players via automated chat bots.
- Archiving official Path of Exile 2 patch history and update timestamps in a local database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pathofexile2/get-patch-notes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"thread_id": "4016665"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `thread_id` | string | Yes | Numeric forum thread ID (e.g. '4016665') or full pathofexile.com/forum/view-thread/... URL. Only threads in the Path of Exile 2 patch notes, announcements and press forums are returned; Path of Exile 1 threads fail with not_found. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "Kieren_GGG",
  "body": "0.5.5h Patch Notes Fixed a bug where you could not progress in the Atlas Delirium quest. Fixed a bug where some Expedition Runeforging Recipe Unlocks could b...",
  "bullets": [
    "Fixed a bug where you could not progress in the Atlas Delirium quest."
  ],
  "posted_at": "Nov 17, 2026, 5:23:33 PM",
  "thread_id": "4016665",
  "title": "0.5.5h Patch Notes",
  "url": "https://www.pathofexile.com/forum/view-thread/4016665"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `author` | Username of the staff member who posted the thread. |
| `body` | Full text content of the forum post as a single string. |
| `bullets[]` | Individual patch note items extracted as distinct strings from the post. |
| `posted_at` | Timestamp indicating when the thread was published, formatted as Month Day, Year, Time. |
| `thread_id` | Unique numeric forum thread identifier represented as a string. |
| `title` | Headline or subject line of the forum thread. |
| `url` | Canonical web address for the thread on the official Path of Exile forum. |

### Notes

- The `thread_id` parameter accepts either a numeric string (such as '4016665') or a full URL containing the thread path.
- Only threads from Path of Exile 2 announcement, press, and patch notes forums are supported; requesting Path of Exile 1 threads returns a not_found error.
- Thread IDs can be obtained using [pathofexile2/list-patch-notes](list-patch-notes.md) or [pathofexile2/list-announcements](list-announcements.md).
- Data comes from Path of Exile 2 and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pathofexile2/get-patch-notes.json`](../../../catalog/models/pathofexile2/get-patch-notes.json) · Store page: https://www.sandbase.ai/model/pathofexile2/get-patch-notes
