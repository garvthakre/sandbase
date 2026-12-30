# Notion Docs, Help Center, List Releases API: pricing, parameters and code examples

`notion/list-releases` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Flist-releases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what Notion shipped recently or when a product feature was announced.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/list-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/list-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/list-releases", {});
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
	result, err := c.Run(ctx, "notion/list-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/list-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text matched against the release title.  |
| `limit` | number |  | Page size, 1-200. Defaults to 20.  |
| `since` | string |  | Only releases on or after this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `until` | string |  | Only releases on or before this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `offset` | number |  | Records to skip. Defaults to 0.  |

## Details

Returns a paginated list of official Notion product release notes ordered newest first, including release titles, publication dates, and URLs. It accepts optional filters for title keywords, date ranges, and pagination offsets.

### Use cases

- Monitor newly shipped Notion features and product updates automatically.
- Determine the exact announcement date of a specific Notion capability using keyword search.
- Retrieve release URLs across a specific date range to feed into an internal changelog tracker.
- Fetch release metadata before requesting full release note content using [notion/get-release](get-release.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/list-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Page size, 1-200. Defaults to 20. |
| `offset` | number | No | Records to skip. Defaults to 0. |
| `q` | string | No | Case-insensitive text matched against the release title. |
| `since` | string | No | Only releases on or after this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `until` | string | No | Only releases on or before this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "latest_date": "2026-12-16",
  "next_offset": 20,
  "observed_at_ms": 1798475122666,
  "query": {
    "limit": 20,
    "offset": 0,
    "q": null,
    "since": null,
    "until": null
  },
  "releases": [
    {
      "date": "2026-12-16",
      "title": "Now in beta: Custom Blocks",
      "url": "https://www.notion.com/releases/2026-12-16",
      "version": null
    }
  ],
  "source_url": "https://www.notion.com/releases/rss.xml",
  "total_count": 156
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of release records returned in the current response page. |
| `total_count` | Total number of releases matching the query criteria across all pages. |
| `next_offset` | Offset value to pass in subsequent requests to retrieve the next page of results, or null if no further pages exist. |
| `latest_date` | Publication date of the most recent release note in the dataset in YYYY-MM-DD format. |
| `observed_at_ms` | Unix timestamp in milliseconds when the release feed was recorded. |
| `releases[].date` | Publication date of the individual release in YYYY-MM-DD format. |
| `releases[].title` | Headline title of the release note. |
| `releases[].url` | Full web URL to the official Notion release page. |
| `releases[].version` | Version string if specified in the title format (such as 'Notion 3.8'), otherwise null. |
| `source_url` | URL of the upstream RSS feed used to generate the release records. |

### Notes

- Date parameters `since` and `until` must follow the exact `YYYY-MM-DD` pattern and represent inclusive date boundaries.
- Pagination uses `limit` (between 1 and 200, default 20) and `offset` (default 0); supply `next_offset` from the response to fetch subsequent pages.
- Full text content for individual entries can be retrieved via [notion/get-release](get-release.md).
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/list-releases.json`](../../../catalog/models/notion/list-releases.json) · Store page: https://www.sandbase.ai/model/notion/list-releases
