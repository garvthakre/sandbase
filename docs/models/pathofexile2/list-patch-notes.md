# Path of Exile 2 List Patch Notes API: pricing, parameters and code examples

`pathofexile2/list-patch-notes` · data API · Path of Exile 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/path-of-exile-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pathofexile2%2Flist-patch-notes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to discover recent Path of Exile 2 patches, hotfixes, and restarts and obtain thread_id values for get_patch_notes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pathofexile2%2Flist-patch-notes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pathofexile2%2Flist-patch-notes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pathofexile2/list-patch-notes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pathofexile2/list-patch-notes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pathofexile2/list-patch-notes", {});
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
	result, err := c.Run(ctx, "pathofexile2/list-patch-notes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pathofexile2/list-patch-notes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based forum page number.  |
| `limit` | number |  | Maximum number of patch note threads to return.  |
| `query` | string |  | Optional case-insensitive substring to filter patch note titles (e.g. 'Patch Notes', 'Hotfix', '1.0').  |

## Details

This API lists official Path of Exile 2 patch note threads, hotfixes, and server restart announcements from the forum. It accepts optional parameters to filter titles by keyword and control pagination through page index and limit values.

### Use cases

- Track recent hotfix and realm restart threads following maintenance windows.
- Search for specific game version releases by matching substrings such as "1.0" or "0.5.5".
- Collect thread IDs to pass to the patch detail endpoint for full change logs.
- Populate an automated community feed or Discord bot with new game updates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pathofexile2/list-patch-notes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of patch note threads to return. |
| `page` | number | No | 1-based forum page number. |
| `query` | string | No | Optional case-insensitive substring to filter patch note titles (e.g. 'Patch Notes', 'Hotfix', '1.0'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "author": "Stacey_GGG",
      "posted_at": "Dec 8, 2026, 1:49:05 AM",
      "thread_id": "4023062",
      "title": "Content Update 1.0.0 — Path of Exile 2: Full Release",
      "url": "https://www.pathofexile.com/forum/view-thread/4023062"
    }
  ],
  "page": 1,
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | Array of patch note forum thread summary objects matching the request criteria. |
| `items[].author` | Official forum username of the developer or staff member who published the thread. |
| `items[].posted_at` | Publication date and time formatted as a localized string. |
| `items[].thread_id` | Unique forum thread identifier string. |
| `items[].title` | Headline or subject line of the forum thread. |
| `items[].url` | Direct URL to view the thread on the official Path of Exile website. |
| `page` | Current 1-based page number of the returned dataset. |
| `total` | Count of thread items returned in the current response. |

### Notes

- Pagination is 1-based using the `page` parameter, alongside `limit` to set the batch size.
- The `query` parameter applies a case-insensitive substring search against thread titles.
- Use the returned `thread_id` with [pathofexile2/get-patch-notes](get-patch-notes.md) to fetch the full text and details of a patch.
- Data comes from Path of Exile 2 and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pathofexile2/list-patch-notes.json`](../../../catalog/models/pathofexile2/list-patch-notes.json) · Store page: https://www.sandbase.ai/model/pathofexile2/list-patch-notes
