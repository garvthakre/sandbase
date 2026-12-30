# Meta Business Help Center Search Help API: pricing, parameters and code examples

`facebook/search-help` · data API · Meta Business Help Center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/meta-business-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=facebook%2Fsearch-help#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the Meta Business Help Center article that answers an ads, Pixel, Business Manager, Page, commerce or billing question, before reading it with get_help_article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fsearch-help#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fsearch-help#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "facebook/search-help", "query": "learning phase"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('facebook/search-help', {'query': 'learning phase'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("facebook/search-help", {
  "query": "learning phase"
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
	result, err := c.Run(ctx, "facebook/search-help", sandbase.Params{
		"query": "learning phase",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/facebook/search-help` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum results, 1-50. Defaults to 10.  |
| `query` | string | yes | Search text, e.g. 'learning phase'.  |

## Details

This API searches the Meta Business Help Center and returns ranked documentation results, including article titles, snippets, IDs, and URLs. It requires a text query and accepts an optional limit between 1 and 50.

### Use cases

- Locate documentation on Meta Ads Manager features, such as ad set learning phases or delivery errors.
- Retrieve official help articles for troubleshooting Meta Pixel, Conversions API, or catalog tracking setups.
- Find IDs and links for Facebook Page settings, Business Manager access management, or billing guidelines.
- Fetch candidate article IDs to retrieve full text content via [facebook/get-help-article](get-help-article.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/facebook/search-help" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "learning phase"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum results, 1-50. Defaults to 10. |
| `query` | string | Yes | Search text, e.g. 'learning phase'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "observed_at_ms": 1798436767398,
  "query": "learning phase",
  "results": [
    {
      "category": "Help Center",
      "id": "269269737396981",
      "rank": 1,
      "summary": "Learning limited is an indication that your budget isn’t being spent effectively because the ad delivery system can’t optimize performance with your current ...",
      "title": "About learning limited",
      "url": "https://www.facebook.com/business/help/269269737396981"
    }
  ],
  "total": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search result items returned in this response. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the search query was executed. |
| `query` | The original search string sent in the request. |
| `total` | The total number of matching results reported by the Help Center, capped at 50. |
| `results[].id` | The unique numerical identifier for the help article as a string. |
| `results[].rank` | The search relevance position of the article, starting at 1. |
| `results[].title` | The headline title of the Help Center article. |
| `results[].summary` | A short excerpt or snippet highlighting matching text from the article content. |
| `results[].url` | The direct HTTPS web address pointing to the article on Facebook Business Help. |
| `results[].category` | The classification label assigned to the resource, such as 'Help Center'. |

### Notes

- The search uses fuzzy matching and typically returns results for any text, so inspect the returned article titles to verify relevance.
- The 'limit' parameter accepts integer values from 1 to 50 and defaults to 10 if omitted.
- Duplicate records are automatically filtered out, and total available results will never exceed 50.
- You can take the returned 'results[].id' and pass it to [facebook/get-help-article](get-help-article.md) to extract the complete article text.
- Data comes from Meta Business Help Center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/facebook/search-help.json`](../../../catalog/models/facebook/search-help.json) · Store page: https://www.sandbase.ai/model/facebook/search-help
