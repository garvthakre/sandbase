# Dominican Republic DGCP List Buying Units API: pricing, parameters and code examples

`datosabiertos-dgcp-gob-do/list-buying-units` · data API · Dominican Republic DGCP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dominican-republic-dgcp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datosabiertos-dgcp-gob-do%2Flist-buying-units#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to resolve a buying_unit_code to its full institution name, acronym, address, and contact email, or to browse active purchasing units.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Flist-buying-units#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Flist-buying-units#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datosabiertos-dgcp-gob-do/list-buying-units"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datosabiertos-dgcp-gob-do/list-buying-units', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datosabiertos-dgcp-gob-do/list-buying-units", {});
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
	result, err := c.Run(ctx, "datosabiertos-dgcp-gob-do/list-buying-units", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datosabiertos-dgcp-gob-do/list-buying-units` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `buying_unit_code` | number |  | Exact numeric buying unit code (e.g. 1525).  |

## Details

This API lists and searches Dominican Republic public purchasing units registered with the DGCP. It accepts an optional numeric buying unit code to look up a specific institution, as well as pagination parameters to browse all units. Responses include institutional names, acronyms, contact details, and activation statuses.

### Use cases

- Resolve a numeric buying unit code from a tender record into a full institution name and contact address.
- Catalog all active public procurement entities operating within the Dominican government.
- Extract official email addresses and phone numbers for specific government purchasing offices.
- Verify whether a state entity's procurement office status is currently marked as active.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datosabiertos-dgcp-gob-do/list-buying-units" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buying_unit_code` | number | No | Exact numeric buying unit code (e.g. 1525). |
| `limit` | number | No | Limit. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "has_next": true,
  "limit": 20,
  "next_page": 2,
  "page": 1,
  "pages": 39,
  "records": [
    {
      "acronym": "MIREX",
      "address": "Av. Independencia No. 752",
      "buying_unit_code": 1,
      "chapter_code": "20260204000000",
      "email": "scruz@serex.gov.do",
      "name": "Ministerio de Relaciones Exteriores",
      "phone": "809-987-7088",
      "registered_at": "2005-11-10T14:58:00Z",
      "status": "ACTIVA",
      "unit_type": "Institución"
    }
  ],
  "source_url": "https://datosabiertos.dgcp.gob.do/api-dgcp/v1/unidades_compra?page=1&limit=20",
  "total": 774
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].buying_unit_code` | Unique numeric identifier assigned to the purchasing unit. |
| `records[].name` | Full legal name of the government department or institution. |
| `records[].acronym` | Short abbreviation or acronym used for the institution. |
| `records[].status` | Current operational status of the purchasing unit, such as ACTIVA. |
| `records[].unit_type` | Classification category of the purchasing entity, such as Institución. |
| `records[].email` | Contact email address registered for the procurement office. |
| `records[].registered_at` | Timestamp when the purchasing unit was registered, in ISO 8601 UTC format. |
| `total` | Total count of purchasing units available across all pages matching the query. |

### Notes

- Pagination is controlled using the `page` and `limit` query parameters, with the response providing `has_next`, `next_page`, and `pages` counters.
- Filter down to a single entity by supplying an exact numeric `buying_unit_code`.
- Use the identifiers from this API to filter tenders in [datosabiertos-dgcp-gob-do/search-processes](search-processes.md) or agreements in [datosabiertos-dgcp-gob-do/search-contracts](search-contracts.md).
- Data comes from Dominican Republic DGCP and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datosabiertos-dgcp-gob-do/list-buying-units.json`](../../../catalog/models/datosabiertos-dgcp-gob-do/list-buying-units.json) · Store page: https://www.sandbase.ai/model/datosabiertos-dgcp-gob-do/list-buying-units
