# LeyChile Search Laws API: pricing, parameters and code examples

`bcn-cl/search-laws` · data API · LeyChile · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/leychile.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcn-cl%2Fsearch-laws#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching Chilean statutes, constitutional texts, labor codes, or decrees by keyword on bcn.cl/leychile.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcn-cl%2Fsearch-laws#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcn-cl%2Fsearch-laws#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcn-cl/search-laws", "query": "constitucion"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcn-cl/search-laws', {'query': 'constitucion'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcn-cl/search-laws", {
  "query": "constitucion"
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
	result, err := c.Run(ctx, "bcn-cl/search-laws", sandbase.Params{
		"query": "constitucion",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcn-cl/search-laws` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based result page number (default 1).  |
| `limit` | number |  | Maximum laws per page (default 10, max 50).  |
| `query` | string | yes | Search keywords (e.g. constitucion, trabajo, tributario).  |

## Details

This API searches the Chilean BCN LeyChile database for laws, decrees, and official regulations matching specific keywords. It accepts a search term alongside optional pagination parameters to return matching legal norms. Each result provides core identification details, responsible government bodies, publication timelines, and direct links to the official records.

### Use cases

- Find specific Chilean statutes or presidential decrees by topic, such as labor reform or tax policy.
- Look up legal norm identifiers (id_norma) needed to retrieve full legal text via related endpoints.
- Track amendments to constitutional articles and statutory codes over time.
- Monitor historical and active regulations issued by specific government ministries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcn-cl/search-laws" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "constitucion"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum laws per page (default 10, max 50). |
| `page` | number | No | 1-based result page number (default 1). |
| `query` | string | Yes | Search keywords (e.g. constitucion, trabajo, tributario). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 10,
  "items": [
    {
      "effective_date": "2026-04-16",
      "id_norma": "242302",
      "norm_label": "Decreto 100",
      "organism": "MINISTERIO SECRETARÍA GENERAL DE LA PRESIDENCIA",
      "promulgation_date": "2005-09-17",
      "publication_date": "22-SEP-2005",
      "title": "FIJA EL TEXTO REFUNDIDO, COORDINADO Y SISTEMATIZADO DE LA CONSTITUCION POLITICA DE LA REPUBLICA DE CHILE",
      "url": "https://www.bcn.cl/leychile/navegar?idNorma=242302"
    }
  ],
  "page": 1,
  "query": "constitucion",
  "source_url": "https://nuevo.leychile.cl/servicios/Consulta/listaresultadosimple?cadena=constitucion&npagina=1&itemsporpagina=10",
  "total": 62162
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of legal records matching the search query across all pages. |
| `item_count` | The number of legal norm records returned in the current response page. |
| `page` | The current 1-based page number of the search results. |
| `items[].id_norma` | The unique numerical identifier assigned to the legal norm by BCN LeyChile. |
| `items[].norm_label` | The official classification and numbering of the norm, such as 'Ley 20940' or 'Decreto 100'. |
| `items[].title` | The full official title describing the subject and scope of the legal document. |
| `items[].organism` | The government ministry or state body responsible for issuing or sponsoring the norm. |
| `items[].promulgation_date` | The date the norm was officially signed into law, formatted as YYYY-MM-DD. |
| `items[].publication_date` | The date the document appeared in the official gazette, formatted as DD-MON-YYYY. |
| `items[].url` | The direct web URL to access the official law entry on the BCN LeyChile website. |

### Notes

- Pagination uses 1-based indexing via the 'page' parameter, and the 'limit' parameter accepts values up to 50 items per page (default is 10).
- Dates are returned in mixed formats; promulgation and effective dates follow 'YYYY-MM-DD', while publication dates use 'DD-MON-YYYY' with Spanish month abbreviations.
- You can pass the returned 'items[].id_norma' values to [bcn-cl/get-law](get-law.md) to retrieve the complete text of a specific legal norm.
- Data comes from LeyChile and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcn-cl/search-laws.json`](../../../catalog/models/bcn-cl/search-laws.json) · Store page: https://www.sandbase.ai/model/bcn-cl/search-laws
