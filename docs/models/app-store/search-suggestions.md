# App Store Autocomplete Suggestions API: pricing, parameters and code examples

`app-store/search-suggestions` · data API · App Store · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/app-store.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=app-store%2Fsearch-suggestions#inspect)

**Price:** $0.012 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete search queries suggested by the App Store for a given text fragment and country.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.012 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.012)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=app-store%2Fsearch-suggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=app-store%2Fsearch-suggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "app-store/search-suggestions", "keyword": "photo"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('app-store/search-suggestions', {'keyword': 'photo'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("app-store/search-suggestions", {
  "keyword": "photo"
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
	result, err := c.Run(ctx, "app-store/search-suggestions", sandbase.Params{
		"keyword": "photo",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/app-store/search-suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `country` | string |  | App Store country, a two-letter code such as us (default), jp or de.  |
| `keyword` | string | yes | What someone has typed so far, 1 to 100 characters, such as photo.  |

## Details

This endpoint returns query suggestions that appear as users type into the App Store search bar. It accepts a partial keyword string and an optional two-letter country code. Responses include ranked keywords along with direct search links.

### Use cases

- Analyze common search queries to optimize app store keywords.
- Track query autocomplete rankings across different regional storefronts.
- Build keyword recommendation tools for mobile app developers.
- Discover trending search phrases related to specific categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/app-store/search-suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "photo"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | What someone has typed so far, 1 to 100 characters, such as photo. |
| `country` | string | No | App Store country, a two-letter code such as us (default), jp or de. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggestions",
  "count": 10,
  "platform": "app_store",
  "results": [
    {
      "country_code": "US",
      "keyword": "photo editor",
      "platform": "app_store",
      "rank": 1,
      "url": "https://search.itunes.apple.com/WebObjects/MZStore.woa/wa/search?clientApplication=Software&src=hint&submit=edit&term=photo%20editor"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The type of operation executed for the query. |
| `count` | The number of suggestion results returned in the response. |
| `platform` | The store platform queried. |
| `results[].country_code` | The two-letter country code for the storefront providing the suggestions. |
| `results[].keyword` | The suggested search phrase. |
| `results[].rank` | The display order position of the suggested term. |
| `results[].url` | The direct App Store search URL for the suggested term. |

### Notes

- Keywords must be between 1 and 100 characters long.
- The country parameter accepts a two-letter country code such as us, jp, or de, defaulting to us.
- The limit parameter restricts the maximum number of items returned without fetching additional items beyond the default set.

### Pricing

$0.012 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/app-store/search-suggestions.json`](../../../catalog/models/app-store/search-suggestions.json) · Store page: https://www.sandbase.ai/model/app-store/search-suggestions
