# Notion Docs, Help Center, Get Release API: pricing, parameters and code examples

`notion/get-release` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Fget-release#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read what a Notion release contains, feature by feature.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-release#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-release#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/get-release", "date": "2026-12-16"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/get-release', {'date': '2026-12-16'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/get-release", {
  "date": "2026-12-16"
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
	result, err := c.Run(ctx, "notion/get-release", sandbase.Params{
		"date": "2026-12-16",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/get-release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.notion.com/releases/ URL, as an alternative to `date`.  |
| `date` | string |  | Release date as listed by list_releases, e.g. `2026-10-13`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `section` | string |  | Heading text or anchor (case-insensitive); returns only that heading and its subsections. A URL anchor selects it too.  |
| `max_chars` | number |  | Cut `content` to this many characters; `chars` still reports the full length.  |

## Details

Returns the contents of a single Notion release notes page formatted as Markdown, including the announcement title, description, feature outline, and text. It requires either a release date in YYYY-MM-DD format or a full Notion release URL. You can also filter the output to a specific section heading or limit the length of the returned text.

### Use cases

- Archiving full Notion release notes into an internal knowledge base or changelog tracker.
- Extracting details for a single feature update using section heading or anchor filtering.
- Monitoring when specific tools, blocks, or integrations were added to Notion.
- Displaying the latest Notion update summaries in team chat or product dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/get-release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-12-16"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Release date as listed by list_releases, e.g. `2026-10-13`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `max_chars` | number | No | Cut `content` to this many characters; `chars` still reports the full length. |
| `section` | string | No | Heading text or anchor (case-insensitive); returns only that heading and its subsections. A URL anchor selects it too. |
| `url` | string | No | A www.notion.com/releases/ URL, as an alternative to `date`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 321,
  "content": "Build the data visualizations and interactive tools you’ve always wanted in Notion. Or make something just for fun.\n\nUse your Notion Agent or favorite coding...",
  "date": "2026-12-16",
  "description": "Build the data visualizations and interactive tools you’ve always wanted in Notion. Or make something just for fun.",
  "observed_at_ms": 1798477947023,
  "outline": [],
  "section": null,
  "title": "Now in beta: Custom Blocks",
  "truncated": false,
  "url": "https://www.notion.com/releases/2026-12-16",
  "version": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chars` | Total character count of the release content before any truncation. |
| `content` | Body text of the release notes converted to Markdown. |
| `date` | Release date in YYYY-MM-DD format. |
| `description` | Short summary or opening description of the release. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the release page was parsed. |
| `outline` | Array of feature headings and sections found in the release. |
| `section` | The section name or anchor used to filter the response, or null if the full release was retrieved. |
| `title` | Headline title of the release page. |
| `truncated` | Boolean indicating whether content was shortened by the max_chars parameter. |
| `url` | Canonical Notion URL for the release notes page. |

### Notes

- To find valid release dates, query [notion/list-releases](list-releases.md).
- Specify either date (pattern ^[0-9]{4}-[0-9]{2}-[0-9]{2}$) or a full Notion release url; unrecognized dates or missing sections return not_found.
- When max_chars is supplied, content is truncated and truncated is set to true, but chars still reflects the original untruncated character count.
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/get-release.json`](../../../catalog/models/notion/get-release.json) · Store page: https://www.sandbase.ai/model/notion/get-release
