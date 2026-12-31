# ComprasMX Procurement Agencies API: pricing, parameters and code examples

`comprasmx-buengobierno-gob-mx/list-agencies` · data API · ComprasMX · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comprasmx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comprasmx-buengobierno-gob-mx%2Flist-agencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List Mexican public procurement agencies, administrative codes, and branch classifications from ComprasMX by keyword query and status filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comprasmx-buengobierno-gob-mx%2Flist-agencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comprasmx-buengobierno-gob-mx%2Flist-agencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comprasmx-buengobierno-gob-mx/list-agencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comprasmx-buengobierno-gob-mx/list-agencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comprasmx-buengobierno-gob-mx/list-agencies", {});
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
	result, err := c.Run(ctx, "comprasmx-buengobierno-gob-mx/list-agencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comprasmx-buengobierno-gob-mx/list-agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string |  | Words matched (accent-insensitive, all must appear) against acronym, name and clave, e.g. 'IMSS' or 'seguro social'.  |
| `cursor` | string |  | continuation cursor (the next page number).  |
| `page_size` | number |  | Page size.  |
| `include_inactive` | boolean |  | Include inactive.  |

## Details

This API retrieves Mexican public procurement agencies, departments, and entities cataloged in ComprasMX, including their identifiers, official codes, and branch classifications. It accepts optional search queries, inactive agency inclusion flags, and pagination parameters to browse or filter the catalog.

### Use cases

- Look up an agency's numeric agency_id using an acronym or name fragment like 'IMSS'.
- Retrieve valid agency IDs to pass into procurement queries on the search-procedures endpoint.
- Audit active and inactive federal, state, and municipal purchasing entities across Mexico.
- Map administrative codes (clave) and government branch IDs (ramo) to specific purchasing bodies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comprasmx-buengobierno-gob-mx/list-agencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | continuation cursor (the next page number). |
| `include_inactive` | boolean | No | Include inactive. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | No | Words matched (accent-insensitive, all must appear) against acronym, name and clave, e.g. 'IMSS' or 'seguro social'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "has_next": true,
  "include_inactive": false,
  "observed_at_ms": 1798437740217,
  "page": 1,
  "page_size": 50,
  "query": null,
  "results": [
    {
      "acronym": null,
      "active": true,
      "agency_id": 1853,
      "branch_id": 64,
      "code": "064001",
      "name": "ABASOLO (COAH)",
      "type_id": 3
    }
  ],
  "source_url": "https://comprasmx.buengobierno.gob.mx/sitiopublico/",
  "total": 2585
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of agency records returned in the current page. |
| `has_next` | A boolean indicating whether additional pages of results are available. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the catalog data was captured. |
| `results[].agency_id` | The unique integer identifier of the purchasing agency, used in procurement search filters. |
| `results[].active` | A boolean indicating whether the agency is currently active in ComprasMX. |
| `results[].code` | The official administrative alphanumeric identification code (clave) assigned to the agency. |
| `results[].name` | The full official name of the purchasing agency or municipality. |
| `results[].branch_id` | The integer identifier for the administrative branch or sector (ramo) governing the agency. |
| `results[].type_id` | The integer code representing the agency type classification. |
| `total` | The total number of agencies matching the request criteria across all pages. |

### Notes

- The query parameter matches terms against the agency's acronym, name, and code in an accent-insensitive manner where all terms must match.
- Inactive entities are excluded by default unless include_inactive is explicitly set to true.
- Pagination supports both page and cursor parameters with configurable page_size limits.
- Use the returned results[].agency_id values as input filters for [comprasmx-buengobierno-gob-mx/search-procedures](search-procedures.md).
- Data comes from ComprasMX and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comprasmx-buengobierno-gob-mx/list-agencies.json`](../../../catalog/models/comprasmx-buengobierno-gob-mx/list-agencies.json) · Store page: https://www.sandbase.ai/model/comprasmx-buengobierno-gob-mx/list-agencies
