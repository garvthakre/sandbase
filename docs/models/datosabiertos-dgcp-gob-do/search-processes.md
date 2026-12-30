# Dominican Republic DGCP Search Processes API: pricing, parameters and code examples

`datosabiertos-dgcp-gob-do/search-processes` · data API · Dominican Republic DGCP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dominican-republic-dgcp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datosabiertos-dgcp-gob-do%2Fsearch-processes#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to discover or filter Dominican public tenders (licitaciones, compras menores, contrataciones directas).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fsearch-processes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fsearch-processes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datosabiertos-dgcp-gob-do/search-processes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datosabiertos-dgcp-gob-do/search-processes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datosabiertos-dgcp-gob-do/search-processes", {});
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
	result, err := c.Run(ctx, "datosabiertos-dgcp-gob-do/search-processes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datosabiertos-dgcp-gob-do/search-processes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `limit` | number |  | Records per page (1 to 100).  |
| `mipyme` | boolean |  | Filter processes reserved for MIPYMEs.  |
| `status` | string |  | Process status (e.g. Proceso publicado, Proceso adjudicado y celebrado).  |
| `end_date` | string |  | Publication end date filter (YYYY-MM-DD).  |
| `modality` | string |  | Procurement modality (e.g. Contratacion Menor, Comparacion de Precios, Licitacion Publica Nacional).  |
| `start_date` | string |  | Publication start date filter (YYYY-MM-DD).  |
| `mipyme_women` | boolean |  | Filter processes reserved for women-owned MIPYMEs.  |
| `process_code` | string |  | Exact DGCP process code (e.g. HMCG-DAF-CD-2026-0065).  |
| `buying_unit_code` | number |  | Numeric DGCP buying unit code (codigo_unidad_compra).  |

## Details

This API searches public procurement processes published by the Dominican Republic's Dirección General de Contrataciones Públicas (DGCP). It accepts filters such as buying unit codes, procurement modalities, statuses, MIPYME designations, specific process identifiers, and publication date ranges. It returns paginated records of tender notices, including estimated budgets, submission deadlines, and portal links.

### Use cases

- Find active Dominican Republic public tender opportunities by procurement modality or publication date.
- Track procurement notices issued by a specific public entity using its buying unit code.
- Identify government procurement processes specifically reserved for MIPYMEs or women-owned businesses.
- Retrieve a process code to query detailed line items and attachments using the get-process endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datosabiertos-dgcp-gob-do/search-processes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buying_unit_code` | number | No | Numeric DGCP buying unit code (codigo_unidad_compra). |
| `end_date` | string | No | Publication end date filter (YYYY-MM-DD). |
| `limit` | number | No | Records per page (1 to 100). |
| `mipyme` | boolean | No | Filter processes reserved for MIPYMEs. |
| `mipyme_women` | boolean | No | Filter processes reserved for women-owned MIPYMEs. |
| `modality` | string | No | Procurement modality (e.g. Contratacion Menor, Comparacion de Precios, Licitacion Publica Nacional). |
| `page` | number | No | 1-based page number. |
| `process_code` | string | No | Exact DGCP process code (e.g. HMCG-DAF-CD-2026-0065). |
| `start_date` | string | No | Publication start date filter (YYYY-MM-DD). |
| `status` | string | No | Process status (e.g. Proceso publicado, Proceso adjudicado y celebrado). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "has_next": true,
  "limit": 20,
  "next_page": 2,
  "page": 1,
  "pages": 32845,
  "records": [
    {
      "amendment_deadline": "2026-12-24T12:43:00Z",
      "buying_unit": "Dirección General Impuestos Internos",
      "buying_unit_code": 224,
      "contract_duration": "30dias",
      "currency": "DOP",
      "description": "Contratación de servicios de animación para reunión de fin de año del staff directivo  de la DGII",
      "estimated_amount": 77000,
      "estimated_award_at": "2026-12-31T12:00:00Z",
      "exception_type": "Proceso ordinario",
      "mipyme": false,
      "mipyme_women": false,
      "modality": "Contratación Directa Sujeta al Umbral",
      "object_type": "Servicios",
      "offer_deadline": "2026-12-24T12:45:00Z",
      "opening_at": "2026-12-24T12:46:00Z",
      "portal_url": "https://comunidad.comprasdominicana.gob.do/Public/Tendering/OpportunityDetail/Index?noticeUID=DO1.NTC.1823105",
      "process_code": "DGII-DAF-CD-2026-0158",
      "published_at": "2026-12-24T12:40:05.0633333Z",
      "requesting_area": "Departamento de Protocolo",
      "signing_at": "2027-01-22T12:00:00Z",
      "status": "Proceso con etapa cerrada",
      "subobject_type": "Servicios comunes y estandarizados",
      "title": "Contratación de servicios de animación para reunión de fin de año del staff directivo  de la DGII"
    }
  ],
  "source_url": "https://datosabiertos.dgcp.gob.do/api-dgcp/v1/procesos?page=1&limit=20",
  "total": 656885
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of procurement process records returned in the current response page. |
| `pages` | The total number of result pages available based on the applied filters. |
| `total` | The total count of matching procurement processes across all pages. |
| `records[].process_code` | The official DGCP tender identifier, such as DGII-DAF-CD-2026-0158. |
| `records[].buying_unit` | The name of the Dominican government institution or division issuing the procurement. |
| `records[].buying_unit_code` | The unique numeric identifier representing the procurement institution. |
| `records[].estimated_amount` | The estimated total budget for the procurement process, expressed in the currency specified. |
| `records[].offer_deadline` | The proposal submission deadline expressed as an ISO 8601 UTC timestamp. |
| `records[].portal_url` | The direct URL to view the procurement opportunity on the Compras Dominicana portal. |
| `records[].status` | The current lifecycle status of the tender, such as Proceso publicado or Proceso con etapa cerrada. |

### Notes

- Pagination is handled using 1-based 'page' numbers and a 'limit' between 1 and 100 records per request.
- Filter dates ('start_date' and 'end_date') must be formatted as 'YYYY-MM-DD'.
- Numeric institution IDs can be obtained through the [datosabiertos-dgcp-gob-do/list-buying-units](list-buying-units.md) endpoint.
- You can take a returned 'process_code' and query [datosabiertos-dgcp-gob-do/get-process](get-process.md) to retrieve UNSPSC line items and uploaded tender files.
- Data comes from Dominican Republic DGCP and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datosabiertos-dgcp-gob-do/search-processes.json`](../../../catalog/models/datosabiertos-dgcp-gob-do/search-processes.json) · Store page: https://www.sandbase.ai/model/datosabiertos-dgcp-gob-do/search-processes
