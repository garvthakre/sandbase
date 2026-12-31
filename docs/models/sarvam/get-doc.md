# Sarvam AI Documentation Page API: pricing, parameters and code examples

`sarvam/get-doc` · data API · Sarvam AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sarvam-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sarvam%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific Sarvam AI guide, model spec, or API reference page by slug or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sarvam%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sarvam%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sarvam/get-doc", "path": "api/getting-started/quickstart"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sarvam/get-doc', {'path': 'api/getting-started/quickstart'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sarvam/get-doc", {
  "path": "api/getting-started/quickstart"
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
	result, err := c.Run(ctx, "sarvam/get-doc", sandbase.Params{
		"path": "api/getting-started/quickstart",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sarvam/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Documentation slug (e.g. 'api/getting-started/quickstart') or full docs.sarvam.ai URL.  |

## Details

The Sarvam AI Get Doc API retrieves documentation pages from docs.sarvam.ai formatted as plain markdown along with structured metadata. It requires a single documentation path slug or complete URL in the request payload. The response provides the page title, a brief summary, an array of section headings, and the raw markdown body.

### Use cases

- Load Sarvam AI integration guides and tutorials directly into an AI assistant context.
- Display formatted developer guides and code samples within a local documentation viewer.
- Index section titles and summaries to build an internal knowledge base navigation tree.
- Fetch technical specifications and requirements for specific Sarvam AI models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sarvam/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "api/getting-started/quickstart"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Documentation slug (e.g. 'api/getting-started/quickstart') or full docs.sarvam.ai URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "headings": [
    "Setup"
  ],
  "markdown": "# Developer quickstart\n\n> Learn how to make your first API request with Sarvam AI in under 5 minutes. Complete guide with code examples for chat completion, ...",
  "slug": "api/getting-started/quickstart",
  "source_url": "https://docs.sarvam.ai/api/getting-started/quickstart.md",
  "summary": "Learn how to make your first API request with Sarvam AI in under 5 minutes. Complete guide with code examples for chat completion, speech-to-text, and transl...",
  "title": "Developer quickstart"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main heading or display title of the documentation page. |
| `summary` | A short text summary describing the contents of the page. |
| `slug` | The relative path identifier for the documentation resource. |
| `source_url` | The direct URL to the source markdown file on docs.sarvam.ai. |
| `headings[]` | A list of section headings found throughout the documentation page. |
| `markdown` | The complete page content formatted as a raw markdown string. |

### Notes

- The `path` parameter accepts both relative slugs like `api/getting-started/quickstart` and full `docs.sarvam.ai` URLs.
- To find valid documentation slugs, search available pages using the [sarvam/search-docs](search-docs.md) API.
- The `source_url` field points directly to the underlying `.md` file hosted on the documentation domain.
- Data comes from Sarvam AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sarvam/get-doc.json`](../../../catalog/models/sarvam/get-doc.json) · Store page: https://www.sandbase.ai/model/sarvam/get-doc
