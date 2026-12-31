# Railway Documentation Page API: pricing, parameters and code examples

`railway/get-doc-page` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Fget-doc-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read primary Railway documentation: deployments, builds, variables, volumes, databases, networking, domains, the CLI, pricing and the public API.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-doc-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-doc-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/get-doc-page", "path": "quick-start"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/get-doc-page', {'path': 'quick-start'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/get-doc-page", {
  "path": "quick-start"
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
	result, err := c.Run(ctx, "railway/get-doc-page", sandbase.Params{
		"path": "quick-start",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/get-doc-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a docs URL, e.g. https://docs.railway.com/cron-jobs. Pattern: ^https?://.  |
| `path` | string |  | Page path such as `cron-jobs` or `guides/rails`; a leading slash and `.md` are accepted.  |
| `max_chars` | number |  | Cut `content` to this many characters. The whole document is returned when omitted.  |

## Details

This API retrieves a single Railway documentation page as clean Markdown alongside structured page metadata. It accepts either a documentation path or a full documentation URL and returns the page title, description, heading outline, and body content.

### Use cases

- Load Railway deployment and build documentation directly into developer tooling or assistant context windows.
- Inspect the heading outline of a guide to identify specific subtopics before reading the full text.
- Fetch troubleshooting guides for database, volume, and networking issues programmatically.
- Extract specific CLI syntax or API reference sections using character-limited previews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/get-doc-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "quick-start"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut `content` to this many characters. The whole document is returned when omitted. |
| `path` | string | No | Page path such as `cron-jobs` or `guides/rails`; a leading slash and `.md` are accepted. |
| `url` | string | No | Alternatively a docs URL, e.g. https://docs.railway.com/cron-jobs. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 12949,
  "content": "Railway is a deployment platform that lets you provision infrastructure, develop locally with that infrastructure, and deploy to the cloud or simply run read...",
  "description": "Get started with Railway in minutes! This Quick Start tutorial walks you through deploying your first app via GitHub, the CLI, a Docker image, or a template.",
  "markdown_url": "https://docs.railway.com/quick-start.md",
  "observed_at_ms": 1798478071842,
  "outline": [
    {
      "level": 2,
      "text": "Deploying your project - from GitHub"
    }
  ],
  "path": "quick-start",
  "title": "Quick Start Tutorial",
  "truncated": false,
  "url": "https://docs.railway.com/quick-start"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the documentation page. |
| `description` | A short summary of the documentation page. |
| `content` | The page body rendered as Markdown text. |
| `chars` | The total number of characters in the content string. |
| `truncated` | A boolean indicating whether content was shortened to fit max_chars. |
| `outline[]` | An array of heading sections found in the page. |
| `outline[].level` | The heading level in the document hierarchy, such as 2 for an H2. |
| `outline[].text` | The text label of the section heading. |
| `url` | The canonical URL of the documentation page. |
| `observed_at_ms` | Timestamp indicating when the page was retrieved, in milliseconds since the Unix epoch. |

### Notes

- Supply either `path` (e.g., `quick-start` or `guides/rails`) or a full `url`; paths with or without leading slashes or `.md` extensions are accepted.
- If a given path does not directly match a file, the index is searched; if exactly one indexed page ends with that slug, it is returned automatically.
- Use `max_chars` to constrain response length; when active, `truncated` is set to true.
- To discover valid page paths across all Railway documentation, use [railway/list-docs](list-docs.md).
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/get-doc-page.json`](../../../catalog/models/railway/get-doc-page.json) · Store page: https://www.sandbase.ai/model/railway/get-doc-page
