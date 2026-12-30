# TJSP e-SAJ case records Get Case Movements API: pricing, parameters and code examples

`esaj-tjsp-jus-br/get-case-movements` · data API · TJSP e-SAJ case records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tjsp-e-saj-case-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=esaj-tjsp-jus-br%2Fget-case-movements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For the procedural history of a case found with search_cases or get_case.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=esaj-tjsp-jus-br%2Fget-case-movements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=esaj-tjsp-jus-br%2Fget-case-movements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "esaj-tjsp-jus-br/get-case-movements", "codigo": "1H0010UBT0000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('esaj-tjsp-jus-br/get-case-movements', {'codigo': '1H0010UBT0000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("esaj-tjsp-jus-br/get-case-movements", {
  "codigo": "1H0010UBT0000"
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
	result, err := c.Run(ctx, "esaj-tjsp-jus-br/get-case-movements", sandbase.Params{
		"codigo": "1H0010UBT0000",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/esaj-tjsp-jus-br/get-case-movements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `foro` | number |  | processo.foro for a first-instance codigo. Optional.  |
| `codigo` | string | yes | processo.codigo from search_cases or get_case. Pattern: ^[A-Za-z0-9]{13}$.  |
| `cursor` | string |  | next_cursor from the previous page. Pattern: ^[A-Za-z0-9_=-]+$.  |
| `instance` | string |  | Instance.  |

## Details

This API retrieves the docket history (movimentações) of a public court case from the Court of Justice of São Paulo (TJSP) e-SAJ system, listed from newest to oldest. It returns movement dates, titles, descriptive notes, and linked document identifiers. Requests require the 13-character internal case identifier (codigo), with optional cursor parameters for pagination.

### Use cases

- Tracking new filings, rulings, and procedural steps on active litigation.
- Auditing the chronological timeline and milestone dates of a lawsuit.
- Identifying when specific submissions occur, such as contestations or replies.
- Powering notification systems that trigger alerts when a monitored case advances.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/esaj-tjsp-jus-br/get-case-movements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"codigo": "1H0010UBT0000"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `codigo` | string | Yes | processo.codigo from search_cases or get_case. Pattern: ^[A-Za-z0-9]{13}$. |
| `cursor` | string | No | next_cursor from the previous page. Pattern: ^[A-Za-z0-9_=-]+$. |
| `foro` | number | No | processo.foro for a first-instance codigo. Optional. |
| `instance` | string | No | Instance. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "case_number": "1109832-78.2026.8.26.0053",
  "codigo": "1H0010UBT0000",
  "instance": "first",
  "movements": [
    {
      "date": "2026-11-26",
      "description": null,
      "document_id": null,
      "title": "Conclusos para Decisão"
    }
  ],
  "next_cursor": "e6LKVsFnFrhAwBBqvgJgh39XNcVPljkg5H081EazBhLFWdb0cJHM764onkXgB35vhCqYu_kjgsMi6rsbiL17y6Xb_Dtbjnaz",
  "observed_at_ms": 1798473261248,
  "url": "https://esaj.tjsp.jus.br/cpopg/carregarMovimentacoesAjax.do?processo.codigo=1H0010UBT0000"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_number` | Standard CNJ format lawsuit number. |
| `codigo` | 13-character alphanumeric internal case identifier used by e-SAJ. |
| `instance` | Judicial instance of the lawsuit, such as 'first'. |
| `movements[]` | List of case movement records ordered from newest to oldest. |
| `movements[].date` | Date the movement was recorded, in YYYY-MM-DD format. |
| `movements[].title` | Standardized title or classification of the docket action. |
| `movements[].description` | Supplementary text, protocol details, or petition descriptions, or null if none. |
| `movements[].document_id` | Internal identifier for an attached document linked to the movement, or null if absent. |
| `next_cursor` | Opaque keyset cursor string used to load the next page of older movements, or null on the last page. |
| `observed_at_ms` | Timestamp in milliseconds when the records were queried. |

### Notes

- To paginate through the complete history, pass the returned `next_cursor` value into the `cursor` parameter of the next request until it evaluates to null.
- Obtain the required 13-character `codigo` using esaj-tjsp-jus-br/search-cases or [esaj-tjsp-jus-br/get-case](get-case.md).
- Although `document_id` reports attached file identifiers, the underlying document files are not downloaded.
- Data comes from TJSP e-SAJ case records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/esaj-tjsp-jus-br/get-case-movements.json`](../../../catalog/models/esaj-tjsp-jus-br/get-case-movements.json) · Store page: https://www.sandbase.ai/model/esaj-tjsp-jus-br/get-case-movements
