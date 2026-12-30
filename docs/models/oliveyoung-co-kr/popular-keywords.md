# Olive Young Popular Keywords API: pricing, parameters and code examples

`oliveyoung-co-kr/popular-keywords` · data API · Olive Young · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/olive-young.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oliveyoung-co-kr%2Fpopular-keywords#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Trending search terms on Olive Young Korea; feed them to search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Fpopular-keywords#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Fpopular-keywords#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oliveyoung-co-kr/popular-keywords"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oliveyoung-co-kr/popular-keywords', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oliveyoung-co-kr/popular-keywords", {});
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
	result, err := c.Run(ctx, "oliveyoung-co-kr/popular-keywords", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oliveyoung-co-kr/popular-keywords` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `size` | number |  | Size.  |

## Details

This API returns the current top search keyword rankings from Olive Young Korea, including search volume and position movement. It accepts an optional size parameter to specify how many ranked keywords to retrieve. The response provides Korean search terms alongside their search counts, ranking changes, and generation timestamps.

### Use cases

- Identify rising beauty and skincare search trends in the South Korean market.
- Supply trending query terms to the search API to fetch active product listings.
- Track hourly or daily keyword ranking volatility to spot viral products.
- Align advertising keywords and SEO tags with high-volume search phrases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oliveyoung-co-kr/popular-keywords" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `size` | number | No | Size. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "as_of": "2026-12-28T16:00:13.397+0000",
  "count": 20,
  "country": "KR",
  "keywords": [
    {
      "count": 1892,
      "count_diff": 270,
      "rank": 1,
      "rank_diff": 0,
      "term": "해리포터 에디션"
    }
  ],
  "language": "ko",
  "observed_at_ms": 1798474108136,
  "size": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `as_of` | Timestamp indicating when the ranking was compiled, represented as an ISO 8601 string with timezone offset. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the API observed the data. |
| `size` | Maximum number of keywords requested or returned in the response. |
| `keywords[].rank` | Numeric position of the keyword in the popularity ranking, starting at 1. |
| `keywords[].term` | Search query string submitted by storefront users, typically in Korean. |
| `keywords[].count` | Number of searches recorded for this keyword during the ranking calculation window. |
| `keywords[].count_diff` | Numeric difference in search count compared to the previous measurement period. |
| `keywords[].rank_diff` | Change in ranking position relative to the previous period, or null if the term is newly ranked. |

### Notes

- Use the optional `size` parameter to configure how many keyword items to include in the response.
- Newly entered keywords have a `rank_diff` value of `null` because no prior rank exists for comparison.
- Discovered keywords can be queried directly using [oliveyoung-co-kr/search](search.md) to see matching catalog items.
- Data comes from Olive Young and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oliveyoung-co-kr/popular-keywords.json`](../../../catalog/models/oliveyoung-co-kr/popular-keywords.json) · Store page: https://www.sandbase.ai/model/oliveyoung-co-kr/popular-keywords
