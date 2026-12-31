# DIAN Colombia Tax Regulations and Decrees API: pricing, parameters and code examples

`dian-gov/list-normativa` · data API · DIAN Colombia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dian-colombia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dian-gov%2Flist-normativa#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding recent Colombian DIAN tax and customs resolutions, decrees, and official PDF links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dian-gov%2Flist-normativa#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dian-gov%2Flist-normativa#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dian-gov/list-normativa"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dian-gov/list-normativa', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dian-gov/list-normativa", {});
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
	result, err := c.Run(ctx, "dian-gov/list-normativa", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dian-gov/list-normativa` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional 4-digit year filter (e.g. 2026).  |
| `limit` | number |  | Maximum items to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title, description, type, or file name (e.g. aduanero, factura, renta).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API retrieves tax and customs regulations published by Colombia's DIAN, sorted newest first. It returns metadata such as regulation type, number, issue date, summary description, and direct links to official PDF files. Requests can optionally filter results by year and keyword, and accept pagination parameters.

### Use cases

- Track newly issued DIAN tax resolutions and decrees for corporate compliance monitoring.
- Search historical customs regulations by keyword to retrieve relevant legal references.
- Download official PDF documents directly using the provided publication URLs.
- Filter official administrative rulings by year to audit regulatory changes over specific reporting periods.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dian-gov/list-normativa" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title, description, type, or file name (e.g. aduanero, factura, renta). |
| `year` | number | No | Optional 4-digit year filter (e.g. 2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "description": "Por la cual se se prorroga trabajo en casa temporal a unos servidores públicos y se da por terminada a otros de la Dirección Seccional de Impuestos y Aduanas...",
      "document_url": "https://www.dian.gov.co/normatividad/Normatividad/Resolucion-002531-24-12-2026.pdf",
      "file_name": "Resolucion-002531-24-12-2026.pdf",
      "id": 6268,
      "issue_date": "2026-12-24",
      "norm_number": "2531",
      "norm_type": "Resolución",
      "title": "Resolución 002531 de 2026",
      "year": 2026
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://www.dian.gov.co/normatividad/_api/web/lists/getbytitle('Normas')/items?$top=100&$orderby=Id%20desc&$expand=File&$select=Id,Title,NumeroNorma,TipoDeNo...",
  "total": 100
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | Number of regulation records returned in the current response. |
| `items[].id` | Unique internal identifier for the regulation record. |
| `items[].title` | Official title of the regulation, including its type, number, and year. |
| `items[].norm_type` | Classification of the legal rule, such as Resolución or Decreto. |
| `items[].norm_number` | Official rule number as a string. |
| `items[].year` | Four-digit calendar year associated with the regulation. |
| `items[].issue_date` | Publication or issue date formatted as YYYY-MM-DD. |
| `items[].description` | Summary description of the regulation's purpose or legal scope. |
| `items[].document_url` | Direct URL to download the official PDF document from the DIAN portal. |
| `total` | Total number of available records matching the query criteria. |

### Notes

- Pagination is controlled using 'limit' (default 25, maximum 100) and zero-based 'offset'.
- The 'query' parameter performs a case-insensitive search across titles, descriptions, norm types, and file names.
- The 'year' filter accepts a four-digit integer to restrict results to a single calendar year.
- To review proposed legal rules prior to official publication, use [dian-gov/list-draft-regulations](list-draft-regulations.md).
- Data comes from DIAN Colombia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dian-gov/list-normativa.json`](../../../catalog/models/dian-gov/list-normativa.json) · Store page: https://www.sandbase.ai/model/dian-gov/list-normativa
