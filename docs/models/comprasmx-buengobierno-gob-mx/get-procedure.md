# ComprasMX Procedure Details API: pricing, parameters and code examples

`comprasmx-buengobierno-gob-mx/get-procedure` · data API · ComprasMX · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comprasmx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comprasmx-buengobierno-gob-mx%2Fget-procedure#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass a search row's uuid, a pasted sitio publico detail URL, or an exact procedure number such as AA-12-NEF-012NEF001-T-25-2024.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comprasmx-buengobierno-gob-mx%2Fget-procedure#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comprasmx-buengobierno-gob-mx%2Fget-procedure#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comprasmx-buengobierno-gob-mx/get-procedure", "procedure_number": "AA-12-NEF-012NEF001-T-25-2024"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comprasmx-buengobierno-gob-mx/get-procedure', {'procedure_number': 'AA-12-NEF-012NEF001-T-25-2024'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comprasmx-buengobierno-gob-mx/get-procedure", {
  "procedure_number": "AA-12-NEF-012NEF001-T-25-2024"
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
	result, err := c.Run(ctx, "comprasmx-buengobierno-gob-mx/get-procedure", sandbase.Params{
		"procedure_number": "AA-12-NEF-012NEF001-T-25-2024",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comprasmx-buengobierno-gob-mx/get-procedure` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted sitio publico detail link, .../sitiopublico/#/sitiopublico/detalle/{uuid}/procedimiento (or /proyecto).  |
| `uuid` | string |  | uuid_procedimiento from a search row (32 hex digits).  |
| `record_type` | string |  | With uuid only; when omitted the procedure view is tried first, then the project view.  |
| `procedure_number` | string |  | Exact procedure number, e.g. AA-12-NEF-012NEF001-T-25-2024, or a PC-... project code.  |

## Details

This API returns the full record of a single Mexican public procurement procedure or call-for-bids project from ComprasMX. It details contracting agencies, legal bases, key milestone dates, line items, awarded contracts, and document metadata. Requests require an exact procedure number, a 32-character hexadecimal procedure UUID, or a ComprasMX public portal detail URL.

### Use cases

- Verify awarded suppliers, contract identifiers, and final amounts for a specific public tender.
- Inspect legal exception justifications and statutory articles applied in direct awards.
- Extract technical line-item requirements, CUCOP product classification codes, and order quantities.
- Audit procurement documentation by tracking file names, annex types, and document upload timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comprasmx-buengobierno-gob-mx/get-procedure" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"procedure_number": "AA-12-NEF-012NEF001-T-25-2024"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `procedure_number` | string | No | Exact procedure number, e.g. AA-12-NEF-012NEF001-T-25-2024, or a PC-... project code. |
| `record_type` | string | No | With uuid only; when omitted the procedure view is tried first, then the project view. |
| `url` | string | No | A pasted sitio publico detail link, .../sitiopublico/#/sitiopublico/detalle/{uuid}/procedimiento (or /proyecto). |
| `uuid` | string | No | uuid_procedimiento from a search row (32 hex digits). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": "012NEF - LABORATORIOS DE BIOLÓGICOS Y REACTIVOS DE MÉXICO, S.A. DE C.V.",
  "award_act_at": null,
  "awards": [
    {
      "amount": 42383.2,
      "amount_with_tax": 42383.2,
      "contract_code": "C-2024-00038948",
      "currency": "MXN",
      "end_date": "2024-12-31T00:00:00",
      "institution": "INSTITUTO DE SEGURIDAD Y SERVICIOS SOCIALES DE LOS TRABAJADORES DEL ESTADO",
      "internal_reference": "240066 ME",
      "joint_participants": [],
      "max_amount": 105923.82,
      "max_amount_with_tax": 105923.82,
      "published_at": "2024-04-10T14:31:00",
      "start_date": "2024-04-02T00:00:00",
      "status": "CONFIRMADA",
      "supplier": "GABAME SA DE CV",
      "title": "25, ADQUISICIÓN DE MEDICAMENTOS E INSUMOS PARA LA SALUD 2024 (GENÉRICOS)."
    }
  ],
  "branch": "12 - SALUD",
  "budget_items": [
    {
      "code": "25301",
      "description": "MEDICINAS Y PRODUCTOS FARMACÉUTICOS"
    }
  ],
  "budget_year": 2024,
  "buyer_unit": "012NEF001 - DIRECCION GENERAL",
  "character": "INTERNACIONAL BAJO LA COBERTURA DE TRATADOS",
  "clarification_meeting_at": null,
  "comments_deadline_at": null,
  "consolidated_purchase": true,
  "contract_documents": [],
  "contract_documents_total": null,
  "contracting_type": "ADQUISICIONES",
  "currency": "PESO MEXICANO",
  "description": "ADQUISICIÓN DE MEDICAMENTOS E INSUMOS PARA LA SALUD 2024 (MEDICAMENTOS GENÉRICOS).",
  "detail_url": "https://comprasmx.buengobierno.gob.mx/sitiopublico/#/sitiopublico/detalle/1766347fe7dd46c89df77ded0f146262/procedimiento",
  "documents": [
    {
      "annex_description": "ANEXO TÉCNICO",
      "annex_number": 1,
      "created_at": "2024-03-26T19:17:07",
      "document_type": "ANEXO TÉCNICO",
      "document_uuid": "2874de18-b1b1-48a6-a4ce-6013fb12733d",
      "file_name": "ANEXOS TEÃ¿ CNICOS FINAL 01.03.24 AD.docx",
      "modified_at": "2024-04-08T06:58:17",
      "size_bytes": 239152
    }
  ],
  "documents_total": 3,
  "emergency": false,
  "estimated_contract_date": null,
  "evaluation_criterion": "BINARIO",
  "exemption_article": "Art. 41 fr. III",
  "exemption_reason": "Pérdidas o costos adicionales, cuantificados y justificados, o entre otros supuestos, se trate de proveedor que tenga contrato vigente adjudicado por licitac...",
  "expediente_code": "E-2024-00029216",
  "languages": [],
  "law": "LEY DE ADQUISICIONES, ARRENDAMIENTOS Y SERVICIOS DEL SECTOR PÚBLICO",
  "line_items": [
    {
      "budget_item": "25301",
      "cucop_code": "25301-4464",
      "cucop_description": "MEDICINAS Y PRODUCTOS FARMACÉUTICOS",
      "description": "BUDESONIDA -FORMOTEROL POLVO CADA GRAMO CONTIENE: BUDESONIDA 180 MG FUMARATO DE FORMOTEROL DIHIDRATADO 5 MG ENVASE CON FRASCO INHALADOR DOSIFICADOR CON 60 DO...",
      "group": "PARTIDA SOLA",
      "max_amount": null,
      "max_quantity": 286004,
      "min_amount": null,
      "min_quantity": 114403,
      "quantity": 114403,
      "unit": "PIEZA"
    }
  ],
  "line_items_total": 73,
  "mipyme_exclusive": false,
  "multi_year": false,
  "observed_at_ms": 1798442593599,
  "open_contract": true,
  "open_contract_type": "Cantidad",
  "opening_at": null,
  "participation_mode": null,
  "procedure_id": 170083,
  "procedure_number": "AA-12-NEF-012NEF001-T-25-2024",
  "procedure_type": "ADJUDICACIÓN DIRECTA",
  "project_code": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `procedure_number` | Official alphanumeric code assigned to the procurement procedure. |
| `agency` | Code and name of the government agency or state enterprise conducting the tender. |
| `awards[].supplier` | Legal company name of the awarded vendor. |
| `awards[].amount` | Base awarded contract amount excluding tax, formatted as a floating-point number. |
| `exemption_article` | Statutory legal reference cited as justification for bypassing open tendering. |
| `line_items[].cucop_code` | Government procurement catalog code (CUCOP) categorizing the requested good or service. |
| `line_items[].max_quantity` | Maximum number of units requested for the given line item. |
| `documents[].document_uuid` | Unique UUID assigned to the annex, technical attachment, or public notice. |
| `detail_url` | Direct URL to view the procedure record on the ComprasMX public portal. |

### Notes

- You can identify the target record using `procedure_number`, `uuid`, or `url`; invalid or missing identifiers result in a not_found response.
- Procedure UUIDs can be retrieved via [comprasmx-buengobierno-gob-mx/search-procedures](search-procedures.md).
- Attached files cannot be directly downloaded via this API due to portal CAPTCHAs, but file metadata and the portal link are provided.
- Data comes from ComprasMX and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comprasmx-buengobierno-gob-mx/get-procedure.json`](../../../catalog/models/comprasmx-buengobierno-gob-mx/get-procedure.json) · Store page: https://www.sandbase.ai/model/comprasmx-buengobierno-gob-mx/get-procedure
