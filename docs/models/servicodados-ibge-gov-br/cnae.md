# IBGE service data API Cnae API: pricing, parameters and code examples

`servicodados-ibge-gov-br/cnae` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fcnae#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Decode a CNAE code from a company registry (7-digit subclasse 0111301, 5-digit classe 01113) or browse the hierarchy.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fcnae#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fcnae#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/cnae", "nivel": "secoes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/cnae', {'nivel': 'secoes'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/cnae", {
  "nivel": "secoes"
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/cnae", sandbase.Params{
		"nivel": "secoes",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/cnae` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Code at that level (A, 01, 011, 01113, 0111301). Omit to list. Pattern: ^[A-Za-z0-9]{1,7}$.  |
| `nivel` | string | yes | Nivel.  |
| `parent_id` | string |  | Pattern: ^[A-Za-z0-9]{1,7}$.  |
| `parent_nivel` | string |  | List only the children of this parent level.  |

## Details

This API retrieves Brazil's National Classification of Economic Activities (CNAE 2.x) taxonomy, including sections, divisions, groups, classes, and subclasses. It accepts a classification level name, an optional code identifier, and optional parent filters to query either specific classification entities or lists of child nodes.

### Use cases

- Look up the official description and notes for a specific 7-digit CNAE subclass from a corporate tax registry (CNPJ).
- Populate dynamic dropdown menus for industry sector classification across all hierarchical tiers.
- Retrieve all subordinate economic classes belonging to a specific CNAE division.
- Validate that an economic activity code exists within the official IBGE taxonomy.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/cnae" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nivel": "secoes"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Code at that level (A, 01, 011, 01113, 0111301). Omit to list. Pattern: ^[A-Za-z0-9]{1,7}$. |
| `nivel` | string | Yes | Nivel. |
| `parent_id` | string | No | Pattern: ^[A-Za-z0-9]{1,7}$. |
| `parent_nivel` | string | No | List only the children of this parent level. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 21,
  "items": [
    {
      "descricao": "AGRICULTURA, PECUÁRIA, PRODUÇÃO FLORESTAL, PESCA E AQÜICULTURA",
      "id": "A",
      "observacoes": [
        "Esta seção compreende a exploração ordenada dos recursos naturais vegetais e animais em ambiente natural e protegido, o que abrange as atividades de cultivo ..."
      ]
    }
  ],
  "nivel": "secoes",
  "observed_at_ms": 1798474955034,
  "source_url": "https://servicodados.ibge.gov.br/api/v2/cnae/secoes"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of classification items returned in the response array. |
| `items` | A list containing the economic activity classification records for the requested level. |
| `items[].id` | The alphanumeric code identifying the classification node, ranging from a single letter for sections up to seven characters for subclasses. |
| `items[].descricao` | The official textual title or description of the economic activity category. |
| `items[].observacoes` | An array of explanatory notes detailing what activities are included or excluded within this category. |
| `nivel` | The hierarchical classification level returned by the query, such as 'secoes'. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the classification data was fetched. |
| `source_url` | The source URL on the IBGE service where the data was queried. |

### Notes

- The 'nivel' and 'parent_nivel' parameters accept the hierarchical level names: 'secoes', 'divisoes', 'grupos', 'classes', and 'subclasses'.
- The 'id' and 'parent_id' parameters accept alphanumeric strings up to 7 characters without punctuation (e.g., 'A', '01', '011', '01113', or '0111301').
- Omit 'id' to return a list of items for the specified level, or provide 'id' to retrieve a single entry along with its parent hierarchy and full notes.
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/cnae.json`](../../../catalog/models/servicodados-ibge-gov-br/cnae.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/cnae
