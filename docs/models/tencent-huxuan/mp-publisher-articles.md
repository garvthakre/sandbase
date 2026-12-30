# Tencent Huxuan Official Account Articles API: pricing, parameters and code examples

`tencent-huxuan/mp-publisher-articles` · data API · Tencent Huxuan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tencent-huxuan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tencent-huxuan%2Fmp-publisher-articles#inspect)

**Price:** $0.071429 per call · **Modes:** sync

List articles associated with a Tencent Huxuan Official Account creator across a specified date range. Filter results using title keywords or limit output to sponsored order content.

## Pricing

- **$0.071429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Fmp-publisher-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Fmp-publisher-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tencent-huxuan/mp-publisher-articles", "appId": "wxa06332d586319f7b", "startDate": "2026-12-01", "endDate": "2026-12-28"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tencent-huxuan/mp-publisher-articles', {'appId': 'wxa06332d586319f7b', 'startDate': '2026-12-01', 'endDate': '2026-12-28'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tencent-huxuan/mp-publisher-articles", {
  "appId": "wxa06332d586319f7b",
  "startDate": "2026-12-01",
  "endDate": "2026-12-28"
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
	result, err := c.Run(ctx, "tencent-huxuan/mp-publisher-articles", sandbase.Params{
		"appId": "wxa06332d586319f7b",
		"startDate": "2026-12-01",
		"endDate": "2026-12-28",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tencent-huxuan/mp-publisher-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | integer |  | Page number. The first page is 1. default `1` |
| `appId` | string | yes | Official Account creator app ID.  |
| `endDate` | string | yes | End date in yyyyMMdd format.  |
| `keyword` | string |  | Article title keyword. Leave empty to return all matched articles.  |
| `startDate` | string | yes | Start date in yyyyMMdd format.  |
| `articleType` | string |  | Tencent Huxuan article type filter. Available Values: - `ALL`: All articles - `ORDER`: QQ Huxuan order articles one of: `ALL`, `ORDER`; default `"ALL"` |

## Details

This endpoint returns article records for a target Tencent Huxuan Official Account creator. Queries require a creator app ID alongside start and end dates to bound the search window. Optional parameters support keyword filtering, article categorization between all items or order items, and pagination.

### Use cases

- Review an account's historical posting themes and schedule prior to booking media campaigns.
- Isolate and inspect past commercial collaborations by filtering for Huxuan order articles.
- Search for specific brand or product mentions across an account's archives using title keywords.
- Track output volume across set monthly or quarterly timeframes for influencer vetting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tencent-huxuan/mp-publisher-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"appId": "wxa06332d586319f7b", "startDate": "2026-12-01", "endDate": "2026-12-28"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `appId` | string | Yes | Official Account creator app ID. |
| `keyword` | string | No | Article title keyword. Leave empty to return all matched articles. |
| `articleType` | string | No | Tencent Huxuan article type filter.

Available Values:
- `ALL`: All articles
- `ORDER`: QQ Huxuan order articles |
| `startDate` | string | Yes | Start date in yyyyMMdd format. |
| `endDate` | string | Yes | End date in yyyyMMdd format. |
| `page` | integer | No | Page number. The first page is 1. |

### Notes

- The `startDate` and `endDate` parameters accept calendar dates to define the query interval.
- Pagination begins at page 1 using the `page` parameter.
- Setting `articleType` to `ORDER` limits results to commercial order articles, while `ALL` includes all posts.
- Leaving the `keyword` parameter blank returns all available articles within the selected dates.

### Pricing

$0.071429 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tencent-huxuan/mp-publisher-articles.json`](../../../catalog/models/tencent-huxuan/mp-publisher-articles.json) · Store page: https://www.sandbase.ai/model/tencent-huxuan/mp-publisher-articles
