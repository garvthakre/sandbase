# Vast.ai Documentation Page API: pricing, parameters and code examples

`vast/get-doc` · data API · Vast.ai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vast-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vast%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific Vast.ai guide, CLI reference, or REST API specification page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vast%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vast%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vast/get-doc", "path": "guides/get-started/quickstart"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vast/get-doc', {'path': 'guides/get-started/quickstart'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vast/get-doc", {
  "path": "guides/get-started/quickstart"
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
	result, err := c.Run(ctx, "vast/get-doc", sandbase.Params{
		"path": "guides/get-started/quickstart",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vast/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Relative documentation path (e.g. 'guides/get-started/quickstart', 'guides/instances/pricing').  |

## Details

This API retrieves the complete content of a Vast.ai documentation page formatted as clean Markdown. It requires a relative path string pointing to a specific guide, CLI command reference, or API specification page. The response provides the page title, canonical URLs, and the raw Markdown body.

### Use cases

- Load complete Vast.ai guides into an AI context window to provide technical documentation to an LLM assistant.
- Fetch CLI reference manuals programmatically to render documentation inside developer tools or terminal helpers.
- Extract specific billing or instance setup instructions for internal company knowledge bases.
- Synchronize and archive technical documentation pages locally using their relative paths.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vast/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "guides/get-started/quickstart"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Relative documentation path (e.g. 'guides/get-started/quickstart', 'guides/instances/pricing'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": null,
  "markdown": "---\nagent:\n  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling indiv...",
  "path": "guides/get-started/quickstart",
  "source_url": "https://docs.vast.ai/guides/get-started/quickstart.md",
  "title": "Sign up and rent your first GPU",
  "url": "https://docs.vast.ai/guides/get-started/quickstart"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main heading or title of the documentation page. |
| `path` | The relative documentation path that was requested. |
| `description` | A short summary of the documentation page, or null if no summary metadata exists. |
| `markdown` | The full text content of the page formatted as Markdown, including any frontmatter. |
| `url` | The standard HTTPS URL for viewing the rendered page in a browser. |
| `source_url` | The direct HTTPS URL to the raw Markdown file on the documentation host. |

### Notes

- Supply the path without leading slashes or file extensions, such as 'guides/get-started/quickstart'.
- To locate the correct relative path for a topic before fetching, query [vast/search-docs](search-docs.md).
- The description property will return null if the page does not declare description metadata in its frontmatter.
- Data comes from Vast.ai and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vast/get-doc.json`](../../../catalog/models/vast/get-doc.json) · Store page: https://www.sandbase.ai/model/vast/get-doc
