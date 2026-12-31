# Sarvam AI Documentation Search API: pricing, parameters and code examples

`sarvam/search-docs` · data API · Sarvam AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sarvam-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sarvam%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Sarvam AI speech-to-text, text-to-speech, translation, Document AI, Voice Agents, or Token Factory doc pages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sarvam%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sarvam%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sarvam/search-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sarvam/search-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sarvam/search-docs", {});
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
	result, err := c.Run(ctx, "sarvam/search-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sarvam/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of pages to return (default 50, max 200).  |
| `query` | string |  | Optional keyword filter matching documentation slug.  |
| `section` | string |  | Optional top-level section filter (e.g. 'api', 'api-reference', 'voice-agents').  |

## Details

This API searches Sarvam AI developer documentation extracted from the official sitemap. It accepts optional keyword, section, and limit parameters to filter documentation pages, returning page URLs, raw markdown links, and path slugs.

### Use cases

- Locating documentation pages for speech-to-text, text-to-speech, or translation endpoints.
- Listing all documentation pages categorized under a specific section like 'api' or 'voice-agents'.
- Retrieving raw markdown URLs to ingest documentation into LLM contexts or internal knowledge bases.
- Discovering URL slugs to fetch full document contents using [sarvam/get-doc](get-doc.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sarvam/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of pages to return (default 50, max 200). |
| `query` | string | No | Optional keyword filter matching documentation slug. |
| `section` | string | No | Optional top-level section filter (e.g. 'api', 'api-reference', 'voice-agents'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "md_url": "https://docs.sarvam.ai/api/getting-started/welcome.md",
      "section": "api",
      "slug": "api/getting-started/welcome",
      "url": "https://docs.sarvam.ai/api/getting-started/welcome"
    }
  ],
  "query": null,
  "section": null,
  "source_url": "https://docs.sarvam.ai/sitemap.xml",
  "total_matches": 744
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of documentation page entries matching the search criteria. |
| `items[].md_url` | Direct URL to the raw Markdown version of the documentation page. |
| `items[].section` | Top-level documentation category or section name, such as 'api'. |
| `items[].slug` | Relative path identifier representing the page location. |
| `items[].url` | Canonical web URL of the rendered documentation page. |
| `query` | The keyword string used to filter the documentation slugs, or null if omitted. |
| `section` | The section filter applied to the request, or null if omitted. |
| `source_url` | The URL of the sitemap XML file used to discover the documentation pages. |
| `total_matches` | Total count of documentation pages matching the query filters. |

### Notes

- The 'limit' parameter defaults to 50 items and supports a maximum of 200 items per request.
- The 'query' parameter performs matching directly against the documentation path slug.
- Once you retrieve a page slug or URL, use [sarvam/get-doc](get-doc.md) to fetch the full document content.
- Data comes from Sarvam AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sarvam/search-docs.json`](../../../catalog/models/sarvam/search-docs.json) · Store page: https://www.sandbase.ai/model/sarvam/search-docs
