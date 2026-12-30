# BOE (Boletín Oficial del Estado) List Legislation API: pricing, parameters and code examples

`boe-es/list-legislation` · data API · BOE (Boletín Oficial del Estado) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boe-bolet-n-oficial-del-estado.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boe-es%2Flist-legislation#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing or paginating consolidated Spanish laws updated within a date window.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boe-es%2Flist-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boe-es%2Flist-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boe-es/list-legislation"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boe-es/list-legislation', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boe-es/list-legislation", {});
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
	result, err := c.Run(ctx, "boe-es/list-legislation", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boe-es/list-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | End change date in YYYYMMDD format. Pattern: ^[0-9]{8}$.  |
| `from` | string |  | Start change date in YYYYMMDD format. Pattern: ^[0-9]{8}$.  |
| `limit` | number |  | Maximum records to return (default 50, max 200).  |
| `offset` | number |  | Zero-based offset (default 0).  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API retrieves a list of consolidated Spanish legal acts published in the Boletín Oficial del Estado (BOE). It supports filtering records by modification date ranges and navigating through results using pagination parameters. All request parameters are optional.

### Use cases

- Auditing Spanish statutory changes updated within a specific date range.
- Building an automated synchronization pipeline for national legislative texts.
- Cataloging regulatory acts by government department and legal rank.
- Retrieving European Legislation Identifier (ELI) URLs for Spanish legal norms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boe-es/list-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `from` | string | No | Start change date in YYYYMMDD format. Pattern: ^[0-9]{8}$. |
| `limit` | number | No | Maximum records to return (default 50, max 200). |
| `offset` | number | No | Zero-based offset (default 0). |
| `to` | string | No | End change date in YYYYMMDD format. Pattern: ^[0-9]{8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "consolidation_status": "Finalizado",
      "department": "Ministerio de Cultura",
      "disposition_date": "19870410",
      "effective_date": "19870514",
      "gazette": "Boletín Oficial del Estado",
      "id": "BOE-A-1987-11621",
      "official_number": "620/1987",
      "publication_date": "19870513",
      "rank": "Real Decreto",
      "scope": "Estatal",
      "title": "Real Decreto 620/1987, de 10 de abril, por el que se aprueba el Reglamento de Museos de Titularidad Estatal y del Sistema Español de Museos.",
      "updated_at": "20261226T231002Z",
      "url_eli": "https://www.boe.es/eli/es/rd/1987/04/10/620",
      "url_html": "https://www.boe.es/buscar/act.php?id=BOE-A-1987-11621"
    }
  ],
  "limit": 50,
  "offset": 0,
  "source_url": "https://www.boe.es/datosabiertos/api/legislacion-consolidada?limit=50&offset=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | The unique official identifier for the legal act in the BOE, such as BOE-A-1987-11621. |
| `items[].title` | The full official title and description of the legislative act. |
| `items[].department` | The issuing government ministry or public agency. |
| `items[].rank` | The legal classification or status of the act, such as Real Decreto or Circular. |
| `items[].publication_date` | The date the act was published in the gazette, formatted as YYYYMMDD. |
| `items[].effective_date` | The date the legislation entered into force, formatted as YYYYMMDD. |
| `items[].updated_at` | The timestamp indicating when the consolidated record was last updated, in UTC ISO 8601 compact format. |
| `items[].url_eli` | The permanent URI following the European Legislation Identifier standard. |
| `limit` | The maximum number of records requested to return per page. |
| `offset` | The zero-based index of the first record returned in the results. |

### Notes

- Date filters `from` and `to` require an 8-digit string in `YYYYMMDD` format.
- Pagination can be controlled via `offset` and `limit` (defaulting to 50, with a maximum of 200), or via the opaque `continuation` token.
- To retrieve the full content or specific provisions of an identified act, use [boe-es/get-legislation](get-legislation.md).
- Data comes from BOE (Boletín Oficial del Estado) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boe-es/list-legislation.json`](../../../catalog/models/boe-es/list-legislation.json) · Store page: https://www.sandbase.ai/model/boe-es/list-legislation
