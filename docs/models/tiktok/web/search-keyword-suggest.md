# TikTok Keyword Search Suggestions API: pricing, parameters and code examples

`tiktok/web/search-keyword-suggest` · data API · TikTok · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/tiktok.md) · [Browse by type](../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tiktok%2Fweb%2Fsearch-keyword-suggest#inspect)

**Price:** $0.001 per call · **Modes:** sync

Returns autocomplete and related search suggestions for a given query term on TikTok Web. Use this to discover trending search variations based on input keywords.

## Pricing

- **$0.001 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tiktok%2Fweb%2Fsearch-keyword-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tiktok%2Fweb%2Fsearch-keyword-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tiktok/web/search-keyword-suggest", "keyword": "TikTok"}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tiktok/web/search-keyword-suggest', {'keyword': 'TikTok'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tiktok/web/search-keyword-suggest", {
  "keyword": "TikTok"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../../sdk/go) and save as `main.go`. Run with `go run .`.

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
	result, err := c.Run(ctx, "tiktok/web/search-keyword-suggest", sandbase.Params{
		"keyword": "TikTok",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tiktok/web/search-keyword-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Search keyword  |

## Details

Returns autocomplete and related search suggestions for a keyword on TikTok Web. Send one `keyword` string, such as `openai`.

### Use cases

- Collect autocomplete phrases for a topic to plan TikTok video titles and hashtags.
- Check how people phrase searches around a brand name or product.
- Build a keyword list for a topic by running a seed term and its variations through the API.
- Feed suggested phrases into a search tool to see what content they return.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tiktok/web/search-keyword-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "openai"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Search keyword |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "log_id": "2026110315442738CBBE360AAF9704603D",
  "status_code": 0,
  "status_msg": ""
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status_code` | Status number for the call. The sample request for `openai` returned `0`. |
| `status_msg` | Status text for the call. It was an empty string in the sample response. |
| `log_id` | Identifier string for this call. Keep it if you need to refer to a specific request. |

### Notes

- The sample response for `keyword` set to `openai` held only `log_id`, `status_code` and `status_msg`. It did not include a list of suggestions, so check for extra keys before you read them.
- The API takes a single required `keyword` string and has no pagination parameters.
- To see current popular terms without a seed keyword, call [TikTok Daily Trending Search Words](trending-searchwords.md).
- To see the results for a suggested phrase, pass it to [TikTok Web General Search](general-search.md).

### Pricing

$0.001 per successful call. Failed calls are not charged.

### Related APIs

- [TikTok Video IDs from URLs (Batch)](all-aweme-id.md): Resolves and extracts TikTok video IDs from a list of video URLs.
- [TikTok User Sec User ID Extractor](all-sec-user-id.md): Returns a list of sec_user_id identifiers corresponding to TikTok user profile URLs.
- [TikTok Profile Unique IDs](all-unique-id.md): Resolves a batch of TikTok user homepage links to retrieve their corresponding unique identifiers.

---
Machine-readable: [`catalog/models/tiktok/web/search-keyword-suggest.json`](../../../../catalog/models/tiktok/web/search-keyword-suggest.json) · Store page: https://www.sandbase.ai/model/tiktok/web/search-keyword-suggest
