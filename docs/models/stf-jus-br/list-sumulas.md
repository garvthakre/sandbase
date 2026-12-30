# Brazil Supreme Federal Court List Sumulas API: pricing, parameters and code examples

`stf-jus-br/list-sumulas` · data API · Brazil Supreme Federal Court · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brazil-supreme-federal-court.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stf-jus-br%2Flist-sumulas#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving binding precedents (Sumulas Vinculantes) or general STF Sumulas by topic or recency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stf-jus-br%2Flist-sumulas#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stf-jus-br%2Flist-sumulas#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stf-jus-br/list-sumulas"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stf-jus-br/list-sumulas', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stf-jus-br/list-sumulas", {});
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
	result, err := c.Run(ctx, "stf-jus-br/list-sumulas", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stf-jus-br/list-sumulas` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum sumulas per page (default 10).  |
| `query` | string |  | Optional keyword filter across sumula text and title.  |
| `binding_only` | boolean |  | When true, return only Sumulas Vinculantes (binding precedents).  |

## Details

This API retrieves precedents from Brazil's Supreme Federal Court (STF), including standard Súmulas and binding Súmulas Vinculantes. It supports optional text searches across titles and summaries, pagination parameters, and a filter to restrict results to binding decisions.

### Use cases

- Checking whether a specific constitutional issue is governed by an active Súmula Vinculante.
- Searching STF case precedent texts by keyword to support legal research and briefs.
- Monitoring recently decided or published court summaries by tracking judgment dates.
- Displaying indexed Supreme Court jurisprudence links and metadata within internal legal tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stf-jus-br/list-sumulas" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `binding_only` | boolean | No | When true, return only Sumulas Vinculantes (binding precedents). |
| `limit` | number | No | Maximum sumulas per page (default 10). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | No | Optional keyword filter across sumula text and title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "id": "seq-sumula823",
      "is_vinculante": true,
      "julgamento_data": "2025-09-26",
      "publicacao_data": "2025-10-01",
      "sumula_numero": 63,
      "text": "O tráfico privilegiado (art. 33, § 4º, da Lei 11.343/2006) não configura crime hediondo, afastando-se a aplicação dos parâmetros mais rigorosos de progressão...",
      "title": "Súmula vinculante 63",
      "url": "https://jurisprudencia.stf.jus.br/pages/search/seq-sumula823/false"
    }
  ],
  "page": 1,
  "source_url": "https://jurisprudencia.stf.jus.br/api/search/search",
  "total": 799
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique identifier string assigned to the súmula record by the court repository. |
| `items[].is_vinculante` | Boolean flag indicating whether the precedent is binding (Súmula Vinculante) across all lower courts. |
| `items[].julgamento_data` | Date the súmula was approved or judged by the court, formatted as YYYY-MM-DD. |
| `items[].publicacao_data` | Date the súmula was officially published, formatted as YYYY-MM-DD, or null if unpublished. |
| `items[].sumula_numero` | Official sequential number assigned to the súmula. |
| `items[].text` | Summary text stating the legal thesis or rule established by the precedent. |
| `items[].title` | Display title identifying the precedent type and number. |
| `items[].url` | Direct URL to view the official súmula details page on the STF jurisprudence portal. |
| `page` | Current 1-based page number returned in the response. |
| `total` | Total count of súmulas matching the query and filter criteria. |

### Notes

- Pagination is 1-based using `page` and controlled via `limit`, which defaults to 10 items per page.
- Set `binding_only` to true to exclude non-binding STF súmulas and return only Súmulas Vinculantes.
- When researching broader case decisions rather than indexed súmula statements, use [stf-jus-br/search-jurisprudence](search-jurisprudence.md) or look up rulings via [stf-jus-br/get-decision](get-decision.md).
- Data comes from Brazil Supreme Federal Court and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stf-jus-br/list-sumulas.json`](../../../catalog/models/stf-jus-br/list-sumulas.json) · Store page: https://www.sandbase.ai/model/stf-jus-br/list-sumulas
