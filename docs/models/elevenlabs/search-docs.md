# ElevenLabs Documentation Search API: pricing, parameters and code examples

`elevenlabs/search-docs` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search ElevenLabs developer documentation, guides, and API endpoints by keyword query. Filter by section to retrieve relevant page titles, paths, and URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/search-docs", "query": "create speech"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/search-docs', {'query': 'create speech'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/search-docs", {
  "query": "create speech"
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
	result, err := c.Run(ctx, "elevenlabs/search-docs", sandbase.Params{
		"query": "create speech",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results to return (default 10).  |
| `query` | string | yes | Keywords, e.g. `make speech` or `voice cloning`.  |
| `section` | string |  | `docs` for guides and product pages, `api` for API reference endpoints.  |

## Details

The ElevenLabs Search Docs API searches official developer documentation, guides, product pages, and API reference endpoints by keyword. It accepts search terms, an optional section filter, and a result limit. It returns matching documentation entries ranked by relevance with page titles, paths, direct URLs, and Markdown endpoints.

### Use cases

- Find the specific API reference endpoint path for text-to-speech conversion or voice cloning.
- Locate guides and setup documentation before fetching full content via [elevenlabs/get-page](get-page.md).
- Discover documentation Markdown URLs to ingest raw technical text into automated workflows or LLM context.
- Filter technical queries strictly by guides or API reference sections to isolate relevant developer docs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "create speech"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Results to return (default 10). |
| `query` | string | Yes | Keywords, e.g. `make speech` or `voice cloning`. |
| `section` | string | No | `docs` for guides and product pages, `api` for API reference endpoints. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "observed_at_ms": 1798475165886,
  "query": "create speech",
  "results": [
    {
      "breadcrumb": [
        "API reference"
      ],
      "description": "Text to Speech",
      "markdown_url": "https://elevenlabs.io/docs/api-reference/text-to-speech/convert.md",
      "matched_terms": 2,
      "path": "api-reference/text-to-speech/convert",
      "rank": 1,
      "score": 38,
      "section": "api",
      "title": "Create speech",
      "url": "https://elevenlabs.io/docs/api-reference/text-to-speech/convert"
    }
  ],
  "section": null,
  "source_url": "https://elevenlabs.io/docs/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of search result items returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the search was executed. |
| `query` | The keyword string used to search the documentation index. |
| `results[].title` | The title of the matched documentation page or API endpoint. |
| `results[].path` | The relative URL path of the documentation page. |
| `results[].markdown_url` | Direct HTTPS URL pointing to the raw Markdown version of the page. |
| `results[].url` | Full HTTPS URL to view the documentation page on the ElevenLabs website. |
| `results[].breadcrumb` | Array of navigation category strings showing the page hierarchy. |
| `results[].score` | Numeric relevance score calculated from query term matches in page metadata. |
| `results[].section` | The documentation section type of the result, such as 'api' or 'docs'. |

### Notes

- Use the `section` parameter to restrict results to `api` (API reference endpoints) or `docs` (guides and product pages).
- The `limit` parameter controls the number of returned entries, defaulting to 10 if omitted.
- Use the returned `path` to retrieve complete endpoint details using [elevenlabs/get-api-endpoint](get-api-endpoint.md) or full pages using [elevenlabs/get-page](get-page.md).
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/search-docs.json`](../../../catalog/models/elevenlabs/search-docs.json) · Store page: https://www.sandbase.ai/model/elevenlabs/search-docs
