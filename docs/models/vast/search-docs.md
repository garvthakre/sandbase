# Vast.ai Documentation Search API: pricing, parameters and code examples

`vast/search-docs` · data API · Vast.ai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vast-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vast%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Vast.ai CLI, REST API, serverless, template, SSH, and pricing documentation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vast%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vast%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vast/search-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vast/search-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vast/search-docs", {});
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
	result, err := c.Run(ctx, "vast/search-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vast/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of results to return (default 20, max 100).  |
| `query` | string |  | Optional search keywords.  |
| `section` | string |  | Optional path/section filter (e.g. 'guides', 'api-reference', 'cli', 'serverless').  |

## Details

The Vast.ai Search Docs API searches official Vast.ai documentation pages across guides, CLI manuals, API references, and serverless tutorials. It accepts optional search keywords, an optional section filter, and a result limit. It returns matching documentation entries with page titles, paths, direct links, and Markdown sources.

### Use cases

- Locate command syntax and setup instructions for the Vast.ai CLI.
- Find REST API endpoint definitions and authentication requirements.
- Look up configuration guides for serverless endpoints and container templates.
- Search SSH connection and GPU instance troubleshooting steps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vast/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of results to return (default 20, max 100). |
| `query` | string | No | Optional search keywords. |
| `section` | string | No | Optional path/section filter (e.g. 'guides', 'api-reference', 'cli', 'serverless'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": null,
      "markdown_url": "https://docs.vast.ai/guides/get-started/index.md",
      "path": "guides/get-started/index",
      "section": "guides",
      "title": "Welcome",
      "url": "https://docs.vast.ai/guides/get-started/index"
    }
  ],
  "query": null,
  "section": null,
  "source_url": "https://docs.vast.ai/llms.txt",
  "total_matches": 554
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of documentation pages matching the search criteria. |
| `items[].title` | The title of the documentation page. |
| `items[].description` | A brief summary of the page contents, or null if no summary is provided. |
| `items[].path` | The relative URL path of the page within docs.vast.ai. |
| `items[].section` | The documentation section the page belongs to, such as 'guides' or 'cli'. |
| `items[].url` | The full HTTPS URL to the documentation page. |
| `items[].markdown_url` | The full HTTPS URL to the raw Markdown source of the page. |
| `total_matches` | The total count of documentation entries that match the query and section filters. |
| `source_url` | The URL of the documentation index used to serve the results. |

### Notes

- The 'limit' parameter defaults to 20 and accepts a maximum value of 100 results per request.
- Sections can be filtered using top-level directory names such as 'guides', 'api-reference', 'cli', or 'serverless'.
- To retrieve the full text of a specific page returned by this endpoint, pass the page path to [vast/get-doc](get-doc.md).
- Data comes from Vast.ai and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vast/search-docs.json`](../../../catalog/models/vast/search-docs.json) · Store page: https://www.sandbase.ai/model/vast/search-docs
