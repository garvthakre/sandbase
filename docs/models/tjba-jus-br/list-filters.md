# TJBA Jurisprudence Filters API: pricing, parameters and code examples

`tjba-jus-br/list-filters` · data API · TJBA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tjba.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tjba-jus-br%2Flist-filters#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Looking up chamber_ids, class_ids, or rapporteur_ids before filtering TJBA jurisprudence searches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tjba-jus-br%2Flist-filters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tjba-jus-br%2Flist-filters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tjba-jus-br/list-filters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tjba-jus-br/list-filters', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tjba-jus-br/list-filters", {});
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
	result, err := c.Run(ctx, "tjba-jus-br/list-filters", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tjba-jus-br/list-filters` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive substring filter on chamber, class, or rapporteur name.  |
| `catalog` | string |  | Which reference catalog to fetch (default all).  |

## Details

This endpoint returns reference catalogs for the Tribunal de Justiça da Bahia (TJBA), including court chambers, procedural classes, and rapporteurs. It accepts optional parameters to filter by a specific catalog or perform case-insensitive substring searches across catalog names. The resulting identifiers can be passed as filter criteria when querying jurisprudence decisions.

### Use cases

- Lookup a chamber identifier before restricting jurisprudence queries to a specific judicial body.
- Find the procedural class ID for specific legal actions like appeals or writs of mandamus.
- Resolve a judge or rapporteur's name to their corresponding catalog identifier.
- Populate search filter dropdowns in legal research interfaces with valid TJBA categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tjba-jus-br/list-filters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `catalog` | string | No | Which reference catalog to fetch (default all). |
| `query` | string | No | Optional case-insensitive substring filter on chamber, class, or rapporteur name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chambers": [
    {
      "id": "14",
      "instance": "SEGUNDO_GRAU",
      "name": "2ª VICE-PRESIDÊNCIA"
    }
  ],
  "classes": [
    {
      "active": true,
      "appeals_panel": true,
      "description": "Embargos de Declaração",
      "id": "1689",
      "nature": "Recurso",
      "second_instance": true
    }
  ],
  "rapporteurs": [
    {
      "id": "202",
      "instance": "MESA_DIRETORA",
      "name": "1 VICE-PRESIDENTE"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chambers[].id` | Unique identifier for the court chamber as a string. |
| `chambers[].instance` | Court level or judicial instance where the chamber operates, such as SEGUNDO_GRAU. |
| `chambers[].name` | Official name of the chamber, council, or presidency department. |
| `classes[].id` | Unique numeric identifier for the procedural class as a string. |
| `classes[].description` | Title or description of the legal action type. |
| `classes[].nature` | Legal classification of the procedural class, such as Recurso, or null if unclassified. |
| `classes[].active` | Boolean indicator showing whether the procedural class is currently valid for case classification. |
| `rapporteurs[].id` | Unique identifier for the rapporteur or judicial office as a string. |
| `rapporteurs[].name` | Full name or official post title of the rapporteur. |

### Notes

- By default, omitting the catalog parameter returns all three lists: chambers, classes, and rapporteurs.
- The query parameter performs a case-insensitive substring search against the names and descriptions across the requested catalogs.
- Use the returned catalog IDs with [tjba-jus-br/search-decisions](search-decisions.md) to filter case search results.
- Data comes from TJBA and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tjba-jus-br/list-filters.json`](../../../catalog/models/tjba-jus-br/list-filters.json) · Store page: https://www.sandbase.ai/model/tjba-jus-br/list-filters
