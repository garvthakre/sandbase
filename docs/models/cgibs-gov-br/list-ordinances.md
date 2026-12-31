# Comite Gestor do IBS Administrative Ordinances API: pricing, parameters and code examples

`cgibs-gov-br/list-ordinances` · data API · Comite Gestor do IBS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comite-gestor-do-ibs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cgibs-gov-br%2Flist-ordinances#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking CGIBS administrative ordinances, appointments, and governance decisions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cgibs-gov-br%2Flist-ordinances#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cgibs-gov-br%2Flist-ordinances#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cgibs-gov-br/list-ordinances"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cgibs-gov-br/list-ordinances', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cgibs-gov-br/list-ordinances", {});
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
	result, err := c.Run(ctx, "cgibs-gov-br/list-ordinances", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cgibs-gov-br/list-ordinances` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum ordinances to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive title or description filter.  |

## Details

This API lists official administrative ordinances (portarias) published by the Comitê Gestor do Imposto sobre Bens e Serviços (CGIBS). It returns ordinance titles, summaries, publication metadata, and direct download links to the original PDF documents. Requests accept optional parameters to limit the number of returned records or filter results by text queries.

### Use cases

- Track new administrative appointments and council member elections within the CGIBS governance structure.
- Download official PDF copies of tax authority working group mandates and temporary commissions.
- Search through historical ordinances to identify revoked or active administrative decrees.
- Monitor governance updates and official procedural directives issued for the Imposto sobre Bens e Serviços.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cgibs-gov-br/list-ordinances" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum ordinances to return (default 25, max 100). |
| `query` | string | No | Optional case-insensitive title or description filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 13,
  "items": [
    {
      "description": "Torna pública a eleição e dá posse aos membros da Presidência do Conselho Superior do Comitê Gestor do Imposto sobre Bens e Serviços – CGIBS. Publicada e dis...",
      "document_label": "Portaria CGIBS nº 1 2026 (.pdf 587,21 KBytes)",
      "pdf_url": "https://www.cgibs.gov.br/upload/arquivos/202605/18155850-portaria-cgibs-n-1-2026.pdf",
      "title": "PORTARIA Nº 01/2026"
    }
  ],
  "source_url": "https://www.cgibs.gov.br/portarias",
  "total": 13
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of ordinance items included in the current response. |
| `total` | The total number of ordinances matching the criteria. |
| `source_url` | The canonical URL of the official webpage where the ordinances are published. |
| `items[]` | List of individual ordinance records returned by the query. |
| `items[].title` | The official identification and numbering of the ordinance, including revocation notes when applicable. |
| `items[].description` | A summary or opening text describing the subject and scope of the ordinance. |
| `items[].document_label` | The display label of the document, typically including the document name, file type, and file size in kilobytes. |
| `items[].pdf_url` | Direct HTTPS URL to download the full ordinance text as a PDF file. |

### Notes

- The `limit` parameter defaults to 25 and has a maximum allowed value of 100.
- The `query` parameter performs a case-insensitive search against both the title and description fields.
- To retrieve broader regulatory acts beyond administrative ordinances, use the [cgibs-gov-br/list-regulations](list-regulations.md) endpoint.
- Data comes from Comite Gestor do IBS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cgibs-gov-br/list-ordinances.json`](../../../catalog/models/cgibs-gov-br/list-ordinances.json) · Store page: https://www.sandbase.ai/model/cgibs-gov-br/list-ordinances
