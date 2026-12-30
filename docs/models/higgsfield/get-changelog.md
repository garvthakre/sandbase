# Higgsfield Get Changelog API: pricing, parameters and code examples

`higgsfield/get-changelog` · data API · Higgsfield · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=higgsfield%2Fget-changelog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what Higgsfield shipped recently, when a model became available, or whether a feature is on Higgsfield MCP.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Fget-changelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Fget-changelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "higgsfield/get-changelog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('higgsfield/get-changelog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("higgsfield/get-changelog", {});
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
	result, err := c.Run(ctx, "higgsfield/get-changelog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/higgsfield/get-changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text that must appear in the title, summary or body.  |
| `url` | string |  | Changelog URL or a monthly archive URL (https://higgsfield.ai/creator-hub/changelog/2026-11); a #fragment (https://higgsfield.ai/creator-hub/changelog/2026-11#gpt-image-2-6) selects that entry.  |
| `limit` | number |  | Entries to return (default 20).  |
| `since` | string |  | Only entries released on or after this date (YYYY-MM-DD, UTC). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `category` | string |  | Entry category, case-insensitive, e.g. 'Feature' or 'Improvement'.  |

## Details

This API returns product changelog entries for Higgsfield, sorted with the newest releases first. It provides entry titles, categories, publication timestamps, Markdown content, and summaries. All parameters are optional, but requests can be filtered by text query, category, start date, result limit, or specific entry URL.

### Use cases

- Monitor recent model releases and feature deployments across the web, CLI, and MCP interfaces.
- Check when support for specific tools or integrations was added by searching title and body text.
- Retrieve the full Markdown description of a single release using a changelog URL with an anchor fragment.
- Filter product updates released after a specific date to populate internal developer summaries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/higgsfield/get-changelog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Entry category, case-insensitive, e.g. 'Feature' or 'Improvement'. |
| `limit` | number | No | Entries to return (default 20). |
| `q` | string | No | Case-insensitive text that must appear in the title, summary or body. |
| `since` | string | No | Only entries released on or after this date (YYYY-MM-DD, UTC). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `url` | string | No | Changelog URL or a monthly archive URL (https://higgsfield.ai/creator-hub/changelog/2026-11); a #fragment (https://higgsfield.ai/creator-hub/changelog/2026-11#gpt-image-2-6) selects that entry. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "anchor": null,
  "categories": [
    {
      "count": 75,
      "name": "Release"
    }
  ],
  "category": null,
  "count": 20,
  "entries": [
    {
      "anchor": "genkai",
      "category": "Release",
      "content": "A new Higgsfield tool that turns a regular video into anime, with dramatic camera angles, impact frames, speed lines, and fast cuts.\n\nOutput runs up to 44 se...",
      "published_at": "2026-12-26T13:50:00Z",
      "summary": "Higgsfield Genkai converts a regular video into anime with impact frames, speed lines, and fast cuts. Output up to 44 seconds, at 480p or 1080p.",
      "title": "Higgsfield Genkai",
      "url": "https://higgsfield.ai/creator-hub/changelog#genkai"
    }
  ],
  "observed_at_ms": 1798475022092,
  "q": null,
  "since": null,
  "total": 222
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of changelog entries returned in this response. |
| `total` | The total number of changelog entries available across the full archive. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the changelog data was retrieved. |
| `categories[].name` | The label of the changelog category, such as Release, Improvement, or Announcement. |
| `categories[].count` | The total number of entries filed under this category. |
| `entries[].anchor` | The URL fragment identifier corresponding to the entry. |
| `entries[].title` | The headline of the changelog entry. |
| `entries[].published_at` | The release date and time in ISO 8601 UTC format. |
| `entries[].summary` | A brief overview of the changes included in the release. |
| `entries[].content` | The complete changelog entry body formatted as Markdown. |

### Notes

- The `since` parameter requires an ISO date formatted as YYYY-MM-DD in UTC.
- Passing a URL containing a `#fragment` in the `url` parameter isolates and returns that specific changelog item.
- The default response returns 20 entries unless modified by the `limit` parameter.
- For broader product announcements and tutorials, use [higgsfield/list-blog-posts](list-blog-posts.md).
- Data comes from Higgsfield and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/higgsfield/get-changelog.json`](../../../catalog/models/higgsfield/get-changelog.json) · Store page: https://www.sandbase.ai/model/higgsfield/get-changelog
