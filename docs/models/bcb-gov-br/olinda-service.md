# Banco Central do Brasil open data Olinda Service API: pricing, parameters and code examples

`bcb-gov-br/olinda-service` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Folinda-service#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See which entity sets and functions an Olinda service exposes before querying it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Folinda-service#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Folinda-service#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/olinda-service", "servico": "taxaJuros"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/olinda-service', {'servico': 'taxaJuros'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/olinda-service", {
  "servico": "taxaJuros"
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
	result, err := c.Run(ctx, "bcb-gov-br/olinda-service", sandbase.Params{
		"servico": "taxaJuros",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/olinda-service` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `servico` | string | yes | Olinda service name (case-sensitive, e.g. PTAX, Pix_DadosAbertos) or a pasted https://olinda.bcb.gov.br/olinda/servico/<servico>/... URL.  |

## Details

This API discovers and inspects an OData service hosted on the Banco Central do Brasil Olinda platform. It returns metadata endpoints, documentation links, accessible entity sets, and available parameterised function imports. Requests require a case-sensitive Olinda service name or full service URL.

### Use cases

- Inspect available entity sets and endpoints for a specific Olinda dataset before running data queries.
- Retrieve the $metadata schema URL to generate strongly typed OData clients or data parsers.
- Identify parameterized function imports required for querying services such as PTAX or taxaJuros.
- Locate official human-readable documentation pages for specific Central Bank datasets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/olinda-service" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"servico": "taxaJuros"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `servico` | string | Yes | Olinda service name (case-sensitive, e.g. PTAX, Pix_DadosAbertos) or a pasted https://olinda.bcb.gov.br/olinda/servico/<servico>/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "documentation_url": "https://olinda.bcb.gov.br/olinda/servico/taxaJuros/versao/v1/documentacao",
  "entity_sets": [
    {
      "name": "_TaxasJurosDiariaPorInicioPeriodo",
      "url": "https://olinda.bcb.gov.br/olinda/servico/taxaJuros/versao/v1/odata/_TaxasJurosDiariaPorInicioPeriodo"
    }
  ],
  "function_imports": [
    {
      "name": "TaxasJurosMensalPorMes",
      "url": "https://olinda.bcb.gov.br/olinda/servico/taxaJuros/versao/v1/odata/TaxasJurosMensalPorMes"
    }
  ],
  "metadata_url": "https://olinda.bcb.gov.br/olinda/servico/taxaJuros/versao/v1/odata/$metadata",
  "observed_at_ms": 1798474794455,
  "servico": "taxaJuros",
  "url": "https://olinda.bcb.gov.br/olinda/servico/taxaJuros/versao/v1/odata/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `servico` | The case-sensitive identifier of the queried Olinda service. |
| `count` | Total number of combined entity sets and function imports discovered for the service. |
| `documentation_url` | Direct URL to the human-readable HTML documentation page for the service. |
| `metadata_url` | URL to the OData XML schema definition ($metadata) for the service. |
| `url` | Base OData root endpoint URL for the queried service version. |
| `entity_sets[].name` | The resource name of an accessible OData entity set collection. |
| `entity_sets[].url` | Direct URL to query the specified OData entity set. |
| `function_imports[].name` | The name of an executable OData function import that accepts parameter arguments. |
| `function_imports[].url` | Direct base URL used to invoke the specified function import. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when the service discovery check was performed. |

### Notes

- The `servico` parameter is case-sensitive and accepts either a bare service name (such as `taxaJuros`, `PTAX`, or `Pix_DadosAbertos`) or a full Olinda service URL.
- Unrecognized service names return a `not_found` result status instead of a service document.
- To find specific financial series once a service schema is discovered, use related endpoints such as [credit-rates](credit-rates.md) or [ptax-currencies](ptax-currencies.md).
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/olinda-service.json`](../../../catalog/models/bcb-gov-br/olinda-service.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/olinda-service
