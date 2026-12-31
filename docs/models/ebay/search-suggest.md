# eBay Autocomplete Suggestions API: pricing, parameters and code examples

`ebay/search-suggest` · data API · eBay · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay%2Fsearch-suggest#inspect)

**Price:** $0.0045 per run in this example (actual price may vary) · **Modes:** sync

Get autocomplete search suggestions from eBay based on a partial or full search term.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.0045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay/search-suggest", "keyword": "iphone"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay/search-suggest', {'keyword': 'iphone'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay/search-suggest", {
  "keyword": "iphone"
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
	result, err := c.Run(ctx, "ebay/search-suggest", sandbase.Params{
		"keyword": "iphone",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `site` | string |  | eBay site: ebay.com (default), ebay.co.uk, ebay.de, ebay.com.au, ebay.ca, ebay.fr, ebay.it or ebay.es.  |
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `keyword` | string | yes | Text typed into eBay's search box, such as iphone.  |
| `category_id` | string |  | Keep suggestions inside one category: a numeric id from categories.  |

## Details

This endpoint returns a list of search keyword suggestions directly from eBay's search bar for a specified query. It requires a keyword input and supports optional filters for regional site domain, category ID, and result limits. Each item includes the suggested phrase alongside its ranking position.

### Use cases

- Powering real-time autocomplete inputs in e-commerce search interfaces.
- Discovering high-demand product search variations across specific eBay categories.
- Optimizing product listing titles by researching popular buyer queries.
- Analyzing localized search phrasing differences across international eBay domains.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "iphone"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Text typed into eBay's search box, such as iphone. |
| `category_id` | string | No | Keep suggestions inside one category: a numeric id from categories. |
| `site` | string | No | eBay site: ebay.com (default), ebay.co.uk, ebay.de, ebay.com.au, ebay.ca, ebay.fr, ebay.it or ebay.es. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 10,
  "platform": "ebay",
  "results": [
    {
      "keyword": "iphone 17 pro max",
      "platform": "ebay",
      "rank": 1,
      "site": "ebay.com"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | Name of the query operation performed. |
| `count` | Total number of suggestion entries returned in the response. |
| `platform` | Identifier of the source platform. |
| `results` | Array of search suggestion records. |
| `results[].keyword` | Suggested search term text. |
| `results[].platform` | Target platform name for the individual suggestion. |
| `results[].rank` | Numerical display rank order of the suggestion. |
| `results[].site` | Regional eBay domain used for the suggestion. |

### Notes

- The site parameter defaults to ebay.com, with support for regional domains such as ebay.co.uk, ebay.de, ebay.com.au, ebay.ca, ebay.fr, ebay.it, and ebay.es.
- The limit parameter must be an integer of 1 or greater and caps the maximum number of returned items without altering the underlying query result.
- Narrowing results to a specific department requires passing a numeric category_id string.

### Pricing

$0.0045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay/search-suggest.json`](../../../catalog/models/ebay/search-suggest.json) · Store page: https://www.sandbase.ai/model/ebay/search-suggest
