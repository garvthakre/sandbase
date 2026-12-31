# Vercel Page Content API: pricing, parameters and code examples

`vercel/get-page` · data API · Vercel · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vercel.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vercel%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read Vercel documentation, a KB guide, a blog post, a changelog entry or a template's README.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vercel/get-page", "path": "blog/nitro-v3-on-vercel"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vercel/get-page', {'path': 'blog/nitro-v3-on-vercel'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vercel/get-page", {
  "path": "blog/nitro-v3-on-vercel"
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
	result, err := c.Run(ctx, "vercel/get-page", sandbase.Params{
		"path": "blog/nitro-v3-on-vercel",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vercel/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a vercel.com page URL, e.g. https://vercel.com/docs/functions#handle-a-request. Pattern: ^https?://.  |
| `path` | string |  | Page path such as `functions`, `docs/functions/streaming-functions`, `kb/guide/<slug>`, `blog/<slug>`, `changelog/<slug>` or `templates/next.js/<slug>`. `.md` and a `#anchor` are accepted.  |
| `section` | string |  | Heading text or anchor of the section to return, e.g. `Handle a request` or `handle-a-request`.  |
| `max_chars` | number |  | Cut `content` to this many characters. The whole page or section is returned when omitted.  |
| `include_tables` | boolean |  | Also return every Markdown table in the returned scope as structured rows (`tables`). Defaults to false.  |

## Details

Fetches a Vercel page as Markdown along with metadata, headings, and structured tables. It accepts either an internal page path or a full vercel.com URL, with options to limit characters or target specific heading sections.

### Use cases

- Fetch Markdown content for a specific documentation page or knowledge base guide.
- Retrieve the outline of a guide or blog post to inspect sections before loading the full text.
- Extract structured parameter or pricing tables from REST API reference and limits pages.
- Target a specific section of a long document using heading anchors or text.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vercel/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "blog/nitro-v3-on-vercel"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_tables` | boolean | No | Also return every Markdown table in the returned scope as structured rows (`tables`). Defaults to false. |
| `max_chars` | number | No | Cut `content` to this many characters. The whole page or section is returned when omitted. |
| `path` | string | No | Page path such as `functions`, `docs/functions/streaming-functions`, `kb/guide/<slug>`, `blog/<slug>`, `changelog/<slug>` or `templates/next.js/<slug>`. `.md` and a `#anchor` are accepted. |
| `section` | string | No | Heading text or anchor of the section to return, e.g. `Handle a request` or `handle-a-request`. |
| `url` | string | No | Alternatively a vercel.com page URL, e.g. https://vercel.com/docs/functions#handle-a-request. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    "Pooya Parsa"
  ],
  "category": null,
  "chars": 4218,
  "content": "# Nitro v3 on Vercel\n\n**Published:** December 24, 2026 | **Authors:** Pooya Parsa, Rihan Arfan\n\n---\n\n![nitro-v3-hero-light-satin@2x](//images.ctfassets.net/e...",
  "description": null,
  "endpoint": null,
  "kind": "blog",
  "last_updated": null,
  "links": null,
  "markdown_url": "https://vercel.com/blog/nitro-v3-on-vercel.md",
  "observed_at_ms": 1798478026748,
  "outline": [
    {
      "anchor": "running-workflow-server-on-nitro",
      "level": 2,
      "text": "Running Workflow Server on Nitro"
    }
  ],
  "page_type": null,
  "path": "blog/nitro-v3-on-vercel",
  "published": "2026-12-24",
  "section": null,
  "tables": [],
  "title": "Nitro v3 on Vercel",
  "truncated": false,
  "url": "https://vercel.com/blog/nitro-v3-on-vercel"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Page title extracted from the document header. |
| `content` | Markdown text of the page or requested section. |
| `authors[]` | Names of individuals credited with writing the post or guide. |
| `kind` | Category of the page, such as blog, docs, or changelog. |
| `published` | Publication date formatted as YYYY-MM-DD. |
| `chars` | Total character count of the returned Markdown content. |
| `outline[].text` | Heading text for a document section. |
| `outline[].anchor` | URL slug used to link directly to this heading. |
| `outline[].level` | Integer indicating the heading level, such as 2 for an H2. |
| `markdown_url` | Direct URL to the public raw Markdown source. |

### Notes

- Supply either `path` (such as `functions` or `blog/nitro-v3-on-vercel`) or a full vercel.com `url`; paths defaulting without a prefix map to `docs/`.
- Set `include_tables` to true to parse Markdown tables into structured row arrays.
- Use `section` with a heading title or anchor to return only that section and its subheadings.
- To find relevant pages before fetching, search using [vercel/search-docs](search-docs.md) or discover articles via [vercel/list-blog-posts](list-blog-posts.md).
- Data comes from Vercel and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vercel/get-page.json`](../../../catalog/models/vercel/get-page.json) · Store page: https://www.sandbase.ai/model/vercel/get-page
