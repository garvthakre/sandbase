# Our World in Data Search Articles API: pricing, parameters and code examples

`ourworldindata/search-articles` · data API · Our World in Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/our-world-in-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ourworldindata%2Fsearch-articles#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding OWID research reports, methodology explainers, and topic pages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ourworldindata%2Fsearch-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ourworldindata%2Fsearch-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ourworldindata/search-articles", "query": "climate change"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ourworldindata/search-articles', {'query': 'climate change'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ourworldindata/search-articles", {
  "query": "climate change"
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
	result, err := c.Run(ctx, "ourworldindata/search-articles", sandbase.Params{
		"query": "climate change",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ourworldindata/search-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based pagination page (default 0).  |
| `limit` | number |  | Maximum articles to return (default 10).  |
| `query` | string | yes | Search query (e.g. climate change, vaccines, poverty).  |

## Details

This API searches Our World in Data research articles, methodology explainers, and topic pages by keyword. It requires a text query string and supports optional pagination parameters for page index and result limits. Responses include article titles, slugs, direct URLs, and result totals.

### Use cases

- Locating background research reports and methodology explainers for specific global development topics.
- Embedding direct links to relevant topic pages in educational tools or dashboards.
- Retrieving context and analysis before pulling related statistical chart datasets.
- Building an automated bibliography or citation tool for global health and environmental topics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ourworldindata/search-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "climate change"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum articles to return (default 10). |
| `page` | number | No | Zero-based pagination page (default 0). |
| `query` | string | Yes | Search query (e.g. climate change, vaccines, poverty). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "excerpt": null,
      "slug": "carbon-price",
      "title": "The argument for a carbon price",
      "type": "article",
      "url": "https://ourworldindata.org/carbon-price"
    }
  ],
  "query": "climate change",
  "source_url": "https://ourworldindata.org/api/search?q=climate+change&type=pages&hitsPerPage=10",
  "total": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | An array of article and topic page objects matching the search query. |
| `items[].title` | The headline or title of the research article or topic page. |
| `items[].slug` | The URL slug identifier for the article on ourworldindata.org. |
| `items[].type` | The publication format or content classification, such as 'article'. |
| `items[].url` | The full HTTPS URL pointing directly to the published article on ourworldindata.org. |
| `items[].excerpt` | A short summary or snippet of the article text, or null if no excerpt is provided. |
| `query` | The exact search string submitted in the request. |
| `source_url` | The upstream query URL generated to retrieve these search results. |
| `total` | The total number of matching items returned in this response batch. |

### Notes

- Pagination is configured via the zero-based `page` parameter and `limit`, which defaults to 10 items.
- The `excerpt` property is frequently null depending on whether a preview snippet has been indexed for that page.
- To search for interactive data visualizations and graphs rather than written articles, use [ourworldindata/search-charts](search-charts.md).
- Data comes from Our World in Data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ourworldindata/search-articles.json`](../../../catalog/models/ourworldindata/search-articles.json) · Store page: https://www.sandbase.ai/model/ourworldindata/search-articles
