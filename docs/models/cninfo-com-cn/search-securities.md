# Cninfo Search Securities API: pricing, parameters and code examples

`cninfo-com-cn/search-securities` · data API · Cninfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cninfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cninfo-com-cn%2Fsearch-securities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to turn a company name (茅台), pinyin (gzmt) or code (600519) into the stock_code and org_id the other functions take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fsearch-securities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fsearch-securities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cninfo-com-cn/search-securities", "query": "贵州茅台 年度报告"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cninfo-com-cn/search-securities', {'query': '贵州茅台 年度报告'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cninfo-com-cn/search-securities", {
  "query": "贵州茅台 年度报告"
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
	result, err := c.Run(ctx, "cninfo-com-cn/search-securities", sandbase.Params{
		"query": "贵州茅台 年度报告",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cninfo-com-cn/search-securities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `max` | number |  | Maximum candidates (cninfo maxNum).  |
| `query` | string | yes | Chinese name, pinyin initials or security code.  |

## Details

This API searches listed securities on Cninfo using Chinese company names, pinyin initials, or stock codes. It accepts a search query string and an optional candidate limit, returning matching security records. The resulting identifiers, such as stock codes and internal organization IDs, can be passed into subsequent company and filing endpoints.

### Use cases

- Resolve a Chinese company name into its official stock code and internal organization ID.
- Look up a security using its pinyin initial abbreviation.
- Check whether a numeric security code corresponds to an active or delisted listing.
- Retrieve the required org_id parameter prior to fetching company announcements or profiles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cninfo-com-cn/search-securities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "贵州茅台 年度报告"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max` | number | No | Maximum candidates (cninfo maxNum). |
| `query` | string | Yes | Chinese name, pinyin initials or security code. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "max": 10,
  "observed_at_ms": 1798474754011,
  "query": "贵州茅台 年度报告",
  "securities": [],
  "source_url": "https://www.cninfo.com.cn/new/information/topSearch/query"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of security records returned in the current response. |
| `max` | Maximum number of candidate results requested. |
| `observed_at_ms` | Unix timestamp in milliseconds when the query was processed. |
| `query` | Raw search query string submitted with the request. |
| `securities` | Array containing matching security objects. |
| `source_url` | Upstream Cninfo query endpoint invoked for the search. |

### Notes

- Queries accept Chinese company names, stock codes, or pinyin abbreviations; including non-security keywords like document titles may produce zero matches.
- A zero count and an empty securities array is a normal response when no listed entities match the query string.
- Retrieve the org_id from successful results to pass as input to [cninfo-com-cn/list-announcements](list-announcements.md) or [cninfo-com-cn/get-company-profile](get-company-profile.md).
- Data comes from Cninfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cninfo-com-cn/search-securities.json`](../../../catalog/models/cninfo-com-cn/search-securities.json) · Store page: https://www.sandbase.ai/model/cninfo-com-cn/search-securities
