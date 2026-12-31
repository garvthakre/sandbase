# Brazil Federal Legislation Code Directory API: pricing, parameters and code examples

`planalto-gov-br/list-codes` · data API · Brazil Federal Legislation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brazil-federal-legislation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=planalto-gov-br%2Flist-codes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding the official URL and act reference for a major Brazilian federal code before fetching its text with get_statute.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=planalto-gov-br%2Flist-codes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=planalto-gov-br%2Flist-codes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "planalto-gov-br/list-codes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('planalto-gov-br/list-codes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("planalto-gov-br/list-codes", {});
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
	result, err := c.Run(ctx, "planalto-gov-br/list-codes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/planalto-gov-br/list-codes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of codes to return (default 50).  |
| `query` | string |  | Optional accent-insensitive substring filter on code name or statute reference (e.g. 'Civil', 'Consumidor', 'Penal', 'CLT').  |

## Details

This API returns a directory of Brazil's official federal codes with their statutory act references and canonical planalto.gov.br links. It accepts an optional text query to filter by code name or act identifier, along with an optional result limit.

### Use cases

- Locating the official planalto.gov.br URL for a federal code prior to extracting its text.
- Searching for specific statutory codes like the Código Civil or CLT using accent-insensitive keywords.
- Cataloging the formal act references, numbers, and enactment dates of primary Brazilian legislation.
- Populating legal research tools with an authoritative directory of Brazilian federal codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/planalto-gov-br/list-codes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of codes to return (default 50). |
| `query` | string | No | Optional accent-insensitive substring filter on code name or statute reference (e.g. 'Civil', 'Consumidor', 'Penal', 'CLT'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "act_reference": "Lei nº 556, 25.6.1850",
      "name": "Código Comercial",
      "url": "https://www.planalto.gov.br/ccivil_03/Leis/L0556-1850.htm"
    }
  ],
  "source_url": "https://www.planalto.gov.br/ccivil_03/Codigos/quadro_cod.htm",
  "total": 23
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of federal code entries matching the query parameters. |
| `items[].act_reference` | Official statute type, number, and enactment date (for example, 'Lei nº 10.406, 10.1.2002'). |
| `items[].name` | Standard legal name of the code in Portuguese. |
| `items[].url` | Direct URL to the canonical statute document on planalto.gov.br. |
| `source_url` | URL of the official index page on planalto.gov.br where the codes were cataloged. |
| `total` | Total count of federal codes matching the request criteria. |

### Notes

- The query parameter performs an accent-insensitive substring search across both the code title and its act reference string.
- Results default to a maximum limit of 50 items if the limit parameter is omitted.
- URLs from items[].url can be supplied to [planalto-gov-br/get-statute](get-statute.md) to fetch the underlying legislative text.
- Data comes from Brazil Federal Legislation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/planalto-gov-br/list-codes.json`](../../../catalog/models/planalto-gov-br/list-codes.json) · Store page: https://www.sandbase.ai/model/planalto-gov-br/list-codes
