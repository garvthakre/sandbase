# xAI Website Page Content API: pricing, parameters and code examples

`x-ai/get-site-page` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Fget-site-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get page titles, outlines, links, and stripped Markdown content from x.ai, grok.com, and spacexsi.com by providing a relative path or full page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fget-site-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fget-site-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/get-site-page", "path": "/colossus"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/get-site-page', {'path': '/colossus'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/get-site-page", {
  "path": "/colossus"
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
	result, err := c.Run(ctx, "x-ai/get-site-page", sandbase.Params{
		"path": "/colossus",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/get-site-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively an x.ai, grok.com or spacexsi.com URL, e.g. https://spacexsi.com/colossus. Pattern: ^https?://.  |
| `path` | string |  | Page path on x.ai, e.g. `/colossus`; x.ai redirects most paths to grok.com or spacexsi.com.  |
| `max_chars` | number |  | Truncate `content` to this many characters; the whole text is returned when omitted.  |

## Details

This API fetches content and metadata from x.ai, grok.com, and spacexsi.com web pages, following redirects automatically. It takes either a relative site path or a full URL and returns clean Markdown content stripped of headers and footers, alongside page titles, canonical URLs, outlines, and embedded links.

### Use cases

- Extract clean text from product announcements and infrastructure updates on spacexsi.com.
- Verify metadata, canonical URLs, and robots directives for Grok Bot documentation and guides.
- Parse the header outline and internal links of xAI technical pages for structured indexing.
- Monitor official statements and technical specifications regarding the Colossus training cluster.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/get-site-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "/colossus"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content` to this many characters; the whole text is returned when omitted. |
| `path` | string | No | Page path on x.ai, e.g. `/colossus`; x.ai redirects most paths to grok.com or spacexsi.com. |
| `url` | string | No | Alternatively an x.ai, grok.com or spacexsi.com URL, e.g. https://spacexsi.com/colossus. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "canonical_url": "https://spacexsi.com/colossus",
  "chars": 2008,
  "content": "The build\n\n## We go further, faster.\n\nWe were told it would take 24 months. We ran the project ourselves, questioned every requirement, removed what wasn’t n...",
  "description": "Colossus is SpaceXSI's SI training supercomputer, built in 122 days. Learn how we built the most powerful SI training system and what's next.",
  "image_url": "https://spacexsi.com/colossus/opengraph-image-1wvobn.png?opengraph-image.2bgpk9_r5q6am.png?dpl=06d761ba48cd7fb2b255ea0cfde22b828941e284",
  "links": [
    {
      "rel": null,
      "text": "01 Grok 3 Superior reasoning blended with extensive pretraining knowledge. Feb 19, 2025",
      "url": "https://spacexsi.com/news/grok-3"
    }
  ],
  "observed_at_ms": 1798477919813,
  "outline": [
    {
      "anchor": "we-go-further-faster",
      "level": 2,
      "text": "We go further, faster."
    }
  ],
  "robots": null,
  "title": "Colossus: The World's Largest SI Supercomputer | SpaceX Super Intelligence",
  "truncated": false,
  "url": "https://spacexsi.com/colossus"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `url` | The final resolved URL of the fetched page after following redirects. |
| `canonical_url` | The canonical URL declared in the page's HTML head. |
| `title` | The HTML title element of the page. |
| `description` | The content of the page's meta description tag. |
| `content` | The main readable body of the page formatted as Markdown, excluding navigation and footers. |
| `chars` | The total character count of the content string. |
| `truncated` | Boolean flag indicating whether the content was cut short by the max_chars parameter. |
| `outline[].text` | The heading text corresponding to an entry in the document's heading structure. |
| `links[].url` | The destination URL extracted from a body link found on the page. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the page content was retrieved. |

### Notes

- Accepts either a relative path (such as `/colossus`) or a full URL starting with `http://` or `https://` on `x.ai`, `grok.com`, or `spacexsi.com`.
- Paths under `/tools/` are disallowed by robots.txt and will be refused by the endpoint.
- Requests for unknown pages return a `not_found` error status.
- Use the [x-ai/list-pages](list-pages.md) API to discover available page paths across supported domains.
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/get-site-page.json`](../../../catalog/models/x-ai/get-site-page.json) · Store page: https://www.sandbase.ai/model/x-ai/get-site-page
