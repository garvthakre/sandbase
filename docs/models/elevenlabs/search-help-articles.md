# ElevenLabs Search Help Articles API: pricing, parameters and code examples

`elevenlabs/search-help-articles` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Fsearch-help-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find ElevenLabs support answers about billing, credits, plans, accounts, languages, voices, Studio and product behavior; read one in full with get_help_article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fsearch-help-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fsearch-help-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/search-help-articles", "query": "buy extra credits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/search-help-articles', {'query': 'buy extra credits'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/search-help-articles", {
  "query": "buy extra credits"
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
	result, err := c.Run(ctx, "elevenlabs/search-help-articles", sandbase.Params{
		"query": "buy extra credits",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/search-help-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number (default 1).  |
| `limit` | number |  | Results per page (default 10).  |
| `query` | string | yes | Search words, e.g. `buy extra credits` or `export to InAudio`.  |

## Details

This API searches the ElevenLabs Help Center documentation and returns matching support articles ranked by relevance. It accepts a search query string alongside optional pagination parameters. Each result includes article metadata, categorization, direct URLs, and an excerpt matching the query.

### Use cases

- Look up official support articles on how billing, credit consumption, and subscriptions work.
- Resolve product troubleshooting inquiries regarding ElevenLabs Studio, voices, and workflows.
- Retrieve article identifiers to fetch complete documentation texts using related endpoints.
- Integrate dynamic Help Center search results into customer support bots or dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/search-help-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "buy extra credits"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Results per page (default 10). |
| `page` | number | No | Page number (default 1). |
| `query` | string | Yes | Search words, e.g. `buy extra credits` or `export to InAudio`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "next_page": 2,
  "observed_at_ms": 1798475164516,
  "page": 1,
  "page_count": 2,
  "per_page": 10,
  "query": "buy extra credits",
  "results": [
    {
      "id": "account/general/what-are-credits",
      "markdown_url": "https://elevenlabs.io/docs/help-center/account/general/what-are-credits.md",
      "matched_terms": 3,
      "rank": 1,
      "score": 15,
      "section": "Account > General",
      "snippet": "Pay As You Go (PAYG) allows you to prepay for credits without committing to a monthly subscription, or buy additional credits if you run out of your subscrip...",
      "title": "What are credits?",
      "url": "https://elevenlabs.io/docs/help-center/account/general/what-are-credits"
    }
  ],
  "source_url": "https://elevenlabs.io/docs/help-center/llms.txt",
  "total": 19
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of articles across the entire Help Center that match the search query. |
| `next_page` | Page number for the next page of results, or null if on the last page. |
| `results[].id` | Unique path-based identifier for the help article. |
| `results[].title` | Headline title of the help article. |
| `results[].url` | Direct public web URL to view the article in the ElevenLabs Help Center. |
| `results[].markdown_url` | Direct URL pointing to the raw Markdown version of the help article. |
| `results[].section` | Breadcrumb category path indicating where the article resides in the documentation hierarchy. |
| `results[].snippet` | Short text excerpt from the article illustrating context around the matched search terms. |
| `results[].rank` | Position of the article within the query's relevance ranking. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the search was executed. |

### Notes

- Pagination is controlled using the `page` and `limit` parameters, with `next_page` indicating the subsequent page number.
- Relevance is computed using search term presence in titles, paths, category sections, and body text.
- You can retrieve the full text of any matching document using [elevenlabs/get-help-article](get-help-article.md) with the article's `id`.
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/search-help-articles.json`](../../../catalog/models/elevenlabs/search-help-articles.json) · Store page: https://www.sandbase.ai/model/elevenlabs/search-help-articles
