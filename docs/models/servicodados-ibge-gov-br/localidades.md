# IBGE service data API Localidades API: pricing, parameters and code examples

`servicodados-ibge-gov-br/localidades` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Flocalidades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve IBGE codes before querying agregados (N3 = estado id, N6 = municipio id), enumerate the municipalities of a state, or find a municipality by (partial, accent-insensitive) name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Flocalidades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Flocalidades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/localidades", "nivel": "regioes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/localidades', {'nivel': 'regioes'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/localidades", {
  "nivel": "regioes"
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/localidades", sandbase.Params{
		"nivel": "regioes",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/localidades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Items per page (default 100).  |
| `nivel` | string | yes | Level to list.  |
| `query` | string |  | Case- and accent-insensitive substring of `nome` applied client-side (e.g. `sao paulo`, `campinas`).  |
| `offset` | number |  | next_offset from the previous page of the same query.  |
| `parent_id` | string |  | Parent id: numeric IBGE code or, for estados, the two-letter sigla (35 or SP). Pattern: ^[A-Za-z0-9]{1,9}$.  |
| `parent_nivel` | string |  | Level of the bounding parent (estados for municipios of a state, municipios for its distritos, regioes for its estados, ...).  |

## Details

This API lists Brazilian geographic divisions, including regions, states, intermediate regions, municipalities, and districts. Requests require specifying a geographic level (`nivel`), and detailed levels like municipalities or districts require specifying a bounding parent level and parent ID. It returns matching records sorted alphabetically by name with support for substring filtering and pagination.

### Use cases

- Look up IBGE municipality and state codes to query statistical datasets in [servicodados-ibge-gov-br/agregado-dados](agregado-dados.md).
- List all municipalities within a given state by providing the state abbreviation or numeric code.
- Search for a municipality or district using a partial, case- and accent-insensitive name string.
- Retrieve the standard IBGE IDs and two-letter abbreviations for the five Brazilian macro-regions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/localidades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nivel": "regioes"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Items per page (default 100). |
| `nivel` | string | Yes | Level to list. |
| `offset` | number | No | next_offset from the previous page of the same query. |
| `parent_id` | string | No | Parent id: numeric IBGE code or, for estados, the two-letter sigla (35 or SP). Pattern: ^[A-Za-z0-9]{1,9}$. |
| `parent_nivel` | string | No | Level of the bounding parent (estados for municipios of a state, municipios for its distritos, regioes for its estados, ...). |
| `query` | string | No | Case- and accent-insensitive substring of `nome` applied client-side (e.g. `sao paulo`, `campinas`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "items": [
    {
      "id": 5,
      "nome": "Centro-Oeste",
      "sigla": "CO"
    }
  ],
  "next_offset": null,
  "nivel": "regioes",
  "observed_at_ms": 1798474962899,
  "parent": null,
  "query": null,
  "source_url": "https://servicodados.ibge.gov.br/api/v1/localidades/regioes?orderBy=nome",
  "total": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of items returned in the current page. |
| `total` | The total number of localities matching the criteria across all pages. |
| `items[].id` | The unique numeric IBGE code assigned to the locality. |
| `items[].nome` | The official name of the locality. |
| `items[].sigla` | The standard two-letter abbreviation for the locality, if applicable. |
| `next_offset` | The offset value to supply in the next request to fetch the subsequent page, or null if on the last page. |
| `nivel` | The geographic classification level returned by the query. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the query was executed. |
| `source_url` | The underlying URL queried to retrieve the locality data. |

### Notes

- Queries for `municipios`, `distritos`, and `subdistritos` require `parent_nivel` and `parent_id` (such as a state abbreviation like `SP` or a numeric code) to prevent querying the entire nationwide catalog at once.
- Pagination is handled via `limit` (default is 100) and `offset`; when all matching records have been retrieved, `next_offset` returns `null`.
- The `query` parameter matches substrings inside `nome` without sensitivity to casing or diacritics.
- Locality IDs retrieved from this endpoint correspond to geographic breakdown codes used in [servicodados-ibge-gov-br/agregado-dados](agregado-dados.md).
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/localidades.json`](../../../catalog/models/servicodados-ibge-gov-br/localidades.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/localidades
