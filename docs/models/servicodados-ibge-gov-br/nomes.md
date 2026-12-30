# IBGE service data API Nomes API: pricing, parameters and code examples

`servicodados-ibge-gov-br/nomes` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fnomes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

How common a Brazilian first name is, how its popularity changed by decade, or where in Brazil it concentrates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fnomes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fnomes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/nomes", "nomes": ["MARIA"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/nomes', {'nomes': ['MARIA']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/nomes", {
  "nomes": [
    "MARIA"
  ]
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/nomes", sandbase.Params{
		"nomes": []any{"MARIA"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/nomes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sexo` | string |  | Restrict to a sex.  |
| `nomes` | array | yes | First names (accents optional: maria, joao, JOSÉ).  |
| `group_by` | string |  | `UF` splits the frequency by state (one item per UF with populacao, frequencia and proporcao).  |
| `localidade` | string |  | IBGE code of an estado (35) or municipio (3550308); default Brazil. Pattern: ^[0-9]{1,7}$.  |

## Details

This API returns the frequency of one or more Brazilian first names recorded in the 2010 IBGE Census. It accepts an array of first names and optional filters for geographic locality, sex, and state-level grouping. Results provide historical frequency counts grouped by birth decade or distribution by state.

### Use cases

- Analyze the popularity of a specific first name in Brazil across different birth decades.
- Compare the usage of a first name between men and women in the 2010 census data.
- Determine which Brazilian states have the highest concentration of a given first name using state grouping.
- Check the historical count of a name within a specific municipality using its IBGE code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/nomes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nomes": ["MARIA"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group_by` | string | No | `UF` splits the frequency by state (one item per UF with populacao, frequencia and proporcao). |
| `localidade` | string | No | IBGE code of an estado (35) or municipio (3550308); default Brazil. Pattern: ^[0-9]{1,7}$. |
| `nomes` | array<string> | Yes | First names (accents optional: maria, joao, JOSÉ). |
| `sexo` | string | No | Restrict to a sex. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "items": [
    {
      "localidade": "BR",
      "nome": "MARIA",
      "res": [
        {
          "frequencia": 336477,
          "periodo": "1930["
        }
      ],
      "sexo": null
    }
  ],
  "observed_at_ms": 1798477816930,
  "source_url": "https://servicodados.ibge.gov.br/api/v2/censos/nomes/MARIA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of name records returned in the response. |
| `items[]` | An array of result objects containing name frequency and breakdown data. |
| `items[].nome` | The first name queried, standardized in uppercase. |
| `items[].localidade` | The geographic identifier for the record, such as "BR" for national data or an IBGE state or municipality code. |
| `items[].sexo` | The sex filter applied to the record, or null if no sex filter was specified. |
| `items[].res[]` | A list of time periods and their corresponding name frequencies. |
| `items[].res[].periodo` | The birth decade interval represented as an interval string, such as "[1930,1940[" or "1930[" for dates prior to 1930. |
| `items[].res[].frequencia` | The total count of individuals registered with the specified name during the birth period. |
| `source_url` | The original IBGE API URL used to fetch the census data. |

### Notes

- Names are case-insensitive and accents are optional (e.g., "maria", "joao", or "JOSÉ").
- The `localidade` parameter accepts numeric IBGE codes for states (2 digits) or municipalities (7 digits), which can be verified via [servicodados-ibge-gov-br/localidades](localidades.md).
- To retrieve general name rankings rather than decade distributions for specific names, use [servicodados-ibge-gov-br/nomes-ranking](nomes-ranking.md).
- Names that were not recorded or are unrecognized in the 2010 Census return a not found response.
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/nomes.json`](../../../catalog/models/servicodados-ibge-gov-br/nomes.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/nomes
