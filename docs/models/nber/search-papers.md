# NBER Working Papers Search Papers API: pricing, parameters and code examples

`nber/search-papers` · data API · NBER Working Papers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nber-working-papers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nber%2Fsearch-papers#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding National Bureau of Economic Research working papers on economics, finance, or policy topics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nber%2Fsearch-papers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nber%2Fsearch-papers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nber/search-papers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nber/search-papers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nber/search-papers", {});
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
	result, err := c.Run(ctx, "nber/search-papers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nber/search-papers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `query` | string |  | Search query (e.g. inflation, trade, monetary policy).  |
| `sort_by` | string |  | Optional sort field (e.g. public_date).  |
| `per_page` | number |  | Results per page (default 20, max 100).  |
| `continuation` | string |  | Opaque pagination token from a previous response.  |

## Details

This API searches National Bureau of Economic Research (NBER) working papers by keyword and sort criteria. It accepts an optional search query string, sort parameters, and pagination options to filter through economics and policy research. Responses return a paginated list of papers with titles, abstracts, authors, and unique paper identifiers.

### Use cases

- Discover recent economic research papers covering topics like inflation, trade policy, or artificial intelligence.
- Monitor newly released weekly NBER working papers for academic or market research.
- Retrieve unique paper identifiers and URLs to feed downstream document fetching pipelines.
- Build a custom literature search tool filtered by specific economic authors and publication dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nber/search-papers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque pagination token from a previous response. |
| `page` | number | No | 1-based page number (default 1). |
| `per_page` | number | No | Results per page (default 20, max 100). |
| `query` | string | No | Search query (e.g. inflation, trade, monetary policy). |
| `sort_by` | string | No | Optional sort field (e.g. public_date). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "abstract": "Multinational enterprises (MNEs) can respond to tariffs in ways standard optimal-tariff theory ignores. We find that after the 20182019 tariffs, MNEs cut imp...",
      "authors": [
        "Agustin Gutierrez"
      ],
      "content_type": "working_paper",
      "display_date": "December 2026",
      "display_type": "Working Paper",
      "new_this_week": true,
      "nid": "1443310",
      "paper_id": "w36190",
      "title": "Multinational Production and Trade Policy",
      "url": "https://www.nber.org/papers/w36190"
    }
  ],
  "page": 1,
  "per_page": 20,
  "source_url": "https://www.nber.org/api/v1/working_page_search/contentType/working_paper/_/_/search?page=1&perPage=20",
  "total_results": 36687
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | A list of working paper records matching the search criteria. |
| `items[].paper_id` | The unique NBER working paper identifier, typically starting with 'w' followed by numbers. |
| `items[].title` | The full title of the working paper. |
| `items[].abstract` | A text summary of the paper's contents and findings. |
| `items[].authors[]` | The full name of an author credited on the paper. |
| `items[].display_date` | The publication date formatted as month and year (e.g., 'December 2026'). |
| `items[].new_this_week` | A boolean indicating whether the paper was published in the current week. |
| `items[].url` | The direct web URL to the paper's page on nber.org. |
| `page` | The current 1-based page number of the returned result set. |
| `total_results` | The total count of matching working papers across all pages. |

### Notes

- Pagination is controlled using the `page` parameter (1-based, default 1) and `per_page` (default 20, maximum 100), or by passing an opaque `continuation` token.
- Sorting can be specified via `sort_by` using fields like `public_date`.
- To retrieve full details or metadata for a specific paper found in the results, pass its `paper_id` to [nber/get-paper](get-paper.md).
- Data comes from NBER Working Papers and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nber/search-papers.json`](../../../catalog/models/nber/search-papers.json) · Store page: https://www.sandbase.ai/model/nber/search-papers
