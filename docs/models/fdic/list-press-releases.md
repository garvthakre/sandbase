# FDIC Official Portal List Press Releases API: pricing, parameters and code examples

`fdic/list-press-releases` · data API · FDIC Official Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-official-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fdic%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring FDIC enforcement announcements, board approvals, deposit insurance decisions, and agency press releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fdic%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fdic%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fdic/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fdic/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fdic/list-press-releases", {});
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
	result, err := c.Run(ctx, "fdic/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fdic/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Query.  |

## Details

This API retrieves official FDIC press releases listed in reverse chronological order from the agency's news portal. It accepts optional parameters for keyword search queries, result limits, and pagination offsets.

### Use cases

- Tracking monthly FDIC regulatory enforcement action announcements against financial institutions.
- Monitoring agency decisions on deposit insurance applications and new bank charters.
- Auditing executive leadership announcements and organizational restructuring at the FDIC.
- Searching historical agency statements for specific bank names or regulatory topics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fdic/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `page` | number | No | Page. |
| `query` | string | No | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "categories": [],
      "path": "/news/press-releases/2026/fdic-publishes-november-enforcement-actions",
      "published_at": "2026-12-28",
      "published_label": "Dec 28, 2026",
      "release_number": null,
      "title": "FDIC Publishes November Enforcement Actions",
      "url": "https://www.fdic.gov/news/press-releases/2026/fdic-publishes-november-enforcement-actions"
    }
  ],
  "page": 0,
  "source_url": "https://www.fdic.gov/news/press-releases?items_per_page=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of press release items returned in the current response page. |
| `page` | The zero-based index of the returned results page. |
| `source_url` | The direct FDIC portal URL corresponding to the requested page and query. |
| `items[].title` | The headline of the press release. |
| `items[].published_at` | The publication date formatted as an ISO 8601 date string (YYYY-MM-DD). |
| `items[].published_label` | The human-readable display string for the publication date, such as 'Dec 28, 2026'. |
| `items[].release_number` | The official FDIC press release identifier code, or null if unassigned. |
| `items[].url` | The full canonical URL pointing to the press release on fdic.gov. |
| `items[].path` | The relative web path for the press release on the FDIC website. |
| `items[].categories` | An array of topic or category tags associated with the press release. |

### Notes

- Pagination uses zero-indexed page numbers passed through the `page` parameter alongside the `limit` parameter.
- Filter announcements by keyword or institution name by passing a search string in the `query` parameter.
- To track formal regulatory directives sent to financial institutions rather than general public news, use [fdic/list-fils](list-fils.md).
- Data comes from FDIC Official Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fdic/list-press-releases.json`](../../../catalog/models/fdic/list-press-releases.json) · Store page: https://www.sandbase.ai/model/fdic/list-press-releases
