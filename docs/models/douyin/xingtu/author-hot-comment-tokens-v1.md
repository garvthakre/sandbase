# Douyin Xingtu Author Hot Comment Tokens V1 API: pricing, parameters and code examples

`douyin/xingtu/author-hot-comment-tokens-v1` · data API · Douyin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/douyin.md) · [Browse by type](../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=douyin%2Fxingtu%2Fauthor-hot-comment-tokens-v1#inspect)

**Price:** $0.02 per call · **Modes:** sync

Returns hot comment tokens for a Douyin Xingtu creator based on the specified creator ID. Analyze audience sentiment and recurring keywords in creator comments.

## Pricing

- **$0.02 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=douyin%2Fxingtu%2Fauthor-hot-comment-tokens-v1#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=douyin%2Fxingtu%2Fauthor-hot-comment-tokens-v1#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "douyin/xingtu/author-hot-comment-tokens-v1", "kolId": "7048929565493690398"}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('douyin/xingtu/author-hot-comment-tokens-v1', {'kolId': '7048929565493690398'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("douyin/xingtu/author-hot-comment-tokens-v1", {
  "kolId": "7048929565493690398"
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
	result, err := c.Run(ctx, "douyin/xingtu/author-hot-comment-tokens-v1", sandbase.Params{
		"kolId": "7048929565493690398",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/douyin/xingtu/author-hot-comment-tokens-v1` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kolId` | string | yes | User kolId, can be obtained from the following interfaces: `douyin/xingtu/xingtu-kolid-by-uid`; `douyin/xingtu/xingtu-kolid-by-sec-user-id`; `douyin/xingtu/xingtu-kolid-by-unique-id`  |

## Details

Returns a list of hot comment tokens for one Douyin Xingtu creator. Each token is a word or phrase from the creator's audience comments, with a numeric `hot_rate`. The only input is the creator's `kolId`.

### Use cases

- Spot the words that come up most in a creator's comments before you pitch a campaign.
- Compare the top comment tokens of several creators to see which audiences talk about your product category.
- Track recurring topic words in a creator's comments to judge audience interest.
- Feed the token list into a keyword or sentiment review of a creator's audience.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/douyin/xingtu/author-hot-comment-tokens-v1" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kolId": "7048929565493690398"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kolId` | string | Yes | User kolId, can be obtained from the following interfaces: `douyin/xingtu/xingtu-kolid-by-uid`; `douyin/xingtu/xingtu-kolid-by-sec-user-id`; `douyin/xingtu/xingtu-kolid-by-unique-id` |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "base_resp": {
    "status_code": 0,
    "status_message": "Success"
  },
  "hot_comment_tokens": [
    {
      "comment_token": "胶原",
      "hot_rate": 488
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hot_comment_tokens[]` | List of hot comment tokens for the creator. Each item is one word or phrase with its score. |
| `hot_comment_tokens[].comment_token` | The word or phrase that appears often in the creator's comments, in Chinese in this example (for example `胶原`). |
| `hot_comment_tokens[].hot_rate` | Numeric score for the token. A higher value means the token ranks hotter in the list; the example runs from `488` down to `219`. |
| `base_resp.status_code` | Status code of the call. `0` means success. |
| `base_resp.status_message` | Text status of the call, for example `Success`. |

### Notes

- Get `kolId` from [Douyin XingTu KOL ID by User ID](xingtu-kolid-by-uid.md), [Douyin XingTu kolId Lookup](xingtu-kolid-by-sec-user-id.md), or [Douyin XingTu KOL ID by Unique ID](xingtu-kolid-by-unique-id.md).
- Pass `kolId` as a string, for example `"7048929565493690398"`.
- The request has no pagination parameters. The list in the example response has three items.

### Pricing

$0.02 per successful call. Failed calls are not charged.

### Related APIs

- [Douyin Xingtu Author Hot Comment Keywords](author-content-hot-comment-keywords-v1.md): Returns hot comment keywords from content produced by a Douyin Xingtu creator.
- [Douyin Xingtu KOL Audience Portrait (V1)](kol-audience-portrait-v1.md): Returns audience demographic and portrait insights for a Douyin Xingtu creator.
- [Douyin XingTu KOL Profile](kol-base-info-v1.md): Get the XingTu (Douyin creator marketplace) profile of a KOL: followers, location, category tags, online status and available collaboration types.

---
Machine-readable: [`catalog/models/douyin/xingtu/author-hot-comment-tokens-v1.json`](../../../../catalog/models/douyin/xingtu/author-hot-comment-tokens-v1.json) · Store page: https://www.sandbase.ai/model/douyin/xingtu/author-hot-comment-tokens-v1
