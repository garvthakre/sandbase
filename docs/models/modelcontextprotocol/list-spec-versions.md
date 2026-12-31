# Model Context Protocol Docs Specification Versions API: pricing, parameters and code examples

`modelcontextprotocol/list-spec-versions` · data API · Model Context Protocol Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/model-context-protocol-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=modelcontextprotocol%2Flist-spec-versions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List all Model Context Protocol specification releases and drafts with Markdown URLs and page counts. No query parameters or request body are required.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=modelcontextprotocol%2Flist-spec-versions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=modelcontextprotocol%2Flist-spec-versions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "modelcontextprotocol/list-spec-versions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('modelcontextprotocol/list-spec-versions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("modelcontextprotocol/list-spec-versions", {});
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
	result, err := c.Run(ctx, "modelcontextprotocol/list-spec-versions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/modelcontextprotocol/list-spec-versions` with the body above minus `model`.

## Details

This endpoint returns a list of all published Model Context Protocol specification releases and drafts alongside their direct Markdown URLs and page counts. It requires no input parameters or request body.

### Use cases

- Discovering all available release dates and draft versions of the Model Context Protocol specification.
- Retrieving the root Markdown file URL for a designated specification release.
- Comparing page counts across specification revisions to assess documentation scope changes.
- Automating documentation crawlers to index new version releases as they are published.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/modelcontextprotocol/list-spec-versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "returned": 6,
  "url": "https://modelcontextprotocol.io/llms.txt",
  "versions": [
    {
      "page_count": 31,
      "url": "https://modelcontextprotocol.io/specification/2026-07-28.md",
      "version": "2026-07-28"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `returned` | Total number of specification versions returned in the response array. |
| `url` | The index URL from which the specification version metadata was retrieved. |
| `versions` | List of specification versions available for the protocol. |
| `versions[].version` | Version identifier or release date string, such as a date format (YYYY-MM-DD) or draft designation. |
| `versions[].url` | Direct HTTP URL pointing to the root Markdown document for this specification version. |
| `versions[].page_count` | Total count of documentation pages included within this specification version. |

### Notes

- The endpoint takes an empty JSON object `{}` as input and accepts no additional parameters.
- All available specification versions are returned in a single array without pagination.
- To read the content of individual documentation pages found within a specification, use [modelcontextprotocol/get-doc](get-doc.md) or list available documents using [modelcontextprotocol/list-docs](list-docs.md).
- Data comes from Model Context Protocol Docs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/modelcontextprotocol/list-spec-versions.json`](../../../catalog/models/modelcontextprotocol/list-spec-versions.json) · Store page: https://www.sandbase.ai/model/modelcontextprotocol/list-spec-versions
