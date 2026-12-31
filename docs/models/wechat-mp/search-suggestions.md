# WeChat MP Keyword Suggestions API: pricing, parameters and code examples

`wechat-mp/search-suggestions` · data API · WeChat MP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wechat-mp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wechat-mp%2Fsearch-suggestions#inspect)

**Price:** $0.114286 per call · **Modes:** sync

Get WeChat search suggestions for a keyword, optionally scoped by a supported business type. Use it to expand or refine a query before a targeted WeChat search.

## Pricing

- **$0.114286 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Fsearch-suggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Fsearch-suggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wechat-mp/search-suggestions", "keyword": "人工智能"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wechat-mp/search-suggestions', {'keyword': '人工智能'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wechat-mp/search-suggestions", {
  "keyword": "人工智能"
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
	result, err := c.Run(ctx, "wechat-mp/search-suggestions", sandbase.Params{
		"keyword": "人工智能",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wechat-mp/search-suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Keyword used to fetch WeChat search suggestions.  |
| `businessType` | string |  | WeChat search business type used to scope suggestion results. one of: `ALL`, `ACCOUNT`, `ARTICLE`, `CHANNEL`, `MOMENTS`, `LIVE`, `EMOJI`, `AUDIO`, `BOOK`, `WECHAT_INDEX`, `NEWS`, `MINI_PROGRAM` …; default `"ALL"` |

## Details

Returns a list of WeChat search suggestion words for a keyword. It needs a `keyword` and accepts an optional `businessType` to scope the suggestions to one WeChat search area, such as `ARTICLE` or `MINI_PROGRAM`.

### Use cases

- Expand a seed topic like `人工智能` into longer related search phrases for content research.
- Compare suggestions across `businessType` values such as `ARTICLE`, `ACCOUNT` and `MINI_PROGRAM` to see how the same keyword is searched in each area.
- Build a keyword list for a targeted WeChat search by collecting suggestions for many seed words.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wechat-mp/search-suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "人工智能"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Keyword used to fetch WeChat search suggestions. |
| `businessType` | string | No | WeChat search business type used to scope suggestion results. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "sug_words": [
      "人工智能"
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | Object that wraps the suggestion result. |
| `data.sug_words` | List of suggested search phrases for the keyword, in the order the API returns them. |
| `data.sug_words[]` | One suggested phrase as a plain string. In the sample, the first item repeats the keyword and the next items are longer related phrases such as `人工智能训练师`. |

### Notes

- Set `businessType` to one of `ALL`, `ACCOUNT`, `ARTICLE`, `CHANNEL`, `MOMENTS`, `LIVE`, `EMOJI`, `AUDIO`, `BOOK`, `WECHAT_INDEX`, `NEWS`, `MINI_PROGRAM` or `ENCYCLOPEDIA`. The default is `ALL`.
- The request has no pagination parameters.
- To search the WeChat Index for a chosen phrase, call [WeChat MP WeChat Index Search](search-wechat-index.md).

### Pricing

$0.114286 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wechat-mp/search-suggestions.json`](../../../catalog/models/wechat-mp/search-suggestions.json) · Store page: https://www.sandbase.ai/model/wechat-mp/search-suggestions
