# IBGE service data API Localidade API: pricing, parameters and code examples

`servicodados-ibge-gov-br/localidade` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Flocalidade#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get Brazilian locality names and administrative parent hierarchies, including states and regions, by administrative level and IBGE identification codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Flocalidade#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Flocalidade#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/localidade", "ids": ["3550308"], "nivel": "municipios"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/localidade', {'ids': ['3550308'], 'nivel': 'municipios'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/localidade", {
  "ids": [
    "3550308"
  ],
  "nivel": "municipios"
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/localidade", sandbase.Params{
		"ids": []any{"3550308"},
		"nivel": "municipios",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/localidade` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ids` | array | yes | IBGE codes (7-digit municipio, 2-digit estado id or its sigla, ...).  |
| `nivel` | string | yes | Level of the ids.  |

## Details

This API retrieves names and complete administrative parent hierarchies for specified Brazilian localities. It requires an administrative level, such as municipios or estados, alongside one or more IBGE identification codes. Responses map each code to its parent microregions, mesoregions, immediate and intermediate regions, state (UF), and macro-region.

### Use cases

- Translate 7-digit municipal IBGE codes into standard city and state names for display in user interfaces.
- Enrich statistical output from [servicodados-ibge-gov-br/agregado-dados](agregado-dados.md) with full geographic hierarchy metadata.
- Roll up municipal-level dataset rows into broader mesoregions or intermediate regions for spatial analysis.
- Verify and normalize two-digit state codes or municipality IDs against official IBGE registry names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/localidade" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ids": ["3550308"], "nivel": "municipios"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ids` | array<string> | Yes | IBGE codes (7-digit municipio, 2-digit estado id or its sigla, ...). |
| `nivel` | string | Yes | Level of the ids. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "items": [
    {
      "id": 3550308,
      "microrregiao": {
        "id": 35061,
        "mesorregiao": {
          "UF": {
            "id": 35,
            "nome": "São Paulo",
            "regiao": {
              "id": 3,
              "nome": "Sudeste",
              "sigla": "SE"
            },
            "sigla": "SP"
          },
          "id": 3515,
          "nome": "Metropolitana de São Paulo"
        },
        "nome": "São Paulo"
      },
      "nome": "São Paulo",
      "regiao-imediata": {
        "id": 350001,
        "nome": "São Paulo",
        "regiao-intermediaria": {
          "UF": {
            "id": 35,
            "nome": "São Paulo",
            "regiao": {
              "id": 3,
              "nome": "Sudeste",
              "sigla": "SE"
            },
            "sigla": "SP"
          },
          "id": 3501,
          "nome": "São Paulo"
        }
      }
    }
  ],
  "missing": [],
  "nivel": "municipios",
  "observed_at_ms": 1798477806628,
  "source_url": "https://servicodados.ibge.gov.br/api/v1/localidades/municipios/3550308"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of localities successfully matched and returned in the items array. |
| `items[].id` | The numeric IBGE identifier for the locality, such as a 7-digit municipality code. |
| `items[].nome` | The official name of the locality. |
| `items[].microrregiao.mesorregiao.UF.nome` | The official name of the federative unit (state) containing the locality. |
| `items[].microrregiao.mesorregiao.UF.sigla` | The two-letter postal abbreviation for the federative unit (state). |
| `items[].microrregiao.mesorregiao.UF.regiao.nome` | The name of the macro-region containing the state, such as Sudeste or Nordeste. |
| `items[].regiao-imediata.id` | The numeric identifier for the immediate geographic region division. |
| `missing` | An array of requested identifiers that could not be resolved at the specified level. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- The ids parameter accepts lists of numeric codes (such as 7-digit municipality codes or 2-digit state codes) or state abbreviations, matched against the target nivel.
- Unmatched identifiers are omitted from the items array and returned under missing; if no identifiers resolve, the lookup results in not_found.
- Use [servicodados-ibge-gov-br/localidades](localidades.md) to discover available administrative levels and codes before performing lookups.
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/localidade.json`](../../../catalog/models/servicodados-ibge-gov-br/localidade.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/localidade
