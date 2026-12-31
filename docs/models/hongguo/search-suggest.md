# Hongguo Short Drama Autocomplete Suggestions API: pricing, parameters and code examples

`hongguo/search-suggest` · data API · Hongguo Short Drama · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hongguo-short-drama.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hongguo%2Fsearch-suggest#inspect)

**Price:** $0.002396 per run in this example (actual price may vary) · **Modes:** sync

Get real-time autocomplete suggestions and related entities from the Hongguo search box for any given text prefix or keyword.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.002396 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.002396)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hongguo%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hongguo%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hongguo/search-suggest", "keyword": "王"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hongguo/search-suggest', {'keyword': '王'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hongguo/search-suggest", {
  "keyword": "王"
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
	result, err := c.Run(ctx, "hongguo/search-suggest", sandbase.Params{
		"keyword": "王",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hongguo/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `keyword` | string | yes | Search words: a series title, a theme or any keyword, up to 50 characters. On search_suggest it can be just the first characters someone has typed into the search box.  |

## Details

This endpoint retrieves ordered search recommendations from Hongguo Short Drama for a provided search string. Results include recommended series with basic metadata, performer identifiers, categories, and plain query strings ranked from first to last. It accepts a search keyword up to 50 characters and an optional limit to restrict the returned count.

### Use cases

- Display live autocomplete suggestions in a search interface as users enter text.
- Resolve query prefixes directly to Hongguo series IDs and performer IDs without opening full search results.
- Monitor recommended search terms and prominent titles highlighted by the platform.
- Preview basic drama statistics such as episode count and popularity scores from search prompts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hongguo/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "王"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Search words: a series title, a theme or any keyword, up to 50 characters. On search_suggest it can be just the first characters someone has typed into the search box. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 10,
  "platform": "hongguo",
  "results": [
    {
      "collected_at": "2026-12-27T08:40:07+00:00",
      "cover_url": "https://p3-novel.byteimg.com/novel-pic/f46efa4c55e9b146f7d4906fd88ceb4e~tplv-shrink:640:0.image",
      "episode_count": 86,
      "hot_score": 44043057,
      "hot_score_label": "4404万热度",
      "is_finished": true,
      "platform": "hongguo",
      "rank": 1,
      "series_id": "7694653385668037657",
      "text": "王妈在顾家当保姆后全家只会搞笑了",
      "title": "王妈在顾家当保姆后全家只会搞笑了",
      "type": "series"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[]` | List of search recommendations in the platform's suggested order. |
| `results[].rank` | Numerical position of the recommendation in the suggestion list, starting at 1. |
| `results[].type` | Classification of the suggested entity, such as series, performer, category, or query. |
| `results[].text` | Text string displayed for the suggestion. |
| `results[].series_id` | Unique identifier of the short drama when the item type is series. |
| `results[].title` | Official title of the suggested short drama series. |
| `results[].hot_score` | Platform popularity score assigned to the series. |
| `results[].is_finished` | Boolean flag showing whether the series has concluded its run. |
| `results[].performer_id` | Unique identifier of the cast member or creator when the item type is performer. |

### Notes

- The keyword parameter accepts partial query strings or full search phrases up to 50 characters.
- This endpoint does not support pagination and returns approximately 10 recommendations per call.
- The limit parameter only truncates the returned suggestion list and never fetches additional items beyond the default response set.

### Pricing

$0.002396 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hongguo/search-suggest.json`](../../../catalog/models/hongguo/search-suggest.json) · Store page: https://www.sandbase.ai/model/hongguo/search-suggest
