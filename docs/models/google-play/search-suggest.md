# Google Play Suggested Search Terms API: pricing, parameters and code examples

`google-play/search-suggest` · data API · Google Play · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-play.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google-play%2Fsearch-suggest#inspect)

**Price:** $0.011 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete suggestions and search rankings from the Google Play search box for a partial query. Returns suggested search terms for apps, games, or books tailored to specific regional storefronts.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.011 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.011)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google-play%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google-play%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google-play/search-suggest", "keyword": "whats"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google-play/search-suggest', {'keyword': 'whats'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google-play/search-suggest", {
  "keyword": "whats"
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
	result, err := c.Run(ctx, "google-play/search-suggest", sandbase.Params{
		"keyword": "whats",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google-play/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | What to suggest: apps (apps and games, the default) or books.  |
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `country` | string |  | Selects the Google Play storefront country or region using a lowercase code such as us. The default is us. For search and profile it changes the storefront being queried, not the user's phone region or the developer's…  |
| `keyword` | string | yes | A Google Play app-name or use-case query, such as note taking. It is not an exact package-name lookup. Use app_id for app details and reviews.  |
| `language` | string |  | Selects the language used for Play Store content and review queries, such as en or zh. The default is en. It does not change country automatically or guarantee that every returned review was written in that language.  |

## Details

This endpoint returns real-time search completion terms and their display ranks from the Google Play store. It requires a partial query keyword and accepts optional parameters for store country, language, and catalog type. Results reflect the exact autocomplete suggestions presented to store users.

### Use cases

- Populate autocomplete dropdowns in search bars for app discovery platforms.
- Monitor search suggestion rankings for app store optimization and keyword research.
- Analyze regional search intent variations by comparing suggestions across different country codes.
- Discover common book-related search queries by filtering for book suggestions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google-play/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "whats"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | A Google Play app-name or use-case query, such as note taking. It is not an exact package-name lookup. Use app_id for app details and reviews. |
| `country` | string | No | Selects the Google Play storefront country or region using a lowercase code such as us. The default is us. For search and profile it changes the storefront being queried, not the user's phone region or the developer's nationality. For reviews it does not change which reviews come back: reviews vary only with language, so us and gb return the same reviews for the same language. To compare reviews across markets, change language, not only country. Any two-letter ISO 3166-1 country code is accepted. |
| `language` | string | No | Selects the language used for Play Store content and review queries, such as en or zh. The default is en. It does not change country automatically or guarantee that every returned review was written in that language. |
| `type` | string | No | What to suggest: apps (apps and games, the default) or books. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 5,
  "platform": "google_play",
  "results": [
    {
      "collected_at": "2026-12-27T14:51:51+00:00",
      "keyword": "whatsapp",
      "platform": "google_play",
      "rank": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The specific query action executed by the endpoint. |
| `count` | The total number of suggestions returned in the response. |
| `platform` | The platform identifier for the data source. |
| `results[]` | The list of suggested search terms and their positions. |
| `results[].collected_at` | The timestamp indicating when the suggestion was retrieved. |
| `results[].keyword` | The suggested search phrase generated by the store. |
| `results[].platform` | The platform name associated with the individual suggestion. |
| `results[].rank` | The order position of the suggestion as it appears in the store interface. |

### Notes

- No pagination is supported; the store typically provides up to five suggestions per query.
- The country parameter requires a two-letter lowercase ISO 3166-1 code, defaulting to us.
- The type parameter defaults to apps (which includes games) but can be set to books.
- Setting the limit parameter trims the returned list to at most that number of results without fetching additional entries.

### Pricing

$0.011 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google-play/search-suggest.json`](../../../catalog/models/google-play/search-suggest.json) · Store page: https://www.sandbase.ai/model/google-play/search-suggest
