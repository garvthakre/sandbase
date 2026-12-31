# Cartesia Documentation Search API: pricing, parameters and code examples

`cartesia/search-docs` · data API · Cartesia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cartesia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cartesia%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Cartesia TTS, STT, Managed Agents, SDK, or integration documentation pages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cartesia%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cartesia%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cartesia/search-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cartesia/search-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cartesia/search-docs", {});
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
	result, err := c.Run(ctx, "cartesia/search-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cartesia/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of doc pages to return (default 50, max 150).  |
| `query` | string |  | Optional keyword filter matching title, slug, section, or description.  |
| `section` | string |  | Optional section heading filter (e.g. 'Sonic', 'Agents', 'Speech-to-Text').  |

## Details

The Cartesia Search Docs API searches Cartesia developer documentation index files and returns matching documentation entries. It accepts optional filters for text keywords, documentation section headings, and result limits.

### Use cases

- Find relevant quickstarts and guides for streaming real-time text-to-speech audio.
- Look up API references and documentation paths for Cartesia speech-to-text models.
- Filter documentation entries specifically categorized under agent and SDK integration sections.
- Locate document slugs and markdown URLs to fetch full content using the [cartesia/get-doc](get-doc.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cartesia/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of doc pages to return (default 50, max 150). |
| `query` | string | No | Optional keyword filter matching title, slug, section, or description. |
| `section` | string | No | Optional section heading filter (e.g. 'Sonic', 'Agents', 'Speech-to-Text'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "2026-08-14, 2026-03-01, 2024-11-13, 2024-06-10.",
      "section": null,
      "slug": "_llms/en/api.txt",
      "title": "API (232 pages)",
      "url": "https://docs.cartesia.ai/_llms/en/api.txt"
    }
  ],
  "query": null,
  "section": null,
  "source_url": "https://docs.cartesia.ai/llms.txt",
  "total_matches": 240
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | An array of documentation page records matching the query parameters. |
| `items[].title` | The title of the documentation page or index group. |
| `items[].slug` | The relative path or identifier for the documentation article. |
| `items[].section` | The parent section name grouping the document, or null if unassigned. |
| `items[].description` | A brief summary or excerpt describing the page content. |
| `items[].url` | The direct URL to the documentation markdown file or text index. |
| `query` | The keyword string applied to filter title, slug, section, or description, echoing null if not provided. |
| `section` | The section name filter applied to the search, echoing null if unset. |
| `source_url` | The URL of the llms.txt index file from which the results are parsed. |
| `total_matches` | The total integer count of documentation entries matching the search criteria. |

### Notes

- The limit parameter controls the number of returned items, defaulting to 50 with a maximum of 150.
- The query parameter performs a general text match across the document title, slug, section heading, and description.
- Use the returned slug or markdown URL with [cartesia/get-doc](get-doc.md) to retrieve the complete text of an individual page.
- Data comes from Cartesia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cartesia/search-docs.json`](../../../catalog/models/cartesia/search-docs.json) · Store page: https://www.sandbase.ai/model/cartesia/search-docs
