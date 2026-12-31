# DIAN Colombia Tax and Economic Indicators API: pricing, parameters and code examples

`dian-gov/list-indicators` · data API · DIAN Colombia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dian-colombia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dian-gov%2Flist-indicators#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking the current official Colombian UVT (Unidad de Valor Tributario) and other DIAN economic/tax indicators.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dian-gov%2Flist-indicators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dian-gov%2Flist-indicators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dian-gov/list-indicators"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dian-gov/list-indicators', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dian-gov/list-indicators", {});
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
	result, err := c.Run(ctx, "dian-gov/list-indicators", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dian-gov/list-indicators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter matched against indicator title, subtitle, or description (e.g. UVT).  |

## Details

Returns official Colombian economic and tax reference indicators published by DIAN, including the Unidad de Valor Tributario (UVT), exchange rates, and statutory interest rates. It accepts an optional case-insensitive search string to filter indicators by title, subtitle, or description.

### Use cases

- Retrieving the current official UVT value in COP for Colombian tax calculation engines.
- Looking up the legal resolution URL and effective year associated with the active UVT rate.
- Monitoring the official default interest rate (Tasa de Interés Moratorio) for late tax filings.
- Checking reference indicators like the representative market exchange rate (TRM) cited by DIAN.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dian-gov/list-indicators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter matched against indicator title, subtitle, or description (e.g. UVT). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 4,
  "items": [
    {
      "id": 1,
      "modified_at": "2026-01-14T12:54:54Z",
      "more_url": "https://www.dian.gov.co/normatividad/Normatividad/Resoluci%C3%B3n%20000238%20de%2015-12-2025.Pdf",
      "note": "El valor tuvo un incremento del 5,17% frente al valor de la UVT vigente para el 2025 (COP$49.799).",
      "subtitle": "UVT 2026",
      "summary": "De acuerdo con lo previsto en la Resolución 000238 del 15 de diciembre de 2025, el valor de la UVT para el 2026 es de:",
      "title": "UVT (Unidad de Valor Tributario)",
      "value": "COP $52.374"
    }
  ],
  "source_url": "https://www.dian.gov.co/_api/web/lists/getbytitle('IndicadoresEconomicos')/items?$select=Id,Title,Subtitulo,CantidadAMostrar,ParrafoInicial,ParrafoFinal,VerM...",
  "total": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | Number of indicator items returned in the current response payload. |
| `total` | Total count of matching indicator items available. |
| `items[].id` | Unique integer identifier for the indicator entry. |
| `items[].title` | Official name or category of the indicator, such as 'UVT (Unidad de Valor Tributario)'. |
| `items[].subtitle` | Specific subtitle or label specifying the indicator variant or applicable year. |
| `items[].value` | Current value of the indicator as a formatted string with currency or percentage symbols. |
| `items[].summary` | Text explaining the legal context, administrative resolution, or calculation basis for the value. |
| `items[].note` | Supplementary details, comparative changes, or legal statutes governing the indicator. |
| `items[].more_url` | URL pointing to the official PDF resolution or DIAN reference webpage for the indicator. |
| `items[].modified_at` | Timestamp indicating when the record was last updated, in ISO 8601 UTC format. |

### Notes

- The optional query parameter performs a case-insensitive search across title, subtitle, and description fields.
- To look up the underlying legal resolutions referenced in items[].more_url, consult [dian-gov/list-normativa](list-normativa.md).
- Data comes from DIAN Colombia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dian-gov/list-indicators.json`](../../../catalog/models/dian-gov/list-indicators.json) · Store page: https://www.sandbase.ai/model/dian-gov/list-indicators
