# NHS Search Sitemap API: pricing, parameters and code examples

`nhs-uk/search-sitemap` · data API · NHS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhs-uk%2Fsearch-sitemap#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To find NHS sub-pages across conditions, medicines, symptoms, tests-and-treatments, or nhs-services.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhs-uk%2Fsearch-sitemap#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhs-uk%2Fsearch-sitemap#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhs-uk/search-sitemap"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhs-uk/search-sitemap', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhs-uk/search-sitemap", {});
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
	result, err := c.Run(ctx, "nhs-uk/search-sitemap", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhs-uk/search-sitemap` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20).  |
| `query` | string |  | Optional keyword filter.  |
| `section` | string |  | Section: 'all' (default), 'conditions', 'medicines', 'symptoms', 'tests-and-treatments', or 'nhs-services'.  |

## Details

This API searches and returns indexed NHS clinical content pages sorted newest-first by modification date. It accepts optional filter parameters for search keywords, content sections, and the maximum number of records to return.

### Use cases

- Locating recently modified NHS clinical guidance and condition sub-pages.
- Searching for NHS service pages or treatment instructions by keyword.
- Finding specific medicine or symptom URLs to fetch full content with [nhs-uk/get-page](get-page.md).
- Auditing newly published or updated health advice across NHS CMS sections.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhs-uk/search-sitemap" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 20). |
| `query` | string | No | Optional keyword filter. |
| `section` | string | No | Section: 'all' (default), 'conditions', 'medicines', 'symptoms', 'tests-and-treatments', or 'nhs-services'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "lastmod": "2026-12-23T16:08:42Z",
      "section": "conditions",
      "slug": "flat-head-syndrome-plagiocephaly-brachycephaly",
      "title": "Flat Head Syndrome Plagiocephaly Brachycephaly",
      "url": "https://www.nhs.uk/conditions/flat-head-syndrome-plagiocephaly-brachycephaly/"
    }
  ],
  "query": "",
  "section": "all",
  "total_matched": 3226
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of items returned in the current response. |
| `total_matched` | The total number of sitemap entries matching the query and section filters. |
| `section` | The section filter applied to the search, defaulting to 'all'. |
| `query` | The search keyword string applied to filter results. |
| `items[]` | List of matching NHS clinical content pages. |
| `items[].lastmod` | ISO 8601 UTC timestamp indicating when the page was last modified. |
| `items[].section` | The specific NHS site section the page belongs to, such as conditions or contraception. |
| `items[].slug` | The URL slug identifier for the page. |
| `items[].title` | The title of the NHS page. |
| `items[].url` | The absolute URL pointing to the live NHS web page. |

### Notes

- Results default to 20 items per request and can be customized using the `limit` parameter.
- The `section` filter accepts 'all', 'conditions', 'medicines', 'symptoms', 'tests-and-treatments', or 'nhs-services'.
- Results are automatically sorted newest-first according to the `lastmod` timestamp.
- Retrieved page URLs can be passed directly to [nhs-uk/get-page](get-page.md) to access raw page contents.
- Data comes from NHS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhs-uk/search-sitemap.json`](../../../catalog/models/nhs-uk/search-sitemap.json) · Store page: https://www.sandbase.ai/model/nhs-uk/search-sitemap
