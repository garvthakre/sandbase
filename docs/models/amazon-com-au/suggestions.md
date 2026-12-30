# Amazon Australia Suggestions API: pricing, parameters and code examples

`amazon-com-au/suggestions` · data API · Amazon Australia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-australia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-au%2Fsuggestions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand or correct a shopping keyword before searching Amazon.com.au.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Fsuggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Fsuggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-au/suggestions", "prefix": "iphone"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-au/suggestions', {'prefix': 'iphone'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-au/suggestions", {
  "prefix": "iphone"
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
	result, err := c.Run(ctx, "amazon-com-au/suggestions", sandbase.Params{
		"prefix": "iphone",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-au/suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `prefix` | string | yes | Keyword prefix as typed in the search box.  |

## Details

This API returns search-box autocomplete suggestions from Amazon Australia (Amazon.com.au) for a given keyword prefix. It accepts a required `prefix` string representing the typed search characters and an optional `limit` parameter. The response provides a list of suggested search terms alongside query metadata.

### Use cases

- Populating real-time search autocomplete menus in shopping apps targeting Australian consumers.
- Conducting keyword research to identify high-intent search phrases used on Amazon.com.au.
- Expanding partial or misspelled user queries into complete product search terms.
- Analyzing trending product search variations and related accessories across the Australian marketplace.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-au/suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "iphone"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `prefix` | string | Yes | Keyword prefix as typed in the search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alias": "aps",
  "count": 10,
  "country": "AU",
  "limit": 11,
  "observed_at_ms": 1798473929978,
  "prefix": "iphone",
  "suggestions": [
    {
      "ghost": false,
      "ref_tag": "nb_sb_ss_ts-doa-p_1_6",
      "type": "KEYWORD",
      "value": "iphone 18 pro max case"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of suggestions returned in the response array. |
| `country` | Two-letter country code for the marketplace (AU). |
| `limit` | Maximum number of suggestions requested. |
| `observed_at_ms` | Timestamp when the suggestions were retrieved, in Unix milliseconds. |
| `prefix` | The keyword prefix sent in the request. |
| `suggestions[]` | List of search autocomplete recommendations. |
| `suggestions[].value` | The recommended search query text. |
| `suggestions[].type` | Classification of the suggestion, such as KEYWORD. |
| `suggestions[].ghost` | Boolean flag indicating whether the suggestion is displayed as inline ghost text. |
| `suggestions[].ref_tag` | Internal Amazon reference tag associated with the autocomplete result. |

### Notes

- The `prefix` parameter should be provided as raw text representing the characters typed into the search bar.
- The maximum supported `limit` is 11 suggestions per request.
- You can pass the resulting suggestion values directly into [amazon-com-au/search](search.md) to fetch product results.
- Data comes from Amazon Australia and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-au/suggestions.json`](../../../catalog/models/amazon-com-au/suggestions.json) · Store page: https://www.sandbase.ai/model/amazon-com-au/suggestions
