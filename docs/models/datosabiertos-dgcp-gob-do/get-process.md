# Dominican Republic DGCP Tender Details API: pricing, parameters and code examples

`datosabiertos-dgcp-gob-do/get-process` · data API · Dominican Republic DGCP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dominican-republic-dgcp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datosabiertos-dgcp-gob-do%2Fget-process#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use when you have a DGCP process_code and need full tender metadata, downloadable document links, and budgeted line items.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fget-process#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fget-process#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datosabiertos-dgcp-gob-do/get-process", "process_code": "HMCG-DAF-CD-2026-0065"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datosabiertos-dgcp-gob-do/get-process', {'process_code': 'HMCG-DAF-CD-2026-0065'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datosabiertos-dgcp-gob-do/get-process", {
  "process_code": "HMCG-DAF-CD-2026-0065"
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
	result, err := c.Run(ctx, "datosabiertos-dgcp-gob-do/get-process", sandbase.Params{
		"process_code": "HMCG-DAF-CD-2026-0065",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datosabiertos-dgcp-gob-do/get-process` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `item_limit` | number |  | Maximum number of UNSPSC line items to return.  |
| `process_code` | string | yes | Exact DGCP process code (e.g. HMCG-DAF-CD-2026-0065).  |

## Details

This API retrieves details for a single Dominican Republic government procurement process using its DGCP process code. It returns tender metadata, scheduled deadlines, budgeting, attached tender documents, and classified UNSPSC line items. The only required input is the process code, with an optional limit for the returned items.

### Use cases

- Fetch direct download links for technical specifications and terms of reference for a specific tender.
- Extract line-item UNSPSC classifications, unit quantities, and estimated prices for procurement market analysis.
- Track key submission and award deadlines for public procurement monitoring workflows.
- Audit public buyer spending by inspecting the buying unit, budget account codes, and total estimated values.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datosabiertos-dgcp-gob-do/get-process" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"process_code": "HMCG-DAF-CD-2026-0065"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_limit` | number | No | Maximum number of UNSPSC line items to return. |
| `process_code` | string | Yes | Exact DGCP process code (e.g. HMCG-DAF-CD-2026-0065). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "document_count": 4,
  "documents": [
    {
      "document_type": "Certificado de Cuota a Comprometer",
      "file_name": "C6520261202_15445926.pdf",
      "uploaded_at": "2026-12-02T19:46:44.2299182Z",
      "url": "https://comunidad.comprasdominicana.gob.do/Public/Archive/RetrieveFile/Index?DocumentId=14267663&InCommunity=False&InPaymentGateway=False&DocUniqueIdentifier="
    }
  ],
  "item_count": 5,
  "items": [
    {
      "budget_account": "2.3.9.1.01",
      "estimated_total_price": 28000,
      "estimated_unit_price": 7,
      "item_description": "Bolsas de basura",
      "quantity": 4000,
      "unit": "Unidad",
      "unspsc_class": "47121700",
      "unspsc_family": "47120000",
      "unspsc_subclass": "47121701",
      "user_description": "Fundas negras"
    }
  ],
  "process": {
    "amendment_deadline": "2026-12-08T11:00:00Z",
    "buying_unit": "Hospital Cambita Garabito",
    "buying_unit_code": 1525,
    "contract_duration": "30dias",
    "currency": "DOP",
    "description": "LIMPIEZA",
    "estimated_amount": 54000,
    "estimated_award_at": "2026-12-08T13:00:00Z",
    "exception_type": "Proceso ordinario",
    "mipyme": false,
    "mipyme_women": false,
    "modality": "Contratación Directa Sujeta al Umbral",
    "object_type": "Bienes",
    "offer_deadline": "2026-12-08T12:00:00Z",
    "opening_at": "2026-12-08T12:01:00Z",
    "portal_url": "https://comunidad.comprasdominicana.gob.do/Public/Tendering/OpportunityDetail/Index?noticeUID=DO1.NTC.1814002",
    "process_code": "HMCG-DAF-CD-2026-0065",
    "published_at": "2026-12-08T08:01:04.9066667Z",
    "requesting_area": "mayordomia",
    "signing_at": "2026-12-08T14:15:00Z",
    "status": "Proceso adjudicado y celebrado",
    "subobject_type": "Bienes no comunes ni estandarizados",
    "title": "LIMPIEZA"
  },
  "source_url": "https://datosabiertos.dgcp.gob.do/api-dgcp/v1/procesos?proceso=HMCG-DAF-CD-2026-0065&limit=1&page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `process.process_code` | The unique DGCP procurement identifier, such as 'HMCG-DAF-CD-2026-0065'. |
| `process.estimated_amount` | Total estimated budget for the tender, denominated in the currency indicated by process.currency (DOP). |
| `process.offer_deadline` | The submission deadline for bids in ISO 8601 UTC format. |
| `process.portal_url` | Direct URL to the public procurement opportunity page on the Compras Dominicana portal. |
| `documents[].document_type` | Classification of the uploaded tender document, such as technical specifications or approval acts. |
| `documents[].url` | Direct URL to retrieve and download the attached tender file. |
| `items[].budget_account` | Government budgetary accounting code assigned to the individual procurement item. |
| `items[].unspsc_subclass` | The eight-digit UNSPSC commodity subclass code assigned to the line item. |
| `items[].estimated_unit_price` | Estimated cost per unit for the item in Dominican Pesos (DOP). |
| `items[].quantity` | The number of units requested for the specific line item. |

### Notes

- You can limit the number of line items returned in the items array by passing the optional 'item_limit' numeric parameter.
- If you do not already have a valid process code, you can discover them using [datosabiertos-dgcp-gob-do/search-processes](search-processes.md).
- To review resulting agreements once a process reaches completion, inspect [datosabiertos-dgcp-gob-do/search-contracts](search-contracts.md).
- Data comes from Dominican Republic DGCP and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datosabiertos-dgcp-gob-do/get-process.json`](../../../catalog/models/datosabiertos-dgcp-gob-do/get-process.json) · Store page: https://www.sandbase.ai/model/datosabiertos-dgcp-gob-do/get-process
