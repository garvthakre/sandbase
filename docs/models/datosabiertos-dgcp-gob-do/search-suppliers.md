# Dominican Republic DGCP Supplier Registry API: pricing, parameters and code examples

`datosabiertos-dgcp-gob-do/search-suppliers` · data API · Dominican Republic DGCP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dominican-republic-dgcp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datosabiertos-dgcp-gob-do%2Fsearch-suppliers#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to verify a vendor's RPE registration, legal form, MIPYME status, location, and contact details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fsearch-suppliers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fsearch-suppliers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datosabiertos-dgcp-gob-do/search-suppliers", "rpe": 1}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datosabiertos-dgcp-gob-do/search-suppliers', {'rpe': 1})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datosabiertos-dgcp-gob-do/search-suppliers", {
  "rpe": 1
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
	result, err := c.Run(ctx, "datosabiertos-dgcp-gob-do/search-suppliers", sandbase.Params{
		"rpe": 1,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datosabiertos-dgcp-gob-do/search-suppliers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rpe` | number |  | Numeric supplier RPE identifier.  |
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `region` | string |  | Supplier region name.  |
| `status` | string |  | Registry status (e.g. Activo, Suspendido, Cancelado, Desactualizado).  |
| `country` | string |  | Supplier country name.  |
| `province` | string |  | Supplier province name.  |
| `municipality` | string |  | Supplier municipality name.  |
| `document_number` | string |  | Tax ID / RNC or national ID number (numero_documento).  |

## Details

This API queries the Dominican Republic State Suppliers Registry (Registro de Proveedores del Estado, RPE) managed by the DGCP. It returns registered supplier profiles, including their legal identity, registration status, classifications, and contact details. Queries can be filtered using criteria such as RPE number, national tax ID (RNC or Cedula), status, or geographic location.

### Use cases

- Verify whether a Dominican vendor holds an active RPE registration prior to awarding a public contract.
- Confirm a supplier's small and medium enterprise (MIPYME) classification for targeted procurement quotas.
- Retrieve a vendor's registered legal name and tax ID (RNC) to validate corporate identity records.
- Filter state suppliers by province or municipality to source local providers for regional projects.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datosabiertos-dgcp-gob-do/search-suppliers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rpe": 1}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Supplier country name. |
| `document_number` | string | No | Tax ID / RNC or national ID number (numero_documento). |
| `limit` | number | No | Limit. |
| `municipality` | string | No | Supplier municipality name. |
| `page` | number | No | Page. |
| `province` | string | No | Supplier province name. |
| `region` | string | No | Supplier region name. |
| `rpe` | number | No | Numeric supplier RPE identifier. |
| `status` | string | No | Registry status (e.g. Activo, Suspendido, Cancelado, Desactualizado). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "has_next": false,
  "limit": 20,
  "next_page": null,
  "page": 1,
  "pages": 1,
  "records": [
    {
      "certificate_url": "https://www.dgcp.gob.do/constancia/descargar/700370521",
      "classification": "No clasificada",
      "country": "REPÚBLICA DOMINICANA",
      "document_number": "101870087",
      "document_type": "RNC",
      "email": "cobros@e_valdes.com",
      "legal_form": "Sociedades Comerciales",
      "legal_name": "Ediciones Valdes, SRL",
      "mipyme": false,
      "municipality": "DISTRITO NACIONAL",
      "person_type": "Persona Jurídica",
      "phone": "809-687-8828",
      "province": "DISTRITO NACIONAL",
      "region": "OZAMA O METROPOLITANA",
      "registered_at": "2005-11-21T13:31:00Z",
      "rpe": "1",
      "status": "Desactualizado",
      "supplies": "Bienes"
    }
  ],
  "source_url": "https://datosabiertos.dgcp.gob.do/api-dgcp/v1/proveedores?page=1&limit=20&rpe=1",
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].rpe` | The supplier's unique identifier in the state registry, returned as a string. |
| `records[].document_number` | The tax ID (RNC) or national identification number of the supplier. |
| `records[].legal_name` | The registered legal business name or individual name of the supplier. |
| `records[].status` | Current state registry status, such as Activo, Suspendido, Cancelado, or Desactualizado. |
| `records[].mipyme` | Boolean flag indicating whether the supplier is certified as a micro, small, or medium enterprise. |
| `records[].registered_at` | Timestamp marking when the supplier was enrolled in the registry, in ISO 8601 UTC format. |
| `records[].certificate_url` | Direct URL to download the supplier's official DGCP registration certificate. |
| `records[].supplies` | The general category of goods, services, or works the supplier provides, such as Bienes. |
| `total` | The total number of supplier records matching the search query across all pages. |

### Notes

- Results are paginated using the `page` and `limit` parameters, with response metadata indicating `has_next` and `pages`.
- Tax IDs supplied to `document_number` should correspond to standard Dominican RNC or Cedula formats without hyphens.
- To review the procurement transactions or public bids associated with a supplier, cross-reference their details with [datosabiertos-dgcp-gob-do/search-contracts](search-contracts.md) or [datosabiertos-dgcp-gob-do/search-offers](search-offers.md).
- Data comes from Dominican Republic DGCP and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datosabiertos-dgcp-gob-do/search-suppliers.json`](../../../catalog/models/datosabiertos-dgcp-gob-do/search-suppliers.json) · Store page: https://www.sandbase.ai/model/datosabiertos-dgcp-gob-do/search-suppliers
