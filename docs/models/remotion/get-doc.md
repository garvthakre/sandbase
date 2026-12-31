# Remotion Developer Docs Page Content API: pricing, parameters and code examples

`remotion/get-doc` · data API · Remotion Developer Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/remotion-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=remotion%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific Remotion guide, hook, CLI command, or API reference page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=remotion%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=remotion%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "remotion/get-doc", "path": "/docs/use-current-frame"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('remotion/get-doc', {'path': '/docs/use-current-frame'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("remotion/get-doc", {
  "path": "/docs/use-current-frame"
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
	result, err := c.Run(ctx, "remotion/get-doc", sandbase.Params{
		"path": "/docs/use-current-frame",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/remotion/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Remotion doc path (e.g. /docs/use-current-frame or docs/basics) or full remotion.dev URL.  |

## Details

This API retrieves the full text and metadata for an individual Remotion documentation or API reference page. It requires a documentation path or a full remotion.dev URL as input. The response provides the page content as Markdown, along with its title, headings, and related URLs.

### Use cases

- Fetch the API signature and usage instructions for a specific Remotion hook.
- Extract section headings from a documentation page to generate an outline or table of contents.
- Load documentation content into LLM contexts for answering Remotion-specific technical questions.
- Obtain the direct raw Markdown source URL for a given documentation topic.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/remotion/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "/docs/use-current-frame"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Remotion doc path (e.g. /docs/use-current-frame or docs/basics) or full remotion.dev URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content": "With this hook, you can retrieve the current frame of the video. Frames are 0-indexed, meaning the first frame is `0`, the last frame is the duration of the ...",
  "crumb": "API",
  "headings": [
    "Getting the absolute frame of the timeline"
  ],
  "path": "/docs/use-current-frame",
  "source_url": "https://www.remotion.dev/docs/use-current-frame.md",
  "title": "useCurrentFrame()",
  "url": "https://www.remotion.dev/docs/use-current-frame"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | The main text body of the documentation page, returned in Markdown format. |
| `crumb` | The parent category or section name in the documentation hierarchy, such as API. |
| `headings` | An array of top-level and sub-level heading strings found within the document. |
| `headings[]` | A heading string representing an individual section title on the page. |
| `path` | The normalized relative URL path of the documentation page. |
| `source_url` | The direct URL to the raw Markdown file on remotion.dev. |
| `title` | The main title of the documentation page. |
| `url` | The canonical web URL of the documentation page on remotion.dev. |

### Notes

- The `path` parameter accepts relative paths with or without a leading slash (for example, `/docs/use-current-frame` or `docs/basics`), as well as full `remotion.dev` URLs.
- Content prioritizes native Markdown source files, falling back to parsed HTML article content when Markdown is unavailable.
- You can discover available documentation paths using [remotion/list-docs](list-docs.md) or [remotion/get-llms-index](get-llms-index.md).
- Data comes from Remotion Developer Docs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/remotion/get-doc.json`](../../../catalog/models/remotion/get-doc.json) · Store page: https://www.sandbase.ai/model/remotion/get-doc
