# Krea AI Video & Image Studio Documentation Page API: pricing, parameters and code examples

`krea/get-doc` · data API · Krea AI Video & Image Studio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/krea-ai-video-image-studio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=krea%2Fget-doc#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading a specific Krea model API reference or user guide page by URL or docs path.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=krea%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=krea%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "krea/get-doc", "url": "https://www.krea.ai/docs/api-reference/video/muse-video-2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('krea/get-doc', {'url': 'https://www.krea.ai/docs/api-reference/video/muse-video-2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("krea/get-doc", {
  "url": "https://www.krea.ai/docs/api-reference/video/muse-video-2"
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
	result, err := c.Run(ctx, "krea/get-doc", sandbase.Params{
		"url": "https://www.krea.ai/docs/api-reference/video/muse-video-2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/krea/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full krea.ai/docs/ URL (with or without .md suffix).  |
| `path` | string |  | Docs path under /docs/ (e.g. 'api-reference/3d/hunyuan3d-31-pro').  |

## Details

This endpoint returns the content of a Krea documentation or model reference page parsed into structured Markdown. It extracts the document title, a short summary, major section headings, and the complete text body. Requests require either a full documentation URL or a relative path under the docs directory.

### Use cases

- Retrieving parameter specifications and usage examples for a specific Krea model.
- Injecting clean Markdown documentation into an LLM context or RAG system.
- Extracting page section outlines to build automated developer navigation tools.
- Inspecting model constraints and integration guides found via search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/krea/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.krea.ai/docs/api-reference/video/muse-video-2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Docs path under /docs/ (e.g. 'api-reference/3d/hunyuan3d-31-pro'). |
| `url` | string | No | Full krea.ai/docs/ URL (with or without .md suffix). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "> ## Documentation Index\n> Fetch the complete documentation index at: https://www.krea.ai/docs/llms.txt\n> Use this file to discover all available pages befor...",
  "headings": [
    "Pricing"
  ],
  "summary": "720p up to 30s with audio, references, and video edits.",
  "title": "Muse Video 2",
  "url": "https://www.krea.ai/docs/api-reference/video/muse-video-2.md"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the documentation or model reference page. |
| `summary` | A short summary or feature overview of the documented model or topic. |
| `headings[]` | A section heading extracted from the page content. |
| `body` | The complete page content formatted as Markdown text. |
| `url` | The canonical URL of the documentation page, ending with the .md file suffix. |

### Notes

- You can identify the document using either a full web address in `url` or a relative path under `/docs/` in `path`.
- Input URLs are accepted with or without the `.md` file extension.
- To find relevant document paths or URLs prior to fetching, use [krea/search-docs](search-docs.md).
- Data comes from Krea AI Video & Image Studio and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/krea/get-doc.json`](../../../catalog/models/krea/get-doc.json) · Store page: https://www.sandbase.ai/model/krea/get-doc
