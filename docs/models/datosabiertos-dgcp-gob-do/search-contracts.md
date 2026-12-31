# Dominican Republic DGCP Awarded Contracts API: pricing, parameters and code examples

`datosabiertos-dgcp-gob-do/search-contracts` · data API · Dominican Republic DGCP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dominican-republic-dgcp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datosabiertos-dgcp-gob-do%2Fsearch-contracts#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to inspect awarded contract values, winners (RPE and legal name), payment terms, and portal links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fsearch-contracts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fsearch-contracts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datosabiertos-dgcp-gob-do/search-contracts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datosabiertos-dgcp-gob-do/search-contracts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datosabiertos-dgcp-gob-do/search-contracts", {});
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
	result, err := c.Run(ctx, "datosabiertos-dgcp-gob-do/search-contracts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datosabiertos-dgcp-gob-do/search-contracts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `process_code` | string |  | DGCP process code associated with the contract.  |
| `supplier_rpe` | number |  | Numeric supplier RPE identifier.  |
| `contract_code` | string |  | Exact DGCP contract code (e.g. HFMG-2026-00476).  |
| `buying_unit_code` | number |  | Numeric buying unit code.  |

## Details

This API retrieves awarded Dominican Republic public procurement contracts from the DGCP system, detailing contract amounts, awarded vendors, payment terms, and direct portal links. It accepts optional search filters including contract code, tender process code, supplier RPE, and buying unit code. Pagination parameters can be supplied to navigate large volumes of procurement records.

### Use cases

- Verify contract values and payment schedules awarded to a specific vendor using their supplier RPE identifier.
- Monitor active and canceled contract awards for a specific government agency using its buying unit code.
- Retrieve the final executed contract details linked to a known procurement tender process code.
- Collect direct portal URLs to access formal contract dossiers on the official DGCP procurement portal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datosabiertos-dgcp-gob-do/search-contracts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buying_unit_code` | number | No | Numeric buying unit code. |
| `contract_code` | string | No | Exact DGCP contract code (e.g. HFMG-2026-00476). |
| `limit` | number | No | Limit. |
| `page` | number | No | Page. |
| `process_code` | string | No | DGCP process code associated with the contract. |
| `supplier_rpe` | number | No | Numeric supplier RPE identifier. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "has_next": true,
  "limit": 20,
  "next_page": 2,
  "page": 1,
  "pages": 37920,
  "records": [
    {
      "award_status": "Cancelada",
      "awarded_at": "2026-12-24T20:31:46.1533333Z",
      "buying_unit": "Hospital Traumatologico de Azua",
      "buying_unit_code": 1571,
      "contract_code": "HTA-2026-00209",
      "contract_status": "Cancelado",
      "contract_url": "https://comunidad.comprasdominicana.gob.do/Public/Tendering/ContractDetailView/Index?UniqueIdentifier=DO1.PCCNTR.2466508&AwardContractDetailId=792801",
      "contracted_value": 2053200,
      "created_at": "2026-12-24T20:32:36.77775Z",
      "currency": "DOP",
      "description": "ADQUISICION, INSTALACION Y PUESTA EN FUNCIONAMIENTO DE SISTEMA OSMOSIS INVERSA",
      "invoice_payment_term": "120 días",
      "payment_method": "Transferencia",
      "process_code": "HTA-DAF-CM-2026-0018",
      "supplier_name": "Inversiones Dumé Infante, EIRL",
      "supplier_rpe": "102738"
    }
  ],
  "source_url": "https://datosabiertos.dgcp.gob.do/api-dgcp/v1/contratos?page=1&limit=20",
  "total": 758393
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].contract_code` | Official DGCP contract identifier, such as HTA-2026-00209. |
| `records[].contract_status` | Current operational status of the contract, such as Activo or Cancelado. |
| `records[].contracted_value` | Total awarded monetary value of the contract in the indicated currency. |
| `records[].currency` | Currency denomination for the contract value, typically DOP. |
| `records[].supplier_name` | Registered legal entity name of the supplier awarded the contract. |
| `records[].supplier_rpe` | National Supplier Registry (RPE) identifier for the contractor. |
| `records[].buying_unit_code` | Numeric identifier representing the contracting government agency or institution. |
| `records[].invoice_payment_term` | Agreed invoice payment timeframe stated in the contract, such as 30 días or 120 días. |
| `records[].contract_url` | Direct URL to view the contract details and documents in the DGCP public portal. |
| `total` | Total number of contract records matching the search criteria across all pages. |

### Notes

- Results are paginated using the page and limit query parameters, with next_page and has_next indicating whether additional records exist.
- When filtering by supplier_rpe or buying_unit_code, pass the corresponding numeric identifiers.
- To retrieve institution names and metadata for buying_unit_code values, use [datosabiertos-dgcp-gob-do/list-buying-units](list-buying-units.md).
- To view full procurement process details associated with a returned process_code, reference [datosabiertos-dgcp-gob-do/get-process](get-process.md).
- Data comes from Dominican Republic DGCP and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datosabiertos-dgcp-gob-do/search-contracts.json`](../../../catalog/models/datosabiertos-dgcp-gob-do/search-contracts.json) · Store page: https://www.sandbase.ai/model/datosabiertos-dgcp-gob-do/search-contracts
