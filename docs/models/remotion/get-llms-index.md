# Remotion Developer Docs Get LLMs Index API: pricing, parameters and code examples

`remotion/get-llms-index` · data API · Remotion Developer Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/remotion-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=remotion%2Fget-llms-index#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Getting a high-signal curated table of contents of core Remotion guides and API entry points.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=remotion%2Fget-llms-index#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=remotion%2Fget-llms-index#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "remotion/get-llms-index"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('remotion/get-llms-index', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("remotion/get-llms-index", {});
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
	result, err := c.Run(ctx, "remotion/get-llms-index", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/remotion/get-llms-index` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum entries to return (default 50, max 200).  |
| `query` | string |  | Optional case-insensitive filter on title, section, or path.  |
| `section` | string |  | Optional case-insensitive substring filter on guide section heading.  |

## Details

This API retrieves a curated index of Remotion documentation topics structured by guide sections from remotion.dev/llms.txt. It accepts optional filter parameters for section names, general search keywords, and result count limits.

### Use cases

- Building an interactive table of contents for Remotion documentation in developer tooling.
- Locating markdown source URLs for specific Remotion guide sections before fetching their full text.
- Filtering available documentation topics by category, such as setup or rendering guides.
- Feeding structured documentation navigation into an LLM context pipeline.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/remotion/get-llms-index" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum entries to return (default 50, max 200). |
| `query` | string | No | Optional case-insensitive filter on title, section, or path. |
| `section` | string | No | Optional case-insensitive substring filter on guide section heading. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "path": "/docs/index",
      "section": "Getting started",
      "title": "Creating a new project",
      "url": "https://www.remotion.dev/docs/index.md"
    }
  ],
  "returned": 48,
  "sections": [
    "Getting started"
  ],
  "total": 48,
  "url": "https://www.remotion.dev/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | An array of indexed documentation topics matching the request criteria. |
| `items[].path` | The relative web URL path for the documentation page, such as '/docs/index'. |
| `items[].section` | The title of the guide section or category that contains this topic. |
| `items[].title` | The human-readable title of the documentation article. |
| `items[].url` | The direct HTTPS link to the markdown version of the documentation page. |
| `returned` | The number of topic entries included in the current response. |
| `sections[]` | A list of unique section headings available across the index. |
| `total` | The total number of topic entries found that match the query. |
| `url` | The source HTTPS URL of the llms.txt index file. |

### Notes

- The 'limit' parameter defaults to 50 items and accepts a maximum value of 200.
- The 'query' and 'section' parameters perform case-insensitive substring matching against titles, paths, and section headings.
- Use the paths found in 'items[].path' to fetch complete article content via [remotion/get-doc](get-doc.md).
- Data comes from Remotion Developer Docs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/remotion/get-llms-index.json`](../../../catalog/models/remotion/get-llms-index.json) · Store page: https://www.sandbase.ai/model/remotion/get-llms-index
