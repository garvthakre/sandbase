# Hermes Agent Docs Page Index API: pricing, parameters and code examples

`nousresearch/list-pages` · data API · Hermes Agent Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hermes-agent-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nousresearch%2Flist-pages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To browse what the Hermes Agent docs cover, or to find a page path for get_page when you know roughly what it is called.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Flist-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Flist-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nousresearch/list-pages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nousresearch/list-pages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nousresearch/list-pages", {});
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
	result, err := c.Run(ctx, "nousresearch/list-pages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nousresearch/list-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text to match in title, path or description.  |
| `url` | string |  | Optionally https://hermes-agent.nousresearch.com/docs/llms.txt or /docs/llms-full.txt as pasted; it selects nothing extra. Pattern: ^https?://.  |
| `group` | string |  | Case-insensitive part of a navigation group name, e.g. `Core Features` or `Reference`.  |
| `limit` | number |  | Pages per call, 1-500. Defaults to 100.  |
| `offset` | number |  | Skip this many matching pages (use `next_offset`).  |

## Details

This API lists all documentation pages indexed for Hermes Agent, providing metadata such as titles, relative paths, URLs, navigation groups, and short summaries. Requests require no parameters by default, but can optionally filter results by text query or navigation group. It is typically used to discover available topics or look up a specific page path.

### Use cases

- Locate specific page paths to feed into downstream content retrieval endpoints like get_page.
- Filter documentation topics by navigation section such as 'Getting Started' or 'Core Features'.
- Search documentation titles and summaries using keyword matches to find relevant guides.
- Map the full site hierarchy and inventory of available documentation pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nousresearch/list-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Case-insensitive part of a navigation group name, e.g. `Core Features` or `Reference`. |
| `limit` | number | No | Pages per call, 1-500. Defaults to 100. |
| `offset` | number | No | Skip this many matching pages (use `next_offset`). |
| `q` | string | No | Case-insensitive text to match in title, path or description. |
| `url` | string | No | Optionally https://hermes-agent.nousresearch.com/docs/llms.txt or /docs/llms-full.txt as pasted; it selects nothing extra. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "next_offset": 100,
  "observed_at_ms": 1798475090541,
  "pages": [
    {
      "description": "Install Hermes Agent with desktop bundles, source installers, Docker, Nix, or the Termux APT package",
      "group": "Getting Started",
      "path": "getting-started/installation",
      "title": "Installation",
      "url": "https://hermesagent.com/docs/getting-started/installation"
    }
  ],
  "query": {
    "group": null,
    "limit": 100,
    "offset": 0,
    "q": null
  },
  "source_url": "https://hermesagent.com/docs/llms.txt",
  "total_count": 277
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of documentation pages returned in the current response. |
| `next_offset` | The offset value to supply in subsequent requests to retrieve the next page of results. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the documentation index was recorded. |
| `pages[].title` | The display title of the documentation page. |
| `pages[].path` | The relative site path for the documentation page, excluding leading slashes. |
| `pages[].url` | The complete web address for viewing the documentation page. |
| `pages[].group` | The navigation category or section that the page belongs to. |
| `pages[].description` | A brief, one-line summary of the content covered on the page. |
| `total_count` | The total number of documentation pages available matching the specified filters. |

### Notes

- Pagination is controlled with `limit` (integer from 1 to 500, defaulting to 100) and `offset`; use `next_offset` to fetch subsequent pages.
- The `q` parameter performs a case-insensitive substring match across `title`, `path`, and `description`, while `group` filters by section name.
- After finding a target `path`, use [nousresearch/get-page](get-page.md) to retrieve the full text content of that specific document.
- Data comes from Hermes Agent Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nousresearch/list-pages.json`](../../../catalog/models/nousresearch/list-pages.json) · Store page: https://www.sandbase.ai/model/nousresearch/list-pages
