# gov.kr benefit catalogue and Benefit Filters API: pricing, parameters and code examples

`gov-kr/benefit-filters` · data API · gov.kr benefit catalogue and · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-kr-benefit-catalogue-and.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-kr%2Fbenefit-filters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before benefit_search with a region, field or situation filter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fbenefit-filters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-kr%2Fbenefit-filters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-kr/benefit-filters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-kr/benefit-filters', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-kr/benefit-filters", {});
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
	result, err := c.Run(ctx, "gov-kr/benefit-filters", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-kr/benefit-filters` with the body above minus `model`.

## Details

This API returns the current reference tables used to filter benefit programs in South Korea, including provinces, municipal districts, policy fields, and life-situation categories. It accepts an empty request with no parameters. Call this endpoint before constructing queries for benefit search endpoints.

### Use cases

- Populate cascading province and district dropdown selectors in a benefits portal.
- Retrieve valid policy field codes to filter benefit programs by sector.
- Display life-situation tags to help users browse assistance programs tailored to their life stage.
- Update local region name caches to reflect municipal mergers and boundary reclassifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-kr/benefit-filters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "KR",
  "fields": [
    {
      "code": "ALL",
      "name": "전체"
    }
  ],
  "language": "ko",
  "observed_at_ms": 1798473342914,
  "provinces": [
    {
      "code": "01",
      "districts": [
        {
          "code": "0101",
          "name": "종로구"
        }
      ],
      "name": "서울특별시"
    }
  ],
  "situations": [
    {
      "code": "ALL",
      "name": "전체"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code representing the jurisdiction (KR). |
| `language` | Two-letter ISO language code for the returned text labels (ko). |
| `observed_at_ms` | Timestamp in milliseconds representing when the code tables were recorded. |
| `fields[].code` | Identifier for the policy sector, such as NB0301 or ALL. |
| `fields[].name` | Localized display name of the policy sector. |
| `provinces[].code` | Two-digit administrative code for the province or metropolitan city. |
| `provinces[].name` | Official Korean name of the province or metropolitan city. |
| `provinces[].districts[].code` | Four-digit administrative code for the municipal district. |
| `provinces[].districts[].name` | Official Korean name of the municipal district. |
| `situations[].code` | Identifier for the demographic or life-situation condition, such as SC100001 or ALL. |

### Notes

- The endpoint takes no query or body parameters.
- Use the returned district and province names directly as search parameters in [gov-kr/benefit-search](benefit-search.md).
- Administrative district names change when local governments merge or reorganize; refresh this table periodically instead of hardcoding region names.
- Data comes from gov.kr benefit catalogue and and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-kr/benefit-filters.json`](../../../catalog/models/gov-kr/benefit-filters.json) · Store page: https://www.sandbase.ai/model/gov-kr/benefit-filters
