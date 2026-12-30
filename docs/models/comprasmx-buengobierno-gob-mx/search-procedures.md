# ComprasMX Search Procedures API: pricing, parameters and code examples

`comprasmx-buengobierno-gob-mx/search-procedures` · data API · ComprasMX · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comprasmx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comprasmx-buengobierno-gob-mx%2Fsearch-procedures#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Mexican federal procurement procedures and draft tenders by keyword, agency ID, status, and date to get paginated metadata and match counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comprasmx-buengobierno-gob-mx%2Fsearch-procedures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comprasmx-buengobierno-gob-mx%2Fsearch-procedures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comprasmx-buengobierno-gob-mx/search-procedures", "keyword": "MEDICAMENTOS", "page": 1, "page_size": 10, "record_type": "procedure"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comprasmx-buengobierno-gob-mx/search-procedures', {'keyword': 'MEDICAMENTOS', 'page': 1, 'page_size': 10, 'record_type': 'procedure'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comprasmx-buengobierno-gob-mx/search-procedures", {
  "keyword": "MEDICAMENTOS",
  "page": 1,
  "page_size": 10,
  "record_type": "procedure"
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
	result, err := c.Run(ctx, "comprasmx-buengobierno-gob-mx/search-procedures", sandbase.Params{
		"keyword": "MEDICAMENTOS",
		"page": 1,
		"page_size": 10,
		"record_type": "procedure",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comprasmx-buengobierno-gob-mx/search-procedures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `law` | string |  | Governing law: LAASSP goods and services, LOPSRM public works, LAPP public-private partnerships, CREDEX external credit, CEEP contracts between public entities.  |
| `page` | number |  | Page.  |
| `sort` | string |  | newest_first: by expediente code, newest first (stable paging). opening_soonest: by proposal opening date, meant for stage=open.  |
| `stage` | string |  | The site's tabs: open = vigentes, in_progress = en proceso, concluded = adjudicados, cancelados, desiertos.  |
| `cursor` | string |  | continuation cursor from a previous page (the next page number).  |
| `keyword` | string |  | Words in the procedure name (the site's Nombre filter; uppercased, every word must appear).  |
| `statuses` | array |  | Exact estatus_alterno values.  |
| `character` | string |  | Character.  |
| `page_size` | number |  | Page size.  |
| `agency_ids` | array |  | id_dependencia values from list_agencies (dependencia or entidad).  |
| `opening_to` | string |  | Proposal opening date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `record_type` | string |  | procedure: contracting procedures. project: proyectos de convocatoria (draft calls open for public comments).  |
| `opening_from` | string |  | Proposal opening date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `published_to` | string |  | YYYY-MM-DD, inclusive. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `published_from` | string |  | YYYY-MM-DD, inclusive. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `expediente_code` | string |  | Expediente code, e.g. E-2024-00029216.  |
| `procedure_number` | string |  | Procedure number or a fragment of it.  |

## Details

This API searches Mexican federal government procurement procedures and draft call-for-bids projects listed on ComprasMX. It accepts filters including keywords, procedure numbers, agency identifiers, publication and opening dates, legal frameworks, stages, and status codes. Results return sorted, paginated metadata for matching procedures alongside a total match count.

### Use cases

- Find active healthcare and medicine tenders across federal agencies like IMSS or SEDENA.
- Track newly published direct awards and public bidding procedures using date-range filters.
- Monitor upcoming proposal opening deadlines for specific contracting types and legal frameworks.
- Retrieve procedure UUIDs to look up detailed bidding documents and award notices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comprasmx-buengobierno-gob-mx/search-procedures" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "MEDICAMENTOS", "page": 1, "page_size": 10, "record_type": "procedure"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_ids` | array<number> | No | id_dependencia values from list_agencies (dependencia or entidad). |
| `character` | string | No | Character. |
| `cursor` | string | No | continuation cursor from a previous page (the next page number). |
| `expediente_code` | string | No | Expediente code, e.g. E-2024-00029216. |
| `keyword` | string | No | Words in the procedure name (the site's Nombre filter; uppercased, every word must appear). |
| `law` | string | No | Governing law: LAASSP goods and services, LOPSRM public works, LAPP public-private partnerships, CREDEX external credit, CEEP contracts between public entities. |
| `opening_from` | string | No | Proposal opening date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `opening_to` | string | No | Proposal opening date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `procedure_number` | string | No | Procedure number or a fragment of it. |
| `published_from` | string | No | YYYY-MM-DD, inclusive. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `published_to` | string | No | YYYY-MM-DD, inclusive. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `record_type` | string | No | procedure: contracting procedures. project: proyectos de convocatoria (draft calls open for public comments). |
| `sort` | string | No | newest_first: by expediente code, newest first (stable paging). opening_soonest: by proposal opening date, meant for stage=open. |
| `stage` | string | No | The site's tabs: open = vigentes, in_progress = en proceso, concluded = adjudicados, cancelados, desiertos. |
| `statuses` | array<string> | No | Exact estatus_alterno values. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "has_next": true,
  "observed_at_ms": 1798442595035,
  "page": 1,
  "page_size": 10,
  "results": [
    {
      "agency_acronym": "INM",
      "buyer_unit": "004K00001 - DIRECCIÓN GENERAL DE ADMINISTRACIÓN",
      "character": "NACIONAL",
      "clarification_meeting_at": null,
      "comments_deadline_at": null,
      "contracting_type": "ADQUISICIONES",
      "detail_url": "https://comprasmx.buengobierno.gob.mx/sitiopublico/#/sitiopublico/detalle/bed546cb8f7c451e964f007cab736c81/procedimiento",
      "expediente_code": "E-2026-00138395",
      "opening_at": null,
      "procedure_id": 528321,
      "procedure_number": "AA-04-K00-004K00001-N-24-2027",
      "procedure_type": "ADJUDICACIÓN DIRECTA",
      "record_type": "procedure",
      "state": "CIUDAD DE MÉXICO",
      "status": "POR CONFIRMAR",
      "title": "ADQUISICIÓN DE MEDICAMENTOS Y MATERIAL DE CURACIÓN CHIAPAS",
      "uuid": "bed546cb8f7c451e964f007cab736c81"
    }
  ],
  "sort": "newest_first",
  "source_url": "https://comprasmx.buengobierno.gob.mx/sitiopublico/",
  "time_zone": "America/Mexico_City",
  "total": 5943
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of procurement records that match the query parameters across all pages. |
| `page` | Current page number of the returned result set. |
| `has_next` | Boolean indicator showing whether additional pages of results are available. |
| `results[].uuid` | Unique hex identifier for the procedure, used to fetch full documents and award details. |
| `results[].expediente_code` | Official file identifier for the contracting procedure, such as E-2026-00138395. |
| `results[].procedure_number` | Official procurement procedure code assigned by the contracting entity. |
| `results[].agency_acronym` | Short acronym of the government agency or entity managing the procurement, such as SEDENA or INM. |
| `results[].status` | Current operational status of the procedure, such as VIGENTE or POR CONFIRMAR. |
| `results[].opening_at` | Date and time when proposals are scheduled to be opened, expressed in ISO 8601 format in America/Mexico_City local time. |
| `results[].detail_url` | Public web URL to view the procedure directly on the ComprasMX portal. |

### Notes

- Agency IDs required for the `agency_ids` parameter can be retrieved from [comprasmx-buengobierno-gob-mx/list-agencies](list-agencies.md), and each result's `uuid` can be queried in [comprasmx-buengobierno-gob-mx/get-procedure](get-procedure.md) for awards and files.
- All date and time fields use Mexico City local time (`America/Mexico_City`), and date input filters (`published_from`, `published_to`, `opening_from`, `opening_to`) must be formatted as `YYYY-MM-DD`.
- Pagination supports up to 100 rows per page using either numeric `page` offsets or the `cursor` string from a prior response; searches with no matches return an empty `results` array rather than an error.
- Data comes from ComprasMX and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comprasmx-buengobierno-gob-mx/search-procedures.json`](../../../catalog/models/comprasmx-buengobierno-gob-mx/search-procedures.json) · Store page: https://www.sandbase.ai/model/comprasmx-buengobierno-gob-mx/search-procedures
