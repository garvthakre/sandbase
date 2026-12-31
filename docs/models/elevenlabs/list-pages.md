# ElevenLabs Documentation Pages API: pricing, parameters and code examples

`elevenlabs/list-pages` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Flist-pages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List ElevenLabs developer documentation pages and API reference links. Filter entries by keyword query and section with limit and offset pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Flist-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Flist-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/list-pages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/list-pages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/list-pages", {});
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
	result, err := c.Run(ctx, "elevenlabs/list-pages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/list-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Substring matched against title, path, breadcrumb and description.  |
| `limit` | number |  | Pages per call (default 100).  |
| `offset` | number |  | Start offset; use `next_offset` to continue.  |
| `section` | string |  | `docs` for guides and product pages, `api` for API reference endpoints.  |

## Details

This API retrieves an index of ElevenLabs developer documentation pages and API reference endpoints parsed from the official llms.txt index. It accepts optional parameters to filter by document section, search by text substring, and paginate through entries using standard limits and offsets.

### Use cases

- Enumerate all API reference pages to discover available endpoints across categories like Voices or Models.
- Locate direct Markdown URLs for documentation pages to ingest guide content into automated workflows.
- Filter documentation pages by keyword to pinpoint specific guides or tutorials.
- Build navigation trees or menus mapped to the official ElevenLabs documentation structure.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/list-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Pages per call (default 100). |
| `offset` | number | No | Start offset; use `next_offset` to continue. |
| `q` | string | No | Substring matched against title, path, breadcrumb and description. |
| `section` | string | No | `docs` for guides and product pages, `api` for API reference endpoints. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "limit": 100,
  "next_offset": 100,
  "observed_at_ms": 1798475165736,
  "offset": 0,
  "pages": [
    {
      "breadcrumb": [],
      "description": "What ElevenLabs offers and where to start",
      "markdown_url": "https://elevenlabs.io/docs/overview/intro.md",
      "path": "overview/intro",
      "section": "docs",
      "title": "Introduction",
      "url": "https://elevenlabs.io/docs/overview/intro"
    }
  ],
  "q": null,
  "section": null,
  "source_url": "https://elevenlabs.io/docs/llms.txt",
  "total": 1613
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of documentation page items returned in the current response batch. |
| `limit` | The maximum number of pages requested per response call. |
| `next_offset` | The offset value to provide in the subsequent request to fetch the next page of results. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the source index was fetched. |
| `offset` | The starting index position of the current page batch. |
| `pages[].description` | A short summary of the documentation page contents. |
| `pages[].markdown_url` | The direct URL to the raw Markdown version of the page. |
| `pages[].path` | The relative URL path of the document within the documentation hierarchy. |
| `pages[].section` | The section category of the page, either 'docs' for guides or 'api' for API endpoints. |
| `pages[].title` | The title of the documentation page. |

### Notes

- Pagination uses `limit` (defaulting to 100) and `offset`; supply the returned `next_offset` value into `offset` to fetch subsequent batches.
- The `section` parameter restricts results to either `docs` for instructional guides or `api` for API reference endpoints.
- The `q` parameter performs a case-insensitive substring match across document titles, paths, breadcrumbs, and descriptions.
- To retrieve full page content using the `path` values found here, use [elevenlabs/get-page](get-page.md) or query [elevenlabs/search-docs](search-docs.md).
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/list-pages.json`](../../../catalog/models/elevenlabs/list-pages.json) · Store page: https://www.sandbase.ai/model/elevenlabs/list-pages
