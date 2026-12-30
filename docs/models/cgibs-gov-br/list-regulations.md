# Comite Gestor do IBS List Regulations API: pricing, parameters and code examples

`cgibs-gov-br/list-regulations` · data API · Comite Gestor do IBS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comite-gestor-do-ibs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cgibs-gov-br%2Flist-regulations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving official CGIBS resolutions regulating Brazil's Imposto sobre Bens e Servicos (IBS).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cgibs-gov-br%2Flist-regulations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cgibs-gov-br%2Flist-regulations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cgibs-gov-br/list-regulations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cgibs-gov-br/list-regulations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cgibs-gov-br/list-regulations", {});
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
	result, err := c.Run(ctx, "cgibs-gov-br/list-regulations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cgibs-gov-br/list-regulations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum regulations to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive title or description filter.  |

## Details

This API retrieves official regulations, joint ordinances, and resolutions published by the Comitê Gestor do IBS (CGIBS) concerning Brazil's Imposto sobre Bens e Serviços (IBS). It accepts optional parameters to limit the number of returned records and search across regulation titles and descriptions. Each entry includes metadata, document descriptions, and direct links to official PDF files.

### Use cases

- Auditing changes and amendments to the general IBS regulations.
- Downloading official CGIBS resolution PDFs for internal legal document repositories.
- Tracking joint normative publications issued between the Ministry of Finance and CGIBS.
- Filtering tax regulatory updates by specific keywords or subject matters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cgibs-gov-br/list-regulations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum regulations to return (default 25, max 100). |
| `query` | string | No | Optional case-insensitive title or description filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 4,
  "items": [
    {
      "description": "Regulamenta o Imposto sobre Bens e Serviços (IBS) e dá outras providências. Publicado e disponibilizado no site do CGIBS em 30/04/2026",
      "document_label": "Res CGIBS N 6, 30 abr 2026 Regulamenta o IBS (.pdf 2,76 MBytes)",
      "pdf_url": "https://www.cgibs.gov.br/upload/arquivos/202604/30084927-res-cgibs-n-6-30-abr-2026-regulamenta-o-ibs.pdf",
      "title": "RESOLUÇÃO CGIBS Nº 6, DE 30 DE ABRIL DE 2026"
    }
  ],
  "source_url": "https://www.cgibs.gov.br/regulamentos",
  "total": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of regulation items included in the current response. |
| `total` | The total number of regulations matching the criteria. |
| `source_url` | The official CGIBS portal URL where these regulations are hosted. |
| `items[]` | List of regulation records returned by the query. |
| `items[].title` | The formal title and identifier of the regulation or resolution. |
| `items[].description` | Summary text explaining the regulatory scope, publication date, and purpose. |
| `items[].document_label` | Document file description, typically including file type and file size. |
| `items[].pdf_url` | Direct HTTPS URL to download the regulation's original PDF document. |

### Notes

- The 'limit' parameter defaults to 25 and accepts values up to 100.
- The 'query' parameter performs a case-insensitive search matching against regulation titles and descriptions.
- To search general ministry directives and internal acts, use [cgibs-gov-br/list-ordinances](list-ordinances.md).
- Data comes from Comite Gestor do IBS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cgibs-gov-br/list-regulations.json`](../../../catalog/models/cgibs-gov-br/list-regulations.json) · Store page: https://www.sandbase.ai/model/cgibs-gov-br/list-regulations
