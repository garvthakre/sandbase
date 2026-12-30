# IBGE service data API Nomes Ranking API: pricing, parameters and code examples

`servicodados-ibge-gov-br/nomes-ranking` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fnomes-ranking#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Most common names in Brazil or a state, by decade or sex.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fnomes-ranking#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fnomes-ranking#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/nomes-ranking"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/nomes-ranking', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/nomes-ranking", {});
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/nomes-ranking", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/nomes-ranking` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sexo` | string |  | Sexo.  |
| `decada` | number |  | Birth decade start year, a multiple of 10 (1930..2000).  |
| `localidade` | string |  | IBGE code of an estado (35) or municipio (3550308); default Brazil. Pattern: ^[0-9]{1,7}$.  |

## Details

This API returns the top 20 most frequent first names recorded in Brazil's 2010 Census. Requests can retrieve nationwide rankings or filter results by birth decade, geographic locality code, and sex.

### Use cases

- Identify the most common first names across Brazil for general demographic analysis.
- Track shifts in popular first names by filtering across birth decades between 1930 and 2000.
- Compare the top male and female names within a specific state or municipality.
- Seed test databases or user-facing forms with geographically authentic Brazilian names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/nomes-ranking" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `decada` | number | No | Birth decade start year, a multiple of 10 (1930..2000). |
| `localidade` | string | No | IBGE code of an estado (35) or municipio (3550308); default Brazil. Pattern: ^[0-9]{1,7}$. |
| `sexo` | string | No | Sexo. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "decada": null,
  "items": [
    {
      "frequencia": 11734129,
      "nome": "MARIA",
      "ranking": 1
    }
  ],
  "localidade": "BR",
  "observed_at_ms": 1798474969914,
  "sexo": null,
  "source_url": "https://servicodados.ibge.gov.br/api/v2/censos/nomes/ranking"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of ranked name records returned, fixed at 20. |
| `decada` | The birth decade start year applied as a filter, or null if all decades are included. |
| `items[]` | Array of ranked name entries ordered from most to least frequent. |
| `items[].frequencia` | Count of individuals recorded with the specified first name in the 2010 Census. |
| `items[].nome` | The first name in uppercase text. |
| `items[].ranking` | Position in the popularity ranking, where 1 indicates the most frequent name. |
| `localidade` | Geographic identifier evaluated, returning 'BR' for nationwide results or a numeric IBGE code. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the ranking data was observed. |
| `sexo` | Sex filter applied to the ranking ('F' or 'M'), or null if unconstrained. |
| `source_url` | The full source endpoint URL used to retrieve the raw IBGE census ranking. |

### Notes

- Results are limited to the top 20 names; pagination is not supported.
- The `decada` parameter only accepts decade start years as multiples of 10 from 1930 to 2000.
- The `localidade` parameter accepts 1- to 7-digit numeric IBGE codes for states or municipalities, which can be found using [servicodados-ibge-gov-br/localidades](localidades.md).
- To look up the frequency history of an individual name rather than a ranking list, use [servicodados-ibge-gov-br/nomes](nomes.md).
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/nomes-ranking.json`](../../../catalog/models/servicodados-ibge-gov-br/nomes-ranking.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/nomes-ranking
