# xAI Documentation Page API: pricing, parameters and code examples

`x-ai/get-page` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read official Grok API guidance such as rate limit tiers, prompt caching rules, structured outputs or the REST API reference, ideally one section at a time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/get-page", "path": "developers/rate-limits", "section": "Rate limit tiers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/get-page', {'path': 'developers/rate-limits', 'section': 'Rate limit tiers'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/get-page", {
  "path": "developers/rate-limits",
  "section": "Rate limit tiers"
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
	result, err := c.Run(ctx, "x-ai/get-page", sandbase.Params{
		"path": "developers/rate-limits",
		"section": "Rate limit tiers",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a docs.grok.com (or legacy docs.x.ai) URL, e.g. https://docs.grok.com/developers/rate-limits#rate-limit-tiers. Pattern: ^https?://.  |
| `path` | string |  | Docs path such as `developers/rate-limits` (a leading slash, `.md` suffix or `#anchor` is accepted).  |
| `section` | string |  | Heading text or anchor, e.g. `Rate limit tiers`.  |
| `max_chars` | number |  | Truncate `content` to this many characters; the whole text is returned when omitted.  |

## Details

This API retrieves documentation pages from docs.grok.com as structured Markdown. It accepts a documentation relative path or URL, along with optional parameters to scope content to a specific section heading and cap total character length.

### Use cases

- Fetch current API rate limit tiers and token allocation tables for automated usage monitoring.
- Extract prompt caching guidelines or structured output syntax for in-editor developer assistants.
- Parse full documentation outlines and headings to generate navigation trees or internal indexers.
- Pull isolated API reference sections directly into continuous integration workflows or validation scripts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "developers/rate-limits", "section": "Rate limit tiers"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content` to this many characters; the whole text is returned when omitted. |
| `path` | string | No | Docs path such as `developers/rate-limits` (a leading slash, `.md` suffix or `#anchor` is accepted). |
| `section` | string | No | Heading text or anchor, e.g. `Rate limit tiers`. |
| `url` | string | No | Alternatively a docs.grok.com (or legacy docs.x.ai) URL, e.g. https://docs.grok.com/developers/rate-limits#rate-limit-tiers. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "Key information",
  "chars": 693,
  "content": "## Rate limit tiers\n\nYour tier is based on cumulative spend on the Grok API since January 1, 2026. Tiers unlock automatically as your spend increases.\n\n| Tie...",
  "description": "Every Grok API team has per-model rate limits on two dimensions: requests per second (RPS) and tokens per minute (TPM). Your per-second limit is derived from...",
  "markdown_url": "https://docs.grok.com/developers/rate-limits.md",
  "observed_at_ms": 1798477920593,
  "outline": [
    {
      "anchor": "key-information",
      "level": 4,
      "text": "Key information"
    }
  ],
  "path": "developers/rate-limits",
  "section": {
    "anchor": "rate-limit-tiers",
    "level": 2,
    "text": "Rate limit tiers"
  },
  "title": "Rate limits",
  "truncated": false,
  "url": "https://docs.grok.com/developers/rate-limits"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The top-level documentation grouping or section the page belongs to. |
| `chars` | The character count of the returned Markdown content string. |
| `content` | The page content rendered as Markdown, scoped to the requested section if specified. |
| `description` | The introductory summary or metadata lead description of the documentation page. |
| `markdown_url` | Direct URL to the raw `.md` source file on docs.grok.com. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the document was retrieved. |
| `outline[].anchor` | URL fragment anchor corresponding to a document heading. |
| `outline[].level` | Heading level in the Markdown hierarchy, such as 1 for H1 or 2 for H2. |
| `section.text` | Text label of the filtered section heading when scoped by the request parameter. |
| `truncated` | Boolean flag indicating whether the content was cut short by the `max_chars` parameter. |

### Notes

- Identify pages using either a relative path such as `developers/rate-limits` or a full URL from docs.grok.com or legacy docs.x.ai.
- Passing an unrecognized path or `section` heading returns a `not_found` error.
- Use [x-ai/list-pages](list-pages.md) or [x-ai/search-docs](search-docs.md) to discover available document paths and anchors.
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/get-page.json`](../../../catalog/models/x-ai/get-page.json) · Store page: https://www.sandbase.ai/model/x-ai/get-page
