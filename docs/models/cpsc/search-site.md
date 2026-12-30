# U.S. CPSC (cpsc.gov) Search Site API: pricing, parameters and code examples

`cpsc/search-site` · data API · U.S. CPSC (cpsc.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-cpsc-cpsc-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cpsc%2Fsearch-site#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full-text search across recall notices and other cpsc.gov content when the recall listing filters are not enough.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Fsearch-site#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Fsearch-site#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cpsc/search-site", "query": "heater"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cpsc/search-site', {'query': 'heater'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cpsc/search-site", {
  "query": "heater"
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
	result, err := c.Run(ctx, "cpsc/search-site", sandbase.Params{
		"query": "heater",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cpsc/search-site` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Query.  |
| `scope` | string |  | Scope.  |

## Details

This API performs full-text site searches across U.S. Consumer Product Safety Commission (cpsc.gov) content, returning matching titles, snippets, publication dates, and page links. It accepts a required search query alongside optional parameters to target specific content scopes like recalls or paginate through results.

### Use cases

- Searching cpsc.gov for product hazard notices when standard category filters are insufficient.
- Retrieving full-text search hits across safety education materials and Commission briefing packages.
- Monitoring recall notices published in non-English languages such as Spanish translations.
- Finding official CPSC news releases and Commission records matching specific product keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cpsc/search-site" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "heater"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `query` | string | Yes | Query. |
| `scope` | string | No | Scope. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "last_page": 25,
  "next_page": 1,
  "observed_at_ms": 1798441378602,
  "page": 0,
  "query": "heater",
  "results": [
    {
      "date": "2026-09-17",
      "image_url": "https://www.cpsc.gov/s3fs-public/LocationofNamePlate.png?VersionId=yobj_uuD_8dkCQdpGlJF2Z5Jod6mWycM",
      "language": "en",
      "snippet": "This recall involves Hayward-branded HDFS400 Universal-HC Series pool heaters. The 400,000 BTU dual-fuel gas heaters are brown with black atop and measure 21...",
      "title": "Hayward Industries Recalls Universal Pool Heaters Due to Risk of Serious Injury or Death from Carbon Monoxide Poisoning Hazard",
      "url": "https://www.cpsc.gov/Recalls/2026/Hayward-Industries-Recalls-Universal-Pool-Heaters-Due-to-Risk-of-Serious-Injury-or-Death-from-Carbon-Monoxide-Poisoning-Hazard"
    }
  ],
  "scope": "recalls",
  "source_url": "https://www.cpsc.gov/search?search_api_fulltext=heater&page=0",
  "total": 255
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search result items returned on the current page. |
| `total` | The total number of search results matching the query across all pages. |
| `page` | The current zero-indexed page number. |
| `next_page` | The zero-indexed index of the subsequent page of results, or null if on the last page. |
| `scope` | The content filter applied to the search, such as 'recalls'. |
| `results[].date` | The publication date of the item in YYYY-MM-DD format. |
| `results[].title` | The headline or title of the matched content item. |
| `results[].url` | The direct cpsc.gov URL to the full article or notice. |
| `results[].snippet` | A text excerpt highlighting matches from the content body. |
| `results[].image_url` | The URL of the thumbnail or product image associated with the result. |

### Notes

- Pagination is zero-indexed, starting with `page` 0 and indicating the final page in `last_page`.
- Translated recall notices appear as independent records with their respective language code in `results[].language`.
- For structured filtering by product category, hazard type, or date ranges instead of full-text search, use [cpsc/list-recalls](list-recalls.md).
- Data comes from U.S. CPSC (cpsc.gov) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cpsc/search-site.json`](../../../catalog/models/cpsc/search-site.json) · Store page: https://www.sandbase.ai/model/cpsc/search-site
