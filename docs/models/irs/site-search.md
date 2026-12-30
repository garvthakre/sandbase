# IRS Site Search API: pricing, parameters and code examples

`irs/site-search` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fsite-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover which IRS page, FAQ fact sheet or PDF covers a topic before reading it with page_get.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fsite-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fsite-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/site-search", "query": "1040"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/site-search', {'query': '1040'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/site-search", {
  "query": "1040"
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
	result, err := c.Run(ctx, "irs/site-search", sandbase.Params{
		"query": "1040",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/site-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based; default 0.  |
| `query` | string | yes | Query.  |
| `cursor` | string |  | Continuation from a previous page; overrides `page`.  |
| `include_historical` | boolean |  | Default true (the site's default filters).  |

## Details

This API queries the IRS.gov site index and returns matching web pages, FAQs, and PDF documents along with their titles, URLs, text snippets, and topic labels. It requires a text query and accepts optional zero-based page offsets, continuation cursors, and a historical content filter. Use it to discover specific IRS resource URLs before retrieving their full contents.

### Use cases

- Find the official IRS guidance page or FAQ corresponding to a specific tax topic.
- Locate direct download links for IRS tax form instructions and PDF worksheets.
- Search active tax guidance while excluding archived historical content.
- Discover resource URLs to fetch as full text using [irs/page-get](page-get.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/site-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "1040"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Continuation from a previous page; overrides `page`. |
| `include_historical` | boolean | No | Default true (the site's default filters). |
| `page` | number | No | 0-based; default 0. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 1,
  "page": 0,
  "page_size": 10,
  "query": "1040",
  "results": [
    {
      "is_pdf": false,
      "labels": [
        "General Information"
      ],
      "lang": "en",
      "position": 1,
      "snippet": "Information about Form 1040, U.S. Individual Income Tax Return, including recent updates, related forms and instructions on how to file. Form 1040 is used by...",
      "title": "About Form 1040, U.S. Individual Income Tax Return",
      "url": "https://www.irs.gov/forms-pubs/about-form-1040"
    }
  ],
  "retrieved_at": "2026-12-28T06:58:08Z",
  "showing_from": 1,
  "showing_to": 10,
  "source_url": "https://www.irs.gov/site-index-search?search=1040&field_pup_historical_1=1&field_pup_historical=1&page=0",
  "total": 1057
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of matching search results found across the site index. |
| `page` | Zero-based index of the returned result page. |
| `page_size` | Number of results returned per page, standardly 10. |
| `results[].title` | Headline title of the indexed IRS web page or PDF publication. |
| `results[].url` | Direct URL to the web page or downloadable PDF on irs.gov. |
| `results[].is_pdf` | Boolean flag indicating whether the resource is a PDF file rather than an HTML page. |
| `results[].snippet` | Plain-text excerpt showing the query context within the matching document. |
| `results[].labels[]` | Topic, audience, or category tag assigned to the document by the IRS. |
| `results[].position` | One-based ranking position of the result relative to the current page. |

### Notes

- Pagination is zero-based and returns 10 items per page; supplying `cursor` overrides the `page` parameter.
- Archived and historical items are included by default; set `include_historical` to `false` to limit results to current guidance.
- URLs from `results[].url` can be passed directly to [irs/page-get](page-get.md) to parse the page content.
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/site-search.json`](../../../catalog/models/irs/site-search.json) · Store page: https://www.sandbase.ai/model/irs/site-search
