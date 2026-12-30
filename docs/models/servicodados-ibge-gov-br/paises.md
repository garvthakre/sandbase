# IBGE service data API Paises API: pricing, parameters and code examples

`servicodados-ibge-gov-br/paises` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fpaises#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A country fact sheet or a UN-sourced indicator series (GDP per capita, population, life expectancy...) as IBGE republishes them, for Brazil or any of 193 countries.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fpaises#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fpaises#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/paises", "paises": ["BR"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/paises', {'paises': ['BR']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/paises", {
  "paises": [
    "BR"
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/paises", sandbase.Params{
		"paises": []any{"BR"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/paises` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | EN or ES for translated names; default PT.  |
| `paises` | array | yes | ISO 3166-1 alpha-2 codes (BR, AR, US).  |
| `periodo` | string |  | Restrict the series to one period (year). Pattern: ^[0-9]{4}$.  |
| `indicadores` | array |  | Indicator ids (77819.. 77862; 77823 = GDP per capita). When given, `indicadores` in the output carries the series.  |

## Details

This API returns country profiles from IBGE containing identifiers, multilingual names, geographic area, capital, currency, languages, regional hierarchy, and historical overview. It accepts an array of ISO 3166-1 alpha-2 country codes, an optional language code, and optional indicator IDs with year filters to include socioeconomic time series. If none of the requested country codes resolve, the query returns no matching items.

### Use cases

- Build country overview cards displaying capitals, languages, currencies, and total geographic area.
- Map regional groupings using UN M49 codes across macro-regions, intermediate regions, and sub-regions.
- Fetch multilingual translations of country names in Portuguese, English, and Spanish.
- Retrieve annual macroeconomic indicators like GDP per capita for cross-country comparisons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/paises" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"paises": ["BR"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `indicadores` | array<number> | No | Indicator ids (77819.. 77862; 77823 = GDP per capita). When given, `indicadores` in the output carries the series. |
| `lang` | string | No | EN or ES for translated names; default PT. |
| `paises` | array<string> | Yes | ISO 3166-1 alpha-2 codes (BR, AR, US). |
| `periodo` | string | No | Restrict the series to one period (year). Pattern: ^[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "indicadores": null,
  "items": [
    {
      "area": {
        "total": "8509360,850",
        "unidade": {
          "multiplicador": 1,
          "nome": "quilômetros quadrados",
          "símbolo": "km2"
        }
      },
      "governo": {
        "capital": {
          "nome": "Brasília"
        }
      },
      "historico": "Maior país da América do Sul, com vasta área de litoral banhada pelo oceano Atlântico. Tem fronteiras com Venezuela, Guiana, Suriname, Guiana Francesa, Colôm...",
      "id": {
        "ISO-3166-1-ALPHA-2": "BR",
        "ISO-3166-1-ALPHA-3": "BRA",
        "M49": 76
      },
      "linguas": [
        {
          "id": {
            "ISO-639-1": "pt",
            "ISO-639-2": "por"
          },
          "nome": "português"
        }
      ],
      "localizacao": {
        "regiao": {
          "id": {
            "M49": 19
          },
          "nome": "América"
        },
        "regiao-intermediaria": {
          "id": {
            "M49": 5
          },
          "nome": "América do sul"
        },
        "sub-regiao": {
          "id": {
            "M49": 419
          },
          "nome": "América Latina e Caribe"
        }
      },
      "nome": {
        "abreviado": "Brasil",
        "abreviado-EN": "Brazil",
        "abreviado-ES": "Brasil"
      },
      "unidades-monetarias": [
        {
          "id": {
            "ISO-4217-ALPHA": "BRL",
            "ISO-4217-NUMERICO": "986"
          },
          "nome": "Real brasileiro"
        }
      ]
    }
  ],
  "missing": [],
  "observed_at_ms": 1798477817449,
  "source_url": "https://servicodados.ibge.gov.br/api/v1/paises/BR"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of country profiles returned in the items array. |
| `items[].id.ISO-3166-1-ALPHA-2` | The two-letter ISO 3166-1 alpha-2 country code. |
| `items[].id.M49` | The United Nations M49 numerical country code. |
| `items[].nome.abreviado` | The standard abbreviated country name in Portuguese. |
| `items[].area.total` | Total surface area formatted as a decimal string using comma notation, measured in square kilometers. |
| `items[].governo.capital.nome` | The name of the nation's capital city. |
| `items[].linguas[].nome` | The name of an official language spoken in the country. |
| `items[].localizacao.regiao.nome` | The primary macro-region name containing the country according to UN M49 classifications. |
| `items[].unidades-monetarias[].id.ISO-4217-ALPHA` | The standard three-letter ISO 4217 alphabetic currency code. |
| `missing` | An array of requested country codes that could not be resolved by the source. |

### Notes

- Country codes passed to 'paises' must be uppercase ISO 3166-1 alpha-2 strings (such as 'BR', 'AR', or 'US').
- The 'periodo' parameter restricts indicator series to a single 4-digit year conforming to '^[0-9]{4}$'.
- Unrecognized country codes are placed into the 'missing' array; when no valid codes exist, the request resolves to not found.
- For Brazilian domestic regional subdivisions and municipality codes, see [servicodados-ibge-gov-br/localidades](localidades.md).
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/paises.json`](../../../catalog/models/servicodados-ibge-gov-br/paises.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/paises
