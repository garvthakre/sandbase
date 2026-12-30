# Amazon Japan Suggestions API: pricing, parameters and code examples

`amazon-co-jp/suggestions` · data API · Amazon Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-jp%2Fsuggestions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Return Amazon.co.jp's public keyword autocomplete suggestions for a search prefix.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Fsuggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Fsuggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-jp/suggestions", "prefix": "usb c"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-jp/suggestions', {'prefix': 'usb c'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-jp/suggestions", {
  "prefix": "usb c"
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
	result, err := c.Run(ctx, "amazon-co-jp/suggestions", sandbase.Params{
		"prefix": "usb c",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-co-jp/suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum suggestions to request (Amazon's own search box asks for 11).  |
| `prefix` | string | yes | The partial search text, as typed in the Amazon.co.jp search box.  |

## Details

This API returns keyword autocomplete suggestions from Amazon.co.jp for a given search prefix. It requires a partial query string in the `prefix` parameter and accepts an optional `limit` integer. Each result provides suggested search phrases alongside direct search URLs on the Amazon Japan marketplace.

### Use cases

- Powering real-time search autocomplete menus for Japanese e-commerce tools.
- Conducting keyword research to identify high-volume search phrases used on Amazon Japan.
- Monitoring trending query completions and related product phrasing over time.
- Expanding root product keywords into full queries before calling downstream search endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-jp/suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "usb c"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum suggestions to request (Amazon's own search box asks for 11). |
| `prefix` | string | Yes | The partial search text, as typed in the Amazon.co.jp search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alias": "aps",
  "count": 10,
  "country": "JP",
  "observed_at_ms": 1798473988970,
  "prefix": "usb c",
  "suggestions": [
    {
      "ref_tag": "nb_sb_ss_ts-doa-p_1_5",
      "search_url": "https://www.amazon.co.jp/s?k=usb+c+%E3%82%B1%E3%83%BC%E3%83%96%E3%83%AB",
      "type": "KEYWORD",
      "value": "usb c ケーブル"
    }
  ],
  "url": "https://completion.amazon.co.jp/api/2017/suggestions?limit=11&prefix=usb+c&suggestion-type=KEYWORD&page-type=Gateway&alias=aps&site-variant=desktop&version=3..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `prefix` | The search prefix string that was submitted in the request. |
| `count` | The total number of suggestions returned in the array. |
| `country` | Two-letter ISO country code for the marketplace, which is JP. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the suggestions were recorded. |
| `suggestions[].value` | The suggested search phrase or keyword. |
| `suggestions[].search_url` | The direct Amazon.co.jp search URL corresponding to the suggested keyword. |
| `suggestions[].type` | The suggestion classification type, such as KEYWORD. |
| `suggestions[].ref_tag` | The Amazon internal reference tag associated with selecting the autocomplete entry. |

### Notes

- The `limit` parameter defines the maximum number of suggestions to return; Amazon's native search box defaults to requesting 11.
- The `prefix` parameter accepts both standard alphanumeric characters and native Japanese text (kanji, hiragana, and katakana).
- Suggested keywords from `suggestions[].value` can be queried directly against [amazon-co-jp/search](search.md) to retrieve matching product listings.
- Data comes from Amazon Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-jp/suggestions.json`](../../../catalog/models/amazon-co-jp/suggestions.json) · Store page: https://www.sandbase.ai/model/amazon-co-jp/suggestions
