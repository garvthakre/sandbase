# Sanity Documentation List Doc Sections API: pricing, parameters and code examples

`sanity/list-doc-sections` · data API · Sanity Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sanity-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sanity%2Flist-doc-sections#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering available Sanity documentation sections (such as content-lake, http-reference, cli-reference, blueprints, apis-and-sdks) before searching a section.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sanity%2Flist-doc-sections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sanity%2Flist-doc-sections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sanity/list-doc-sections"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sanity/list-doc-sections', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sanity/list-doc-sections", {});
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
	result, err := c.Run(ctx, "sanity/list-doc-sections", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sanity/list-doc-sections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter matched against section title or slug (e.g. content-lake, http, cli).  |

## Details

This API returns a list of Sanity documentation sections, including their titles, slugs, page counts, and index URLs. It accepts an optional search query to filter the sections by title or slug. Use it to discover available documentation categories before performing topic-specific queries.

### Use cases

- Discovering section slugs like 'cli-reference' or 'content-lake' prior to searching documentation.
- Cataloging all documentation categories published in Sanity's LLM index.
- Evaluating page counts across different Sanity documentation categories to gauge section size.
- Filtering for sections related to specific keywords such as 'functions' or 'canvas'.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sanity/list-doc-sections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter matched against section title or slug (e.g. content-lake, http, cli). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "section_count": 32,
  "sections": [
    {
      "index_url": "https://www.sanity.io/docs/llms/blueprints.txt",
      "page_count": 32,
      "slug": "blueprints",
      "title": "Blueprints"
    }
  ],
  "source_url": "https://www.sanity.io/docs/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `section_count` | Total number of documentation sections returned in the response. |
| `sections` | Array of documentation section objects matching the request. |
| `sections[].index_url` | Full URL pointing to the raw text index file for the section. |
| `sections[].page_count` | Number of documentation pages available within this section. |
| `sections[].slug` | Unique URL-safe identifier for the documentation section. |
| `sections[].title` | Display title of the documentation section. |
| `source_url` | URL of the primary Sanity LLM documentation index file. |

### Notes

- The optional `query` parameter performs a case-insensitive substring match against both `title` and `slug`.
- When a query matches no sections, `sections` returns an empty array and `section_count` is 0.
- Use the values from `sections[].slug` with [sanity/search-section-docs](search-section-docs.md) to search within specific documentation categories.
- Data comes from Sanity Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sanity/list-doc-sections.json`](../../../catalog/models/sanity/list-doc-sections.json) · Store page: https://www.sandbase.ai/model/sanity/list-doc-sections
