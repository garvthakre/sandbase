# DIAN Colombia List Draft Regulations API: pricing, parameters and code examples

`dian-gov/list-draft-regulations` · data API · DIAN Colombia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dian-colombia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dian-gov%2Flist-draft-regulations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring upcoming Colombian tax and customs regulatory proposals published by DIAN for public consultation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dian-gov%2Flist-draft-regulations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dian-gov%2Flist-draft-regulations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dian-gov/list-draft-regulations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dian-gov/list-draft-regulations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dian-gov/list-draft-regulations", {});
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
	result, err := c.Run(ctx, "dian-gov/list-draft-regulations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dian-gov/list-draft-regulations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional 4-digit year filter (e.g. 2026).  |
| `limit` | number |  | Maximum draft regulations to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title, description, or file name.  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API lists and searches draft regulations (Proyectos de normas) published by Colombia's tax and customs authority (DIAN) for public comment, ordered with the newest first. All parameters are optional, allowing requests to filter by keyword or four-digit year and paginate through matching records.

### Use cases

- Track public consultation periods for proposed changes to Colombian customs and tax procedures.
- Retrieve direct URLs to official draft PDFs and attachment ZIP archives for internal legal analysis.
- Search proposed regulatory texts by specific topic keywords to alert compliance teams to upcoming obligations.
- Filter proposed regulations by release year to audit historical public comment windows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dian-gov/list-draft-regulations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum draft regulations to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title, description, or file name. |
| `year` | number | No | Optional 4-digit year filter (e.g. 2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "comment_end_date": "2027-01-02",
      "comment_start_date": "2026-12-23",
      "description": "Por la cual se establecen los lineamientos para el uso de los recursos y servicios tecnológicos de la Unidad Administrativa Especial Dirección de Impuestos y...",
      "document_url": "https://www.dian.gov.co/normatividad/Proyectosnormas/Proyecto-Resolucion-000000-de-23-12-2026.pdf",
      "file_name": "Proyecto-Resolucion-000000-de-23-12-2026.pdf",
      "id": 1848,
      "issue_date": "2026-12-23",
      "title": "Proyecto Resolución 000000 de 2026",
      "year": 2026
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://www.dian.gov.co/normatividad/_api/web/lists/getbytitle('Proyectos%20de%20normas')/items?$top=100&$orderby=Id%20desc&$expand=File&$select=Id,Title,Ani...",
  "total": 100
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique integer identifier for the draft regulation record. |
| `items[].title` | Official title or label of the draft regulation or attachment. |
| `items[].description` | Text summary explaining the scope and purpose of the proposed regulatory measure. |
| `items[].issue_date` | Publication date of the draft regulation formatted as YYYY-MM-DD. |
| `items[].comment_start_date` | Opening date of the public comment submission window formatted as YYYY-MM-DD. |
| `items[].comment_end_date` | Closing date for the public comment submission window formatted as YYYY-MM-DD. |
| `items[].document_url` | Direct HTTPS link to the downloadable document file, such as a PDF or ZIP archive. |
| `items[].file_name` | Original filename of the linked draft document or attachment. |
| `items[].year` | Four-digit calendar year associated with the draft regulation. |
| `total` | Total count of records matching the query before applying pagination limits. |

### Notes

- Pagination is handled via zero-based `offset` and `limit`, returning up to 100 items per request (defaulting to 25).
- The optional `query` parameter searches case-insensitively across the title, description, and file name fields.
- To search enacted tax laws, resolutions, and decrees instead of open proposals, use [dian-gov/list-normativa](list-normativa.md).
- Data comes from DIAN Colombia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dian-gov/list-draft-regulations.json`](../../../catalog/models/dian-gov/list-draft-regulations.json) · Store page: https://www.sandbase.ai/model/dian-gov/list-draft-regulations
