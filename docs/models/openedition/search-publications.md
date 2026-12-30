# OpenEdition Search Publications API: pricing, parameters and code examples

`openedition/search-publications` · data API · OpenEdition · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openedition.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openedition%2Fsearch-publications#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To search OpenEdition's open-access humanities and social sciences publications by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openedition%2Fsearch-publications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openedition%2Fsearch-publications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openedition/search-publications", "query": "history"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openedition/search-publications', {'query': 'history'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openedition/search-publications", {
  "query": "history"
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
	result, err := c.Run(ctx, "openedition/search-publications", sandbase.Params{
		"query": "history",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openedition/search-publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string | yes | Search keyword query (e.g. 'history', 'sociologie').  |
| `platform` | string |  | Optional platform hostname filter ('journals', 'books', 'hypotheses', 'calenda').  |

## Details

Searches OpenEdition's open-access humanities and social sciences publications across journals, books, blogs, and academic events. It requires a text query string and accepts optional parameters to limit result counts and restrict searches to specific platforms. The response contains an array of matched records with publication titles, publication dates, summaries, and URLs.

### Use cases

- Query academic literature across OpenEdition platforms by keyword or research topic.
- Restrict publication searches exclusively to books, journals, Hypotheses research blogs, or Calenda events.
- Extract publication URLs and summaries to assemble reference lists or bibliographies for research tools.
- Monitor new social science and humanities publications related to specific themes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openedition/search-publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "history"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `platform` | string | No | Optional platform hostname filter ('journals', 'books', 'hypotheses', 'calenda'). |
| `query` | string | Yes | Search keyword query (e.g. 'history', 'sociologie'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "published_at": "Fri, 01 Jan 2016 00:00:00 +0000",
      "summary": "Books134. Alan, Carter. Radio Free Boston: The Rise and Fall of WBCN. Boston: Northeastern University Press, 2013.Chronicles the history of radio station WBC...",
      "title": "History",
      "url": "https://books.openedition.org/obp/3309"
    }
  ],
  "query": "history"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of publication items returned in the response. |
| `query` | The search keyword string applied to the query. |
| `items[]` | A list of publication records matching the query parameters. |
| `items[].published_at` | The publication date and time formatted as an RFC 2822 timestamp string. |
| `items[].summary` | A short text snippet or abstract excerpt from the publication. |
| `items[].title` | The title of the article, book, event, or blog post. |
| `items[].url` | The full web URL pointing directly to the item on OpenEdition. |

### Notes

- Use the optional `platform` parameter to restrict results to a specific collection: 'journals', 'books', 'hypotheses', or 'calenda'.
- Adjust the maximum number of items returned using the `limit` parameter.
- To retrieve complete text and structured metadata for individual journal articles, use [openedition/get-article](get-article.md).
- Data comes from OpenEdition and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openedition/search-publications.json`](../../../catalog/models/openedition/search-publications.json) · Store page: https://www.sandbase.ai/model/openedition/search-publications
