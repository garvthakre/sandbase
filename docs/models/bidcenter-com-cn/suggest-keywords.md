# 采招网 bidcenter.com.cn Suggest Keywords API: pricing, parameters and code examples

`bidcenter-com-cn/suggest-keywords` · data API · 采招网 bidcenter.com.cn · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bidcenter-com-cn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bidcenter-com-cn%2Fsuggest-keywords#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To expand or correct a search term before search_notices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bidcenter-com-cn%2Fsuggest-keywords#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bidcenter-com-cn%2Fsuggest-keywords#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bidcenter-com-cn/suggest-keywords", "keyword": "水处"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bidcenter-com-cn/suggest-keywords', {'keyword': '水处'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bidcenter-com-cn/suggest-keywords", {
  "keyword": "水处"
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
	result, err := c.Run(ctx, "bidcenter-com-cn/suggest-keywords", sandbase.Params{
		"keyword": "水处",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bidcenter-com-cn/suggest-keywords` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Keyword.  |

## Details

This API returns keyword autocomplete suggestions based on a search term prefix from bidcenter.com.cn. It requires a partial or full search phrase in the keyword parameter and provides up to 10 relevant keyword completions. Use it to assist users with search inputs or refine terms before querying tender records.

### Use cases

- Populate real-time autocomplete dropdowns in custom procurement search bars.
- Correct partial or misspelled bidding search terms before executing queries.
- Discover related industry terminology and standard phrasing used in tender notices.
- Pre-validate keywords prior to sending requests to [bidcenter-com-cn/search-notices](search-notices.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bidcenter-com-cn/suggest-keywords" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "水处"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Keyword. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "keyword": "水处",
  "observed_at_ms": 1798438008360,
  "suggestions": [
    "水处理"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggested keywords returned in the response array. |
| `keyword` | The input search prefix string submitted in the request. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the query was processed. |
| `suggestions` | Array of recommended search terms matching the input keyword prefix. |
| `suggestions[]` | An individual suggested search keyword string. |

### Notes

- The API returns a maximum of 10 keyword suggestions per request.
- The keyword parameter accepts Chinese text and standard alphanumeric characters.
- Suggested terms can be directly passed into [bidcenter-com-cn/search-notices](search-notices.md) to retrieve full tender listings.
- Data comes from 采招网 bidcenter.com.cn and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bidcenter-com-cn/suggest-keywords.json`](../../../catalog/models/bidcenter-com-cn/suggest-keywords.json) · Store page: https://www.sandbase.ai/model/bidcenter-com-cn/suggest-keywords
