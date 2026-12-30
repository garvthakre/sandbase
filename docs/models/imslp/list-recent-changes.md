# IMSLP Petrucci Music Library List Recent Changes API: pricing, parameters and code examples

`imslp/list-recent-changes` · data API · IMSLP Petrucci Music Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/imslp-petrucci-music-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=imslp%2Flist-recent-changes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring newly added scores, recordings, and work page updates on IMSLP.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=imslp%2Flist-recent-changes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=imslp%2Flist-recent-changes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "imslp/list-recent-changes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('imslp/list-recent-changes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("imslp/list-recent-changes", {});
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
	result, err := c.Run(ctx, "imslp/list-recent-changes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/imslp/list-recent-changes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Items per page (default 20, max 100).  |
| `namespace` | number |  | Optional MediaWiki namespace ID filter (0=works, 6=files).  |
| `continuation` | string |  | Opaque rcstart timestamp cursor from a previous call.  |

## Details

This API returns a log of recent edits, score uploads, and administrative events from the IMSLP Petrucci Music Library. Requests can be filtered by MediaWiki namespace and paginated using a continuation timestamp cursor.

### Use cases

- Track newly uploaded sheet music and audio files by filtering for file namespace changes.
- Monitor revisions and metadata updates to musical work pages.
- Audit administrative log events such as user creations and deletions.
- Trigger automated processing pipelines when new public domain musical assets are indexed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/imslp/list-recent-changes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque rcstart timestamp cursor from a previous call. |
| `limit` | number | No | Items per page (default 20, max 100). |
| `namespace` | number | No | Optional MediaWiki namespace ID filter (0=works, 6=files). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "2026-12-28T15:36:11Z",
  "items": [
    {
      "change_type": "log",
      "namespace": 2,
      "old_rev_id": 0,
      "page_id": 0,
      "rc_id": 6390613,
      "rev_id": 0,
      "timestamp": "2026-12-28T15:47:46Z",
      "title": "User:Fraluegut1990",
      "url": "https://imslp.org/wiki/User:Fraluegut1990"
    }
  ],
  "limit": 20,
  "source_url": "https://imslp.org/api.php?action=query&list=recentchanges&rclimit=20&format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | ISO 8601 timestamp string acting as a cursor to fetch the next set of older changes. |
| `items[].change_type` | Type of event recorded, such as 'log' for system actions or 'edit' for page revisions. |
| `items[].namespace` | MediaWiki namespace integer ID where the action occurred, such as 0 for works, 2 for users, or 6 for files. |
| `items[].page_id` | Unique integer ID of the affected page, or 0 if the event is a log action without an associated page. |
| `items[].rc_id` | Unique integer identifier for the recent change record. |
| `items[].timestamp` | UTC date and time of the change formatted as an ISO 8601 string. |
| `items[].title` | Title of the affected IMSLP page, including namespace prefixes where applicable. |
| `items[].url` | Direct URL to the affected page on the IMSLP website. |
| `limit` | Number of items returned in the current response. |
| `source_url` | Full upstream query URL used to generate this change list. |

### Notes

- Paginate through historical changes by passing the returned `continuation` value into the `continuation` request parameter.
- The `limit` parameter defaults to 20 items per page and accepts a maximum value of 100.
- Use the `namespace` parameter to isolate specific content, such as 0 for musical work pages or 6 for uploaded score files.
- To view the full text and data of modified entries, use [imslp/get-page](get-page.md) with the title from `items[].title`.
- Data comes from IMSLP Petrucci Music Library and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/imslp/list-recent-changes.json`](../../../catalog/models/imslp/list-recent-changes.json) · Store page: https://www.sandbase.ai/model/imslp/list-recent-changes
