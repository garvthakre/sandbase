# Path of Exile 2 List Announcements API: pricing, parameters and code examples

`pathofexile2/list-announcements` · data API · Path of Exile 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/path-of-exile-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pathofexile2%2Flist-announcements#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to read official Path of Exile 2 developer updates, league reveals, and news announcements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pathofexile2%2Flist-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pathofexile2%2Flist-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pathofexile2/list-announcements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pathofexile2/list-announcements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pathofexile2/list-announcements", {});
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
	result, err := c.Run(ctx, "pathofexile2/list-announcements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pathofexile2/list-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based forum page number.  |
| `limit` | number |  | Maximum number of announcements to return.  |
| `query` | string |  | Optional case-insensitive substring to filter announcement titles.  |

## Details

This API returns official announcement threads published in the Path of Exile 2 Early Access Announcements forum. It accepts optional parameters for filtering thread titles by keyword, setting the maximum number of results, and paginating through forum pages. Requests require no mandatory body parameters to retrieve the latest posts.

### Use cases

- Displaying a live feed of official Path of Exile 2 news and developer updates inside a community website.
- Searching past announcements for specific topic keywords such as console releases or co-op support.
- Sending automated notifications to chat channels when new developer announcements are posted.
- Aggregating official forum thread URLs and publication timestamps for news archiving.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pathofexile2/list-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of announcements to return. |
| `page` | number | No | 1-based forum page number. |
| `query` | string | No | Optional case-insensitive substring to filter announcement titles. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "author": "Natalia_GGG",
      "posted_at": "Dec 13, 2026, 1:49:45 PM",
      "thread_id": "4027362",
      "title": "The Path of Exile 2 Early Access Forums are Now Locked",
      "url": "https://www.pathofexile.com/forum/view-thread/4027362"
    }
  ],
  "page": 1,
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of announcement threads matching the request criteria. |
| `items[].author` | Official forum username of the developer or staff account that posted the thread. |
| `items[].posted_at` | Date and time the thread was published, formatted as a human-readable timestamp string. |
| `items[].thread_id` | Unique forum thread identifier represented as a numeric string. |
| `items[].title` | Subject line or headline of the announcement thread. |
| `items[].url` | Direct URL to view the announcement thread on the official forum. |
| `page` | Current 1-based page number of the returned result set. |
| `total` | Number of announcement items returned in the current response. |

### Notes

- Pagination is 1-based, managed using the `page` parameter and constrained by the `limit` parameter.
- Filtering with the `query` parameter performs a case-insensitive substring search across announcement titles.
- To retrieve release notes and version-specific update logs instead of general announcements, use [pathofexile2/list-patch-notes](list-patch-notes.md).
- Data comes from Path of Exile 2 and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pathofexile2/list-announcements.json`](../../../catalog/models/pathofexile2/list-announcements.json) · Store page: https://www.sandbase.ai/model/pathofexile2/list-announcements
