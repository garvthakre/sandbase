# B3 listed companies and indices Industry Classification API: pricing, parameters and code examples

`b3-com-br/industry-classification` · data API · B3 listed companies and indices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/b3-listed-companies-and-indices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=b3-com-br%2Findustry-classification#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To interpret or filter the `segment` and classification labels returned by the company functions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Findustry-classification#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Findustry-classification#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "b3-com-br/industry-classification"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('b3-com-br/industry-classification', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("b3-com-br/industry-classification", {});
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
	result, err := c.Run(ctx, "b3-com-br/industry-classification", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/b3-com-br/industry-classification` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `language` | string |  | Language.  |

## Details

This API returns B3's industry classification taxonomy, structuring listed companies into sectors, subsectors, and segments. It accepts an optional language code parameter to localize classification names.

### Use cases

- Populate drop-down filters for sector, subsector, and segment in equity research tools.
- Map company classification labels returned by the [b3-com-br/company](company.md) API into a standardized hierarchy.
- Aggregate and group listed companies for industry-level performance benchmarks.
- Validate sector and segment categories when tagging Brazilian listed equities in internal databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/b3-com-br/industry-classification" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "BR",
  "language": "pt-br",
  "observed_at_ms": 1798474769788,
  "sectors": [
    {
      "name": "Bens Industriais",
      "subsectors": [
        {
          "name": "Comércio",
          "segments": [
            "Máquinas e Equipamentos"
          ]
        }
      ]
    }
  ],
  "source": "b3.com.br",
  "url": "https://sistemaswebb3-listados.b3.com.br/listedCompaniesPage/classification?language=pt-br"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter country code for the exchange market, such as BR. |
| `language` | Language code applied to the classification labels, such as pt-br. |
| `observed_at_ms` | Unix timestamp in milliseconds when the classification data was recorded. |
| `sectors[]` | List of top-level industry sector classifications. |
| `sectors[].name` | Name of the industry sector. |
| `sectors[].subsectors[]` | List of subsectors grouped under the parent sector. |
| `sectors[].subsectors[].name` | Name of the industry subsector. |
| `sectors[].subsectors[].segments[]` | List of specific business segments classified under the subsector. |
| `source` | Domain name of the source system. |
| `url` | Source URL where the classification data was published. |

### Notes

- The `language` parameter controls the display language of the returned taxonomy strings (defaults to `pt-br`).
- Some top-level sectors may contain an empty `subsectors` array if no active sub-classifications exist.
- Use this taxonomy alongside [b3-com-br/company](company.md) and [b3-com-br/search-companies](search-companies.md) to interpret or filter reported sector assignments.
- Data comes from B3 listed companies and indices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/b3-com-br/industry-classification.json`](../../../catalog/models/b3-com-br/industry-classification.json) · Store page: https://www.sandbase.ai/model/b3-com-br/industry-classification
