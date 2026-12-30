# gov.kr benefit catalogue and Benefit Suggest API: pricing, parameters and code examples

`gov-kr/benefit-suggest` · data API · gov.kr benefit catalogue and · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-kr-benefit-catalogue-and.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-kr%2Fbenefit-suggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a partial or colloquial benefit name to a svc_seq for benefit_detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fbenefit-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fbenefit-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-kr/benefit-suggest", "prefix": "출산"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-kr/benefit-suggest', {'prefix': '출산'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-kr/benefit-suggest", {
  "prefix": "출산"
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
	result, err := c.Run(ctx, "gov-kr/benefit-suggest", sandbase.Params{
		"prefix": "출산",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-kr/benefit-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prefix` | string | yes | Korean keyword or name prefix, e.g. 출산.  |

## Details

This API provides autocomplete suggestions for South Korean government benefit programs based on a search term. It accepts a Korean keyword or name prefix and returns matching benefit titles along with their internal service sequence identifiers. The results are intended for quickly mapping partial text queries to exact benefit records.

### Use cases

- Powering real-time autocomplete suggestions in welfare search bars.
- Resolving partial or colloquial benefit titles to official government service names.
- Retrieving a benefit's svc_seq to query full program details in downstream endpoints.
- Validating user-entered Korean benefit names against official public catalogue titles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-kr/benefit-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "출산"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | Yes | Korean keyword or name prefix, e.g. 출산. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "country": "KR",
  "items": [
    {
      "name": "1인 자영업자, 프리랜서 등  출산휴가급여(임산부, 배우자)",
      "svc_seq": "2161854"
    }
  ],
  "language": "ko",
  "observed_at_ms": 1798473343132,
  "prefix": "출산"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggested items returned in the response. |
| `country` | Two-letter ISO country code for the data source, which is KR. |
| `items[]` | List of matching benefit suggestions. |
| `items[].name` | The official title of the suggested public benefit service in Korean. |
| `items[].svc_seq` | Unique numeric string identifier for the benefit service. |
| `language` | Two-letter ISO language code for the response data, which is ko. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when the suggestion response was generated. |
| `prefix` | The input prefix string or keyword used to generate suggestions. |

### Notes

- The prefix input expects Korean text; if no matching services are found, items returns an empty array and count is 0.
- This endpoint returns at most a few immediate suggestions and does not provide paginated search results.
- Pass the returned items[].svc_seq to [gov-kr/benefit-detail](benefit-detail.md) to retrieve comprehensive qualification criteria and application procedures.
- Data comes from gov.kr benefit catalogue and and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-kr/benefit-suggest.json`](../../../catalog/models/gov-kr/benefit-suggest.json) · Store page: https://www.sandbase.ai/model/gov-kr/benefit-suggest
