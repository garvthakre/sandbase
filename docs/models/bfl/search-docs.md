# Black Forest Labs Documentation Search API: pricing, parameters and code examples

`bfl/search-docs` · data API · Black Forest Labs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/black-forest-labs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bfl%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding FLUX API documentation pages for image generation, video, editing, finetuning, billing, or SDK guides.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bfl%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bfl%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bfl/search-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bfl/search-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bfl/search-docs", {});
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
	result, err := c.Run(ctx, "bfl/search-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bfl/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of documentation pages to return (default 20).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title, path, and description.  |

## Details

This API searches Black Forest Labs documentation and returns a list of matching documentation pages. It accepts an optional keyword query to filter topics and an optional limit parameter to control the result count.

### Use cases

- Locating documentation for FLUX image and video generation endpoints.
- Finding integration instructions for official SDKs and MCP connectors.
- Discovering documentation paths before retrieving full page content with bfl/get-doc.
- Searching for model finetuning guides and API request specifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bfl/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of documentation pages to return (default 20). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title, path, and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "FLUX models generate and edit images and video, render synchronized audio, and drive robotics. State-of-the-art quality and creative control, through one API.",
      "path": "quick_start/introduction",
      "title": "The frontier of visual intelligence",
      "url": "https://docs.bfl.ai/quick_start/introduction"
    }
  ],
  "query": null,
  "returned": 20,
  "total_matched": 128,
  "url": "https://docs.bfl.ai/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of documentation entries matching the search criteria. |
| `items[].title` | The title of the documentation page. |
| `items[].path` | Relative path identifier for the documentation page. |
| `items[].url` | Complete web URL to access the documentation page directly. |
| `items[].description` | A short summary of the page contents. |
| `query` | The search string applied to filter results, or null if no query was sent. |
| `returned` | The integer count of documentation entries returned in this response. |
| `total_matched` | The total number of documentation entries that matched the query criteria. |
| `url` | The source URL of the documentation index file. |

### Notes

- The query parameter performs a case-insensitive match against title, path, and description fields.
- The response returns up to 20 entries by default unless overridden by the limit parameter.
- You can retrieve the full text of any found documentation page using [bfl/get-doc](get-doc.md).
- Data comes from Black Forest Labs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bfl/search-docs.json`](../../../catalog/models/bfl/search-docs.json) · Store page: https://www.sandbase.ai/model/bfl/search-docs
